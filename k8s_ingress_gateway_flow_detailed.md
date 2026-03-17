# Kubernetes Ingress & Gateway 트래픽 흐름 상세 설명

## 1. 개요
본 문서는 Kubernetes 환경에서 **NGINX Ingress Controller**와 **Spring Cloud Gateway**의 위치, 역할, 그리고 실제 요청이 내부 서비스까지 전달되는 흐름을 상세히 설명한다.

두 컴포넌트는 모두 **클러스터 내부 Pod**로 실행되며, 역할은 명확히 구분된다.

- **NGINX Ingress Controller**: 클러스터 진입점에서 외부 요청을 수신하고, Host/Path 기반으로 내부 Service에 전달
- **Spring Cloud Gateway**: 애플리케이션/API 관점에서 인증, 공통 필터, 라우팅 정책을 적용

---

## 2. 전통 방식 vs Kubernetes 방식

### 2.1 전통 VM 기반 구조
```text
사용자 → LB → VM의 NGINX → Spring Gateway → WAS
```

전통 구조에서는 NGINX를 VM에 직접 설치하고, 그 뒤에 Spring 기반 API Gateway 또는 WAS를 배치하는 방식으로 운영했다.

---

### 2.2 Kubernetes 기반 구조
```text
사용자 → External LB → Ingress Controller Pod → Gateway Pod → Service Pod
```

Kubernetes 환경에서는 NGINX를 VM에 직접 설치하는 대신, **NGINX Ingress Controller를 Pod 형태로 배포**한다.  
Spring Cloud Gateway 또한 **Pod 형태로 배포**되며, 두 컴포넌트 모두 결국은 **Worker Node VM 위에서 실행**된다.

즉, 운영 관점에서는 다음과 같이 이해하면 된다.

- 예전 방식: `VM에 NGINX 직접 설치`
- Kubernetes 방식: `VM 위 Worker Node에 Ingress Controller Pod 배포`

---

## 3. 핵심 개념 정리

### 3.1 NGINX Ingress Controller도 VM 위에서 실행되는가?
그렇다.  
NGINX Ingress Controller는 Kubernetes 리소스 관점에서는 **Pod**이지만, 실제 실행되는 물리적 기반은 **Worker Node VM(또는 물리 서버)** 이다.

즉, 설치 관점이 바뀐 것일 뿐 본질적으로는 서버 자원 위에서 실행되는 것은 동일하다.

- 전통 방식: 서버 OS에 직접 설치
- Kubernetes 방식: Kubernetes가 Pod로 배포 및 관리

---

### 3.2 Ingress와 Gateway의 역할 차이

#### NGINX Ingress Controller
- 클러스터 진입점 역할
- HTTP/HTTPS 요청 수신
- Host, Path, Header 등 L7 정보 기반 라우팅
- 내부 Kubernetes Service로 전달

#### Spring Cloud Gateway
- 애플리케이션/API 관문 역할
- 인증 헤더 검사
- 요청/응답 필터 적용
- 채널별 API 라우팅
- 공통 정책 적용 (예: 인증, 로깅, Rate Limit 등)

즉 다음과 같이 구분할 수 있다.

- **Ingress = 클러스터 입구**
- **Gateway = 애플리케이션 관문**

---

## 4. 전체 트래픽 흐름

```text
사용자
 → External LB
 → NGINX Ingress Controller (Pod)
 → Kubernetes Service
 → Spring Cloud Gateway (Pod)
 → Kubernetes Service
 → BFF / 업무서비스 Pod
```

보다 상세히 표현하면 다음과 같다.

```text
사용자
 → DNS 조회
 → External LB
 → ingress-nginx Service
 → NGINX Ingress Controller Pod
 → spring-cloud-gateway Service
 → Spring Cloud Gateway Pod
 → 개인/기업 채널 BFF Service
 → BFF Pod
 → 업무 서비스 Pod
 → (필요 시) 내부 연계 API 또는 통합인증 클러스터
```

---

## 5. 실제 요청 예시로 보는 상세 처리 단계

다음은 사용자가 개인뱅킹 계좌조회 화면을 요청하는 예시이다.

