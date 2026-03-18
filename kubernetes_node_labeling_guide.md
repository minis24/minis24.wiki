# Kubernetes Node Labeling Guide (비대면 채널 통합 클러스터)

## 📌 개요
본 문서는 비대면 채널 통합 클러스터 구성에서 Node 1~4의 역할을 기반으로
아키텍처 라벨링을 정의한 가이드입니다.

각 Node는 역할 중심으로 구분되며, Layer 기반 명명 방식을 적용하여
논리/물리 구조를 명확하게 표현합니다.

---

## 🧩 전체 구조

```
[ 사용자 ]
   ↓
[ External LB ]
   ↓
[ Edge Layer ]
   ↓
[ Channel Layer ]
   ↓
[ Business Layer ]
   ↓
[ Integration Layer ]
```

---

## 🏗 Node별 라벨 정의

### 🔹 Node 1 : Edge Layer (Gateway Layer)
- 구성
  - NGINX Ingress Controller
  - Spring Cloud Gateway
- 역할
  - 외부 트래픽 최초 진입 지점
  - 라우팅 및 인증/공통 필터 처리
- 추천 라벨
  - Edge Node
  - Gateway Node
  - Edge Routing Layer

---

### 🔹 Node 2 : Channel Layer (BFF Layer)
- 구성
  - 개인채널 UI / BFF
  - 기업채널 UI / BFF
- 역할
  - 채널별 사용자 맞춤 데이터 구성
  - Frontend와 Backend 간 중간 계층
- 추천 라벨
  - Channel Service Node
  - BFF Node
  - Channel Orchestration Layer

---

### 🔹 Node 3 : Business Layer (Core Service Layer)
- 구성
  - 업무 서비스
  - 업무 공통 서비스
  - 시스템 공통 서비스
- 역할
  - 실제 비즈니스 로직 처리
  - 공통 기능 제공 (계좌조회, 거래처리 등)
- 추천 라벨
  - Business Service Node
  - Core Service Node
  - Business Processing Layer

---

### 🔹 Node 4 : Integration Layer
- 구성
  - 내부 연계 API
  - 연계 Adapter
- 역할
  - 외부 및 내부 시스템 연계 처리
  - 인터페이스 변환 및 프로토콜 처리
- 추천 라벨
  - Integration Node
  - External Interface Node
  - Integration Interface Layer

---

## ✅ 제안서용 최종 라벨

```
Node 1 : Edge Gateway Node
Node 2 : Channel BFF Node
Node 3 : Business Service Node
Node 4 : Integration Node
```

---

## 🚀 고급 아키텍처 표현 (AA 권장)

```
Edge Routing Layer
Channel Orchestration Layer
Business Processing Layer
Integration Interface Layer
```

---

## 💡 설계 권장사항

- Node 기반 표현보다 Layer 기반 표현 권장
- 논리/물리 혼합 장표에서 가독성 향상
- 역할 중심 설계로 확장성과 유지보수성 확보
- Gateway / BFF / Business / Integration 구조 표준화

---

## 📎 결론

본 구조는 MSA 기반 비대면 채널 아키텍처에서
확장성, 유연성, 유지보수성을 확보하기 위한 Layer 중심 설계이다.

특히 Channel BFF와 Business Layer를 분리함으로써
채널 확장 및 서비스 재사용성을 극대화할 수 있다.
