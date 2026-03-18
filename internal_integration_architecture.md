# Internal Integration Architecture Guide (SDK + API Hybrid)

## 📌 개요
본 문서는 내부연계 API와 연계 Adapter를 사용하는 MSA 구조에서  
기존 SDK 기반 전문 처리 방식과의 관계 및 권장 아키텍처를 설명합니다.

---

## 🎯 핵심 결론

- 개별 업무서비스가 내부연계 API를 직접 호출하는 구조는 가능함
- 하지만 전문 빌드/파싱/로깅 등을 개별 구현하면 중복 발생
- 따라서 공통 SDK/JAR로 기술 공통 기능을 제공해야 함

> 업무는 호출만 담당하고, 공통 처리 기능은 SDK로 제공한다

---

## 🧩 전체 구조

```
Business Service
   ↓
Common Integration SDK (JAR)
   ↓
Internal Integration API
   ↓
Integration Adapter
   ↓
External / Legacy System
```

---

## 📦 계층별 역할

### 1️⃣ Business Service
- 비즈니스 로직 수행
- 연계 필요 여부 판단
- 내부연계 API 호출

---

### 2️⃣ 공통 SDK / 공통 클라이언트
- 전문 빌드
- 전문 파싱
- 공통 헤더 생성
- 로깅 처리
- Trace ID 전달
- 표준 예외 변환
- 내부연계 API 호출 래퍼 제공

---

### 3️⃣ Internal Integration API
- 표준 API 인터페이스 제공
- 연계 요청 수신
- Adapter 라우팅
- 공통 정책 적용

---

### 4️⃣ Integration Adapter
- 외부 시스템과 실제 통신 수행
- 프로토콜 변환 (REST/SOAP/MQ 등)
- 데이터 포맷 변환 (JSON/XML/전문 등)
- 시스템별 인터페이스 차이 흡수

---

## 🔥 기존 SDK 방식의 장점

- 전문 포맷 객체 생성
- 공통 헤더 조립
- 메시지 빌드/파싱
- 로깅 표준화
- 오류 코드 표준화

👉 이러한 기능은 MSA 환경에서도 여전히 필요함

---

## ⚠️ 잘못된 이해 vs 올바른 이해

### ❌ 잘못된 이해
"업무가 내부연계 API를 직접 호출한다 → 각 업무가 전문 처리까지 직접 구현"

### ✅ 올바른 이해
"업무가 API를 호출하되, 전문 처리와 공통 기능은 SDK로 제공"

---

## 🧠 SDK에 포함할 항목

### ✅ 포함 권장
- Request/Response DTO
- 전문 빌더
- 전문 파서
- 공통 헤더 생성
- 로깅 유틸
- Trace/Transaction ID 처리
- 오류 코드 매핑
- Internal API 호출 클라이언트

---

### ❌ 포함 비추천
- 외부 시스템 endpoint 정보
- 시스템별 라우팅 로직
- 실제 프로토콜 통신 (SOAP/MQ/TCP)
- Adapter 역할
- 재시도/회로차단 핵심 정책

---

## 🧱 공통서비스 vs SDK vs Integration 역할 구분

### Common Service
- 공통 비즈니스 기능 제공
- 예: 고객조회, 코드조회, 인증상태

### SDK (JAR)
- 기술 공통 기능 제공
- 예: 전문 처리, 로깅, API 호출

### Integration Service
- 실제 연계 처리
- 내부연계 API + Adapter 포함

---

## 📊 전체 구조 정리

```
[Business Service]
 - 업무 흐름 제어

[Common SDK]
 - 전문 빌드/파싱
 - 로깅
 - API 호출

[Common Service]
 - 공통 비즈니스 기능

[Integration Service]
 - Internal API
 - Adapter
```

---

## 💡 설계 원칙

> 공통 비즈니스 기능은 서비스로 제공하고,  
> 기술 공통 기능은 SDK로 제공하며,  
> 실제 연계 처리는 Integration Service에서 수행한다.

---

## 📝 제안서용 문구

> 개별 업무서비스는 표준화된 내부연계 API를 직접 호출할 수 있도록 하되,  
> 전문 빌드/파싱, 공통 헤더 처리, 로깅, 예외 변환 등 반복 구현이 필요한 기능은  
> 공통 SDK/JAR로 제공하여 개발 생산성과 인터페이스 일관성을 확보한다.

---

## 🎯 최종 정리

> 업무는 API를 호출하고,  
> 공통 기술 기능은 SDK가 담당하며,  
> 연계 처리는 Integration Service가 수행한다.
