# Kubernetes Ingress & Gateway 트래픽 흐름 상세 설명

## 1. 개요
본 문서는 Kubernetes 환경에서 NGINX Ingress Controller와 Spring Cloud Gateway의 위치 및 트래픽 흐름을 설명한다.  
두 컴포넌트는 모두 클러스터 내부 Pod로 실행되며, 역할이 명확히 구분된다.

---

## 2. 전통 방식 vs Kubernetes 방식

### 전통 VM 기반 구조
```
사용자 → LB → VM의 NGINX → Spring Gateway → WAS
```

### Kubernetes 기반 구조
```
사용자 → External LB → Ingress Controller Pod → Gateway Pod → Service Pod
```

---

## 3. 전체 트래픽 흐름

```
사용자
 → External LB
 → NGINX Ingress Controller (Pod)
 → Kubernetes Service
 → Spring Cloud Gateway (Pod)
 → Kubernetes Service
 → BFF / 업무서비스 Pod
```

---

## 4. 상세 처리 단계

### 4.1 사용자 요청
```
https://bank.example.com/personal/accounts
```

- DNS가 External LB로 연결
- 외부 트래픽 유입 시작

---

### 4.2 External LB
- 공인 IP에서 요청 수신
- Kubernetes Node로 전달
- 헬스체크 수행

---

### 4.3 NGINX Ingress Controller
- Host / Path 기반 라우팅 수행 (L7)
- Ingress Rule에 따라 대상 Service 결정

예시:
```
Host: bank.example.com
Path: /personal
→ spring-cloud-gateway Service
```

---

### 4.4 Kubernetes Service
- Gateway Pod로 로드밸런싱
- 장애 Pod 제외

---

### 4.5 Spring Cloud Gateway
- 인증/인가 처리
- 요청/응답 필터 적용
- 채널별 라우팅 수행

예시:
```
/personal → 개인채널 BFF
/corp → 기업채널 BFF
```

---

### 4.6 BFF 및 업무 서비스
- BFF: 화면 맞춤 데이터 조합
- 업무서비스: 비즈니스 로직 수행
- 필요 시 내부 연계 API 호출

---

## 5. 역할 비교

| 구분 | NGINX Ingress Controller | Spring Cloud Gateway |
|------|-------------------------|----------------------|
| 위치 | Kubernetes 내부 Pod | Kubernetes 내부 Pod |
| 역할 | 클러스터 진입 라우팅 | API 및 서비스 라우팅 |
| 레벨 | L7 (HTTP) | 애플리케이션 레벨 |
| 기능 | Host/Path 기반 분기 | 인증, 필터, 정책 적용 |

---

## 6. 핵심 개념 정리

- Ingress Controller는 외부 요청의 **클러스터 진입점**
- Gateway는 내부 API의 **제어 및 라우팅 계층**
- Service는 Pod를 묶는 **논리 엔드포인트**
- Pod는 실제 실행되는 **애플리케이션 단위**

---

## 7. 설계 요약

- External LB는 트래픽을 클러스터로 전달
- Ingress Controller는 L7 기반 라우팅 수행
- Gateway는 API 정책 및 인증 처리 수행
- 내부 서비스는 Kubernetes Service를 통해 연결

---

## 8. 한 줄 정리

**Ingress는 클러스터 입구, Gateway는 애플리케이션 관문 역할을 수행한다.**
