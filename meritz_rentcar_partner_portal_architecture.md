# 메리츠캐피탈 렌터카 제휴처광장 시스템 아키텍처

> 기준\
> 사업범위 변경 사항인 **렌트 견적 Only**를 기준으로 작성하였다.\
> PC/태블릿 UI와 스마트폰 UI는 별도로 구성하되, 백엔드는 단일 공통
> 구조로 구성한다.\
> 서버, WEB, WAS는 메리츠캐피탈에서 제공하는 이중화 환경을 사용하며,
> WEB/WAS는 WebtoB/JEUS 구성을 기준으로 한다.

------------------------------------------------------------------------

## 1. 전체 시스템 아키텍처

``` mermaid
flowchart LR
    subgraph User[사용자]
        U1[제휴사 직원<br/>PC/태블릿]
        U2[제휴사 직원<br/>스마트폰]
        U3[고객<br/>스마트폰]
        U4[관리자]
    end

    subgraph Channel[단일 도메인 접속]
        D1[해상도 기반 UI 분기]
    end

    subgraph Front[프론트엔드]
        F1[PC/태블릿 UI<br/>React.js]
        F2[스마트폰 UI<br/>React.js]
        F3[고객 모바일 동의 화면]
        F4[관리자 UI]
    end

    subgraph WebWas[WEB/WAS 이중화]
        W1[WebtoB #1]
        W2[WebtoB #2]
        J1[JEUS/WAS #1]
        J2[JEUS/WAS #2]
    end

    subgraph Backend[제휴처광장 백엔드<br/>Spring Boot]
        B1[인증/인가]
        B2[2차 인증]
        B3[견적 서비스]
        B4[견적서 서비스]
        B5[신용조회 요청 서비스]
        B6[상담상태 관리]
        B7[발주/출고 요청]
        B8[회원/권한 관리]
        B9[공지/공통코드 관리]
        B10[로그/이력 관리]
    end

    subgraph External[외부/내부 연계]
        E1[메리츠 내부 시스템<br/>심사/한도/발주/출고]
        E2[본인인증 서비스]
        E3[카카오 알림톡/문자]
        E4[문서 변환<br/>PDF/JPG]
        E5[웹백신<br/>RaonSecure]
        E6[취약점 점검<br/>소스코드/시큐어코딩]
    end

    U1 --> D1
    U2 --> D1
    U3 --> D1
    U4 --> D1

    D1 --> F1
    D1 --> F2
    D1 --> F3
    D1 --> F4

    F1 --> W1
    F2 --> W1
    F3 --> W2
    F4 --> W2

    W1 --> J1
    W2 --> J2

    J1 --> Backend
    J2 --> Backend

    B2 --> E3
    B3 --> E1
    B4 --> E4
    B5 --> E1
    B5 --> E2
    B6 --> E1
    B7 --> E1
    F1 --> E5
    F2 --> E5
```

------------------------------------------------------------------------

## 2. UI 분기 구조

``` mermaid
flowchart TD
    A[사용자 단일 URL 접속] --> B[접속 디바이스 해상도 확인]
    B --> C{해상도 기준 UI 분기}
    C -->|PC/태블릿 기준| D[PC/태블릿 UI 제공]
    C -->|스마트폰 기준| E[스마트폰 전용 UI 제공]

    D --> F[공통 백엔드 API 호출]
    E --> F[공통 백엔드 API 호출]
    F --> G[Spring Boot Backend]
```

------------------------------------------------------------------------

## 3. 로그인 및 2차 인증 구조

``` mermaid
sequenceDiagram
    participant User as 제휴사 사용자
    participant UI as 제휴처광장 UI
    participant Auth as 인증 서비스
    participant OTP as 문자/카카오 2차 인증
    participant Backend as Spring Boot Backend

    User->>UI: ID/PW 입력
    UI->>Backend: 로그인 요청
    Backend->>Auth: 사용자 및 거래처 등록 여부 확인
    Auth-->>Backend: 인증 결과 반환

    alt ID/PW 인증 성공
        Backend->>OTP: 2차 인증번호 발송 요청
        OTP-->>User: 문자/카카오 인증번호 발송
        User->>UI: 인증번호 입력
        UI->>Backend: 인증번호 검증 요청
        Backend-->>UI: 로그인 완료
    else 인증 실패
        Backend-->>UI: 로그인 실패 안내
    end
```

------------------------------------------------------------------------

## 4. 견적 및 신용조회 연계 구조

``` mermaid
sequenceDiagram
    participant AG as 제휴사 직원
    participant UI as 제휴처광장 UI
    participant API as 제휴처광장 Backend
    participant M as 메리츠 내부 시스템
    participant Customer as 고객 모바일
    participant Auth as 본인인증
    participant Msg as 카카오/문자

    AG->>UI: 견적 조건 입력
    UI->>API: 월납입금 계산 요청
    API->>M: 상품/요율/한도 관련 정보 조회
    M-->>API: 계산 기준 정보 반환
    API-->>UI: 월납입금 계산 결과 반환

    AG->>UI: 견적 저장 및 신용조회 요청
    UI->>API: 신용조회 URL 발송 요청
    API->>Msg: 고객 URL 발송
    Msg-->>Customer: 카카오톡/문자 URL 수신

    Customer->>UI: 모바일 URL 접속
    Customer->>Auth: 본인인증 및 조회동의
    Auth-->>API: 인증/동의 결과 반환

    API->>M: 신용조회/한도조회 요청
    M-->>API: 심사 결과 반환
    API-->>UI: 상담목록 상태 갱신
```

------------------------------------------------------------------------

## 5. 보안 및 품질관리 구조

``` mermaid
flowchart LR
    A[소스코드 개발] --> B[시큐어코딩 점검]
    B --> C[소스코드 취약점 점검]
    C --> D[보완 조치]
    D --> E[재점검]
    E --> F[결과 보고]

    subgraph Security[보안 요건]
        S1[RaonSecure 웹백신]
        S2[스패로우 개발자 라이선스]
        S3[소스코드 점검]
        S4[시큐어코딩 취약점 점검]
        S5[2차 인증]
        S6[패스워드 정책 준수]
    end

    A --> Security
```

------------------------------------------------------------------------

## 6. 아키텍처 구성 요약

  ----------------------------------------------------------------------------
  구분                    구성                         설명
  ----------------------- ---------------------------- -----------------------
  접속 채널               단일 도메인                  PC/태블릿/스마트폰 모두
                                                       동일 URL 사용

  UI                      React.js                     PC/태블릿 UI와 스마트폰
                                                       UI를 별도 구성

  UI 분기                 해상도 기준                  OS 구분이 아닌 접속
                                                       디바이스 해상도
                                                       기준으로 UI 분기

  Backend                 Spring Boot                  전문처리 및 업무 로직은
                                                       단일 백엔드로 공통 구성

  WEB/WAS                 WebtoB / JEUS                메리츠캐피탈 제공
                                                       이중화 환경 사용

  인증                    ID/PW + 2차 인증             문자 또는 카카오 기반
                                                       2차 인증 적용

  회원가입                없음                         메리츠캐피탈에 등록된
                                                       거래처만 로그인 가능

  보안                    웹백신/시큐어코딩/소스점검   RaonSecure, Sparrow,
                                                       보안 인증업체 점검 포함

  연계                    메리츠 내부 시스템           심사, 한도조회, 발주,
                                                       출고 업무 연계

  알림                    카카오/문자                  신용조회 URL, 업무 안내
                                                       발송
  ----------------------------------------------------------------------------
