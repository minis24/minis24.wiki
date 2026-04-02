# Push Service Common Platform Proposal

## 1. Overview (Background & Current State)

### Governance Message
각 채널별로 개별 구현된 알림 기능을 통합하여  
실시간 금융 이벤트 기반 푸시 서비스를 공통플랫폼으로 표준화

---

### Background

금융 서비스 환경에서 고객은 다음과 같은 실시간 알림을 요구하고 있습니다:

- 입출금 내역 알림
- 카드 승인/취소 알림
- 대출 실행 및 상환 알림
- 각종 이벤트 및 공지

현재 이러한 알림 기능은 채널별(모바일, 웹, 기업뱅킹 등)로 개별 구현되어 있으며, 다음과 같은 문제가 존재합니다:

- 채널별 중복 개발
- 알림 정책 불일치
- 운영 및 장애 대응 비효율
- 신규 채널 확장 시 반복 개발 필요

---

### Key Issues

- PUSH 처리 로직이 채널별로 분산됨
- 알림 이력 및 설정이 통합되지 않음
- 실시간 이벤트 처리 구조 미흡

---

## 2. AS-IS vs TO-BE

### Governance Message
분산된 알림 처리 구조를 공통 플랫폼으로 통합하여  
이벤트 기반 실시간 PUSH 서비스를 표준화 제공

---

### AS-IS

- 계정계 / 카드 시스템 → 채널별 개별 연동
- PUSH 로직이 각 채널 서버에 포함
- 알림 이력 및 설정 개별 관리
- 채널 추가 시 추가 개발 필요

👉 채널별 분산 구조

---

### TO-BE

- 계정계 / 카드 시스템 → 공통 PUSH 서비스 연계
- PUSH 생성 / 발송 / 이력 관리 공통화
- 채널은 수신 및 UI 처리만 담당
- 이벤트 기반 실시간 처리 구조 (EAI / MQ / API)

👉 공통 플랫폼 기반 통합 구조

---

### Key Message

AS-IS  
채널별 개별 구현으로 중복 개발 및 관리 비효율 발생  

TO-BE  
공통 PUSH 서비스 기반으로 통합 처리 및 운영 효율성 확보  

---

## 3. Process-based Example

### Governance Message
금융거래 이벤트 발생 시 공통 플랫폼을 통해  
실시간으로 고객에게 PUSH 알림을 제공하는 표준 프로세스

---

### Process Flow

1. 계정계 / 카드 시스템에서 거래 발생  
2. 이벤트 생성 (입금, 출금, 카드 승인 등)  
3. 이벤트를 PUSH 서비스로 전달 (EAI / MQ / API)  
4. 공통 PUSH 서비스 처리:
   - 고객 식별
   - 알림 템플릿 생성
   - 발송 정책 적용
5. PUSH 게이트웨이 연동 (FCM / APNS)
6. 채널 앱에서 수신 및 표시

---

### Components

- 이벤트 수신 모듈
- PUSH 생성 엔진
- 발송 관리 (재시도 / 실패 처리)
- 알림 이력 관리
- 사용자 설정 관리

---

## 4. UI-based Example

### Governance Message
공통 PUSH 서비스를 기반으로 채널에서는  
일관된 사용자 알림 경험을 제공

---

### UI Components

#### PUSH Notification
- 실시간 알림 표시
- 거래 즉시 사용자에게 전달

#### PUSH List
- 알림 이력 조회
- 날짜 / 유형별 필터 제공

#### PUSH Settings
- 알림 ON/OFF 설정
- 시간대 설정

---

### User Flow

1. 거래 발생
2. PUSH 수신
3. 앱 진입
4. 상세 정보 확인
5. 설정 변경 가능

---

### Final Message

채널은 UI/UX 중심으로 단순화하고  
알림 처리 로직은 공통 플랫폼에서 통합 수행
