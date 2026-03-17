# 비대면 채널 플랫폼 Kubernetes 아키텍처

## 1. 개요
본 문서는 비대면 채널 플랫폼의 Kubernetes 기반 아키텍처 구성을 설명한다.  
외부 유입부터 채널 서비스, 공통 서비스, 통합 인증까지의 전체 흐름과 물리/논리 구성을 함께 표현한다.

---

## 2. 전체 아키텍처 구조

```
[ 사용자 ]
   |
[ External LB ]
   |
[ NGINX Ingress Controller ]
   |
[ Spring Cloud Gateway ]
   |
[ 비대면 채널 통합 클러스터 ]
   ├─ Node 1
   │   ├─ Pod : 개인채널 UI / BFF
   │   ├─ Pod : 기업채널 UI / BFF
   │   └─ Pod : Spring Cloud Gateway
   ├─ Node 2
   │   ├─ Pod : 업무 서비스
   │   ├─ Pod : 업무 공통 서비스
   │   └─ Pod : 시스템 공통 서비스
   └─ Node 3
       ├─ Pod : 내부 연계 API
       └─ Pod : 연계 Adapter
   |
   └─ 인증 / 거래인증 호출
       |
       v
[ 통합인증 클러스터 ]
   ├─ Node A
   │   ├─ Pod : 인증 Gateway / API
   │   └─ Pod : 본인확인
   └─ Node B
       ├─ Pod : 간편인증 / 공동인증서
       ├─ Pod : OTP / 전자서명 / 거래인증
       └─ Pod : 인증 이력 / 정책 관리
```

---

## 3. 주요 구성 요소 설명

### 3.1 External LB
- 외부 트래픽을 Kubernetes 클러스터로 전달
- 고가용성 및 트래픽 분산 역할

---

### 3.2 NGINX Ingress Controller
- Kubernetes 클러스터의 진입 지점
- HTTP/HTTPS 라우팅 처리
- 도메인 및 경로 기반 트래픽 분기

---

### 3.3 Spring Cloud Gateway
- 애플리케이션 레벨 API Gateway
- 인증 헤더 처리 및 필터 적용
- 라우팅 및 공통 정책 적용

---

### 3.4 비대면 채널 통합 클러스터

#### 구성 목적
- 개인/기업 채널 및 공통 서비스를 단일 클러스터로 통합
- 공통 기능 재사용 및 운영 효율성 확보

#### 내부 구성

- **개인채널 UI / BFF**
  - 개인 고객용 UI 및 Backend For Frontend

- **기업채널 UI / BFF**
  - 기업 고객용 UI 및 Backend For Frontend

- **업무 서비스**
  - 핵심 비즈니스 로직 수행

- **업무 공통 서비스**
  - 여러 업무에서 재사용되는 공통 기능

- **시스템 공통 서비스**
  - 로그, 메시징, 캐시 등 기술 공통 기능

- **내부 연계 API**
  - 외부 시스템 및 타 시스템 연동

---

### 3.5 Node & Pod 구조

#### Node
- Kubernetes Worker Node (물리/가상 서버)

#### Pod
- 애플리케이션 실행 단위
- 서비스 단위로 분리 배치
- 오토스케일링 및 장애 격리 가능

---

### 3.6 통합인증 클러스터

#### 구성 목적
- 인증 기능의 보안성과 독립성 확보
- 인증 정책 및 인증 수단 중앙 관리

#### 내부 구성

- 인증 Gateway / API
- 본인확인
- 간편인증 / 공동인증서
- OTP / 전자서명 / 거래인증
- 인증 이력 / 정책 관리

---

## 4. 트래픽 흐름

```
사용자
 → External LB
 → NGINX Ingress Controller
 → Spring Cloud Gateway
 → BFF (채널별)
 → 업무 서비스
 → (필요시) 내부 연계 API
 → 통합인증 클러스터
```

---

## 5. 설계 원칙

- 채널과 비즈니스 로직 분리
- 공통 서비스 재사용 극대화
- 인증 서비스 독립 분리
- Node/Pod 기반 확장성 확보
- 장애 격리 및 고가용성 보장

---

## 6. 요약

- 단일 채널 클러스터 + 인증 클러스터 분리 구조
- Ingress + Gateway 이중 진입 구조
- Node / Pod 기반 확장 구조
- 공통/업무/연계 기능 계층화