### 1) 사용자
```text
GET https://bank.example.com/personal/accounts
```

사용자가 브라우저 또는 모바일 앱에서 계좌조회 API를 호출한다.

---

### 2) DNS
```text
bank.example.com → External LB 공인 IP
```

도메인 이름은 DNS를 통해 External LB의 공인 IP로 해석된다.  
즉, 외부에서 들어오는 첫 번째 진입점은 External LB이다.

---

### 3) External LB
```text
bank.example.com:443 요청 수신
살아있는 Kubernetes Node로 전달
```

External LB는 다음 역할을 수행한다.

- 공인 IP에서 HTTPS 요청 수신
- 헬스체크 수행
- 가용한 Kubernetes Node 방향으로 트래픽 전달

환경에 따라 External LB는 AWS ALB/NLB, F5, A10 등의 장비일 수 있다.

---

### 4) NGINX Ingress Controller
```text
Host/Path 확인
/personal 요청을 spring-cloud-gateway Service로 전달
```

NGINX Ingress Controller는 L7 레벨에서 HTTP 요청을 분석한다.

예를 들어 다음과 같은 정보를 확인할 수 있다.

- Host: `bank.example.com`
- Path: `/personal/accounts`
- Method: `GET`

Ingress Rule 예시는 다음과 같이 볼 수 있다.

```yaml
host: bank.example.com
path: /personal
backend: spring-cloud-gateway-service:80
```

이 규칙에 따라 NGINX Ingress Controller는 `/personal` 경로의 요청을  
`spring-cloud-gateway Service`로 전달한다.

즉, 여기서 이미 **1차 라우팅**이 수행된다.

---

### 5) Kubernetes Service (spring-cloud-gateway)
```text
Gateway Pod 중 하나로 로드밸런싱
```

NGINX Ingress Controller는 Pod를 직접 호출하는 것이 아니라,  
보통 **Kubernetes Service**를 대상으로 요청을 전달한다.

`spring-cloud-gateway Service`는 다음 역할을 수행한다.

- 여러 Gateway Pod를 하나의 논리 엔드포인트로 묶음
- 살아있는 Pod로만 전달
- Pod 간 로드밸런싱 수행

즉, 실제 호출은 다음과 같은 개념이다.

```text
NGINX Ingress Controller
 → Service: spring-cloud-gateway
 → Gateway Pod들 중 하나
```

---

### 6) Spring Cloud Gateway
```text
인증 헤더 검사
공통 필터 적용
/personal/accounts를 개인채널 BFF로 라우팅
```

Spring Cloud Gateway는 요청을 수신한 뒤 애플리케이션 수준의 정책을 적용한다.

주요 역할은 다음과 같다.

- 인증 헤더 검사
- JWT/토큰 전달 또는 검증 연계
- 공통 필터 적용
- 요청/응답 헤더 조작
- URL 재작성
- 채널별 API 라우팅
- Rate Limit, Logging, Tracing 등 정책 적용

예를 들어 내부 라우팅 규칙은 다음처럼 구성할 수 있다.

- `/personal/**` → 개인채널 BFF
- `/corp/**` → 기업채널 BFF
- `/common/**` → 공통서비스
- `/auth/**` → 인증 연계 서비스

즉 여기서 **2차 라우팅**이 수행된다.

---

### 7) 개인채널 BFF
```text
화면 맞춤 데이터 조합
업무서비스 호출
```

개인채널 BFF는 프론트엔드 전용 백엔드 계층으로 동작한다.

주요 역할은 다음과 같다.

- 화면 단위 API 제공
- 여러 내부 서비스 호출 결과 조합
- UI 맞춤 데이터 가공
- 프론트엔드 복잡도 감소

예를 들어 계좌조회 화면이라면 BFF는

- 고객정보 조회
- 계좌목록 조회
- 잔액 조회
- 거래내역 조회

등 여러 서비스를 조합하여 프론트엔드에 최적화된 형태로 반환할 수 있다.

---

### 8) 업무서비스
```text
계좌조회 처리
필요 시 내부연계 API 또는 인증클러스터 호출
```

업무서비스는 실제 비즈니스 로직을 수행하는 계층이다.

예를 들면 다음과 같은 처리를 수행할 수 있다.

- 계좌조회
- 거래내역 조회
- 이체
- 상품 가입
- 한도 조회

또한 필요에 따라 다음과 같은 추가 호출이 발생할 수 있다.

- **내부 연계 API**: 계정계, 카드 시스템, 외부 기관 연계
- **통합인증 클러스터**: 거래인증, OTP, 전자서명, 본인확인 등

즉, 업무서비스는 핵심 도메인 로직의 중심이다.

---

### 9) 응답 반환
```text
업무서비스 → BFF → Gateway → Ingress → LB → 사용자
```

처리가 완료되면 응답은 요청의 역방향으로 반환된다.

전체 응답 흐름은 다음과 같다.

```text
업무서비스
 → 개인채널 BFF
 → Spring Cloud Gateway
 → NGINX Ingress Controller
 → External LB
 → 사용자
```

사용자는 최종적으로 계좌조회 결과를 화면에서 확인하게 된다.

---

## 6. “L7 레벨 호출”의 의미

L7은 OSI 7계층 중 **애플리케이션 계층**을 의미하며,  
단순히 포트만 보고 전달하는 것이 아니라 **HTTP 요청의 내용 자체를 보고 제어**하는 방식을 뜻한다.

예를 들어 NGINX Ingress Controller는 다음 정보를 보고 분기할 수 있다.

- Host: `bank.example.com`
- Path: `/personal/accounts`
- Method: `GET`
- Header 값
- Cookie 값
- TLS SNI 정보

즉, 단순 포트 포워딩이 아니라 **도메인과 URL을 기반으로 Spring Cloud Gateway로 전달**하는 것이다.

---

## 7. 왜 Ingress와 Gateway를 함께 사용하는가?

이 질문은 실무에서 자주 나온다.

### 7.1 Ingress만으로 충분한 경우
- 단순 외부 진입 처리
- 도메인/경로 기반 분기
- TLS 종료
- 단순 리버스 프록시

### 7.2 Gateway가 추가로 필요한 경우
- API 정책 통합 관리
- 인증/인가 처리
- 요청/응답 변환
- 채널별 API 라우팅
- 공통 필터
- Rate Limit
- Circuit Breaker
- Logging / Tracing

즉, 역할은 다음처럼 나눌 수 있다.

- **Ingress**: 클러스터 진입 라우팅
- **Gateway**: 내부 API 제어 및 서비스 라우팅

---

## 8. 역할 비교

| 구분 | NGINX Ingress Controller | Spring Cloud Gateway |
|------|--------------------------|----------------------|
| 위치 | Kubernetes 내부 Pod | Kubernetes 내부 Pod |
| 주 역할 | 클러스터 진입 라우팅 | API 및 서비스 라우팅 |
| 관점 | 인프라 관점 | 애플리케이션 관점 |
| 레벨 | L7 (HTTP/HTTPS) | 애플리케이션 레벨 |
| 주요 기능 | Host/Path 기반 분기 | 인증, 필터, 정책 적용 |
| 대상 | Kubernetes Service | BFF / 업무 서비스 / 공통 서비스 |

---

## 9. 설계 요약

- External LB는 외부 트래픽을 클러스터로 전달한다.
- NGINX Ingress Controller는 클러스터 내부 Pod로 동작하며, Host/Path 기반으로 내부 Service를 선택한다.
- Spring Cloud Gateway는 클러스터 내부 Pod로 동작하며, 인증 및 공통 정책을 적용하고 내부 API를 라우팅한다.
- Kubernetes Service는 Pod들을 하나의 논리 엔드포인트로 묶고 로드밸런싱한다.
- BFF는 화면 전용 API 계층으로서 내부 서비스들을 조합한다.
- 업무서비스는 실제 비즈니스 로직을 수행하며, 필요 시 내부 연계 API 및 통합인증 클러스터를 호출한다.

---

## 10. 한 줄 정리

**NGINX Ingress Controller는 클러스터 입구에서 외부 요청을 내부 Service로 전달하고, Spring Cloud Gateway는 애플리케이션 관문으로서 인증과 API 라우팅 정책을 수행한다.**
