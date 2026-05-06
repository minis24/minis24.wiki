# 사용자 및 권한 관리 테이블 생성 가이드

Oracle Database 기반 사용자 및 권한 관리 기능을 위한 테이블 생성 및 초기 데이터 등록 가이드입니다.

본 문서는 아래 기능을 위한 테이블 생성 스크립트와 샘플 데이터(INSERT)를 포함합니다.

- 사용자 정보 관리
- Refresh Token 관리
- Role 관리
- 사용자-Role 매핑 관리
- 메뉴 채널 관리
- 공통 시퀀스 관리

---

# 1. 개요

## 구성 테이블

| 구분 | 테이블명 | 설명 |
|---|---|---|
| 사용자 정보 | TM_GNR_USER | 일반 사용자 정보 관리 |
| Refresh Token | TM_REFRESH_TOKEN | JWT Refresh Token 관리 |
| Role 정보 | TM_ROLE_INFO | 시스템 Role 정보 관리 |
| 사용자 Role 매핑 | TR_USER_ROLE_MAPPING | 사용자와 Role 연결 관리 |
| 메뉴 채널 매핑 | TR_MENU_CHANNEL | 메뉴별 채널 서비스 운영 시간 관리 |
| 공통 시퀀스 | TS_SEQ | 테이블별 시퀀스 관리 |

---

# 2. 테이블 설명

## 2.1 사용자 정보 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TM_GNR_USER |
| 설명 | 일반 사용자 정보를 저장하는 테이블 |
| 주요 역할 | 로그인 계정, 비밀번호, 이메일, 상태 정보 관리 |

### 주요 컬럼

| 컬럼명 | 타입 | 설명 |
|---|---|---|
| ESNTL_ID | CHAR(20) | 고유 ID |
| USER_ID | VARCHAR2(20) | 회원 ID |
| USER_NM | VARCHAR2(50) | 회원명 |
| USER_PW | VARCHAR2(200) | 비밀번호 |
| PASSWORD_HINT | VARCHAR2(100) | 비밀번호 힌트 |
| PASSWORD_CNSR | VARCHAR2(100) | 비밀번호 힌트 정답 |
| SEXDSTN_CODE | CHAR(1) | 성별코드 |
| USER_STATUS | VARCHAR2(15) | 사용자 상태 |
| MBTLNUM | VARCHAR2(20) | 휴대폰 번호 |
| MBER_EMAIL_ADRES | VARCHAR2(50) | 이메일 주소 |

### 참고 사항

- 비밀번호는 BCrypt 형태의 암호화 문자열이 저장됩니다.
- USER_STATUS 예시
  - `A` : 활성화
  - `D` : 삭제

---

## 2.2 Refresh Token 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TM_REFRESH_TOKEN |
| 설명 | JWT Refresh Token 정보를 저장하는 테이블 |
| 주요 역할 | 로그인 세션 유지 및 토큰 만료 관리 |

### 주요 컬럼

| 컬럼명 | 설명 |
|---|---|
| TOKEN_ID | Refresh Token ID |
| ESNTL_ID | 사용자 식별자 |
| IS_EXPIRED | 만료 여부 |

---

## 2.3 Role 정보 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TM_ROLE_INFO |
| 설명 | 시스템 Role 정보를 관리하는 테이블 |
| 주요 역할 | 관리자, 일반 사용자 권한 정의 |

### 주요 컬럼

| 컬럼명 | 설명 |
|---|---|
| ROLE_ID | Role 식별 ID |
| ROLE_NM | Role 이름 |
| ROLE_DC | Role 설명 |
| EXPOSURE_YN | 노출 여부 |

### 기본 데이터

| ROLE_ID | ROLE_NM |
|---|---|
| 1 | ADMIN |
| 2 | USER |

---

## 2.4 사용자 Role 매핑 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TR_USER_ROLE_MAPPING |
| 설명 | 사용자와 Role 간의 관계를 관리 |
| 주요 역할 | 사용자 권한 매핑 |

### 관계 구조

```text
TM_GNR_USER.USER_ID
        ↓
TR_USER_ROLE_MAPPING.USER_ID
        ↓
TM_ROLE_INFO.ROLE_ID
```

---

## 2.5 메뉴 채널 매핑 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TR_MENU_CHANNEL |
| 설명 | 메뉴별 채널 서비스 운영 시간을 관리 |
| 주요 역할 | 서비스 오픈/종료 시간 관리 |

---

## 2.6 공통 시퀀스 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TS_SEQ |
| 설명 | 공통 시퀀스 값을 관리 |
| 주요 역할 | 테이블별 시퀀스 관리 |

---

# 3. 전체 실행 스크립트

> 아래 스크립트는 SQL Developer / DBeaver / SQL*Plus 등에서 한 번에 실행 가능합니다.

```sql
--------------------------------------------------------
--  DDL for Table TM_GNR_USER
--------------------------------------------------------

CREATE TABLE TM_GNR_USER
(
    ESNTL_ID            CHAR(20),
    USER_ID             VARCHAR2(20),
    USER_NM             VARCHAR2(50),
    USER_PW             VARCHAR2(200),
    PASSWORD_HINT       VARCHAR2(100),
    PASSWORD_CNSR       VARCHAR2(100),
    SEXDSTN_CODE        CHAR(1),
    USER_STATUS         VARCHAR2(15),
    MBTLNUM             VARCHAR2(20),
    MBER_EMAIL_ADRES    VARCHAR2(50),
    FRST_REGIST_PNTTM   DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM     DATE,
    LAST_UPDUSR_ID      VARCHAR2(20)
);

COMMENT ON COLUMN TM_GNR_USER.ESNTL_ID IS '고유ID';
COMMENT ON COLUMN TM_GNR_USER.USER_ID IS '회원ID';
COMMENT ON COLUMN TM_GNR_USER.USER_NM IS '회원명';
COMMENT ON COLUMN TM_GNR_USER.USER_PW IS '비밀번호';
COMMENT ON COLUMN TM_GNR_USER.PASSWORD_HINT IS '비밀번호 힌트';
COMMENT ON COLUMN TM_GNR_USER.PASSWORD_CNSR IS '비밀번호 힌트 정답';
COMMENT ON COLUMN TM_GNR_USER.SEXDSTN_CODE IS '성별코드 [M:남자,F:여자]';
COMMENT ON COLUMN TM_GNR_USER.USER_STATUS IS '원상태[D:삭제,A:활성화]';
COMMENT ON COLUMN TM_GNR_USER.MBTLNUM IS '이동전화번호';
COMMENT ON COLUMN TM_GNR_USER.MBER_EMAIL_ADRES IS '회원이메일주소';
COMMENT ON COLUMN TM_GNR_USER.FRST_REGIST_PNTTM IS '최초등록일';
COMMENT ON COLUMN TM_GNR_USER.FRST_REGISTER_ID IS '최초등록자';
COMMENT ON COLUMN TM_GNR_USER.LAST_UPDT_PNTTM IS '수정일';
COMMENT ON COLUMN TM_GNR_USER.LAST_UPDUSR_ID IS '수정자';

--------------------------------------------------------
-- 샘플 사용자 데이터
--------------------------------------------------------

INSERT INTO TM_GNR_USER
(
    ESNTL_ID,
    USER_ID,
    USER_NM,
    USER_PW,
    PASSWORD_HINT,
    PASSWORD_CNSR,
    SEXDSTN_CODE,
    USER_STATUS,
    MBTLNUM,
    MBER_EMAIL_ADRES,
    FRST_REGIST_PNTTM,
    FRST_REGISTER_ID
)
VALUES
(
    '1',
    'admin',
    '관리자',
    '$2a$10$xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
    'hint',
    'hint',
    'M',
    'A',
    '01000000000',
    'admin@test.com',
    SYSDATE,
    'SYSTEM'
);

--------------------------------------------------------
--  DDL for Table TM_REFRESH_TOKEN
--------------------------------------------------------

CREATE TABLE TM_REFRESH_TOKEN
(
    TOKEN_ID            VARCHAR2(64),
    ESNTL_ID            VARCHAR2(32),
    IS_EXPIRED          VARCHAR2(1),
    FRST_REGIST_PNTTM   DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM     DATE,
    LAST_UPDUSR_ID      VARCHAR2(20)
);

COMMENT ON COLUMN TM_REFRESH_TOKEN.TOKEN_ID IS '리프레시토큰 ID';
COMMENT ON COLUMN TM_REFRESH_TOKEN.ESNTL_ID IS '사용자식별자';
COMMENT ON COLUMN TM_REFRESH_TOKEN.IS_EXPIRED IS '사용여부';
COMMENT ON COLUMN TM_REFRESH_TOKEN.FRST_REGIST_PNTTM IS '최초 등록시점';
COMMENT ON COLUMN TM_REFRESH_TOKEN.FRST_REGISTER_ID IS '최초등록자';
COMMENT ON COLUMN TM_REFRESH_TOKEN.LAST_UPDT_PNTTM IS '최종수정시점';
COMMENT ON COLUMN TM_REFRESH_TOKEN.LAST_UPDUSR_ID IS '최종수정자';

--------------------------------------------------------
--  DDL for Table TM_ROLE_INFO
--------------------------------------------------------

CREATE TABLE TM_ROLE_INFO
(
    ROLE_ID             VARCHAR2(30),
    ROLE_NM             VARCHAR2(60),
    ROLE_DC             VARCHAR2(200),
    EXPOSURE_YN         VARCHAR2(1),
    FRST_REGIST_PNTTM   DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM     DATE,
    LAST_UPDUSR_ID      VARCHAR2(20)
);

COMMENT ON COLUMN TM_ROLE_INFO.ROLE_ID IS 'ROLE의 식별 ID';
COMMENT ON COLUMN TM_ROLE_INFO.ROLE_NM IS 'ROLE 이름';
COMMENT ON COLUMN TM_ROLE_INFO.ROLE_DC IS 'ROLE 의 상세 설명';
COMMENT ON COLUMN TM_ROLE_INFO.EXPOSURE_YN IS '조회시 노출여부 [Y/N]';

--------------------------------------------------------
-- 기본 ROLE 데이터
--------------------------------------------------------

INSERT INTO TM_ROLE_INFO
(
    ROLE_ID,
    ROLE_NM,
    ROLE_DC,
    EXPOSURE_YN,
    FRST_REGIST_PNTTM,
    FRST_REGISTER_ID
)
VALUES
(
    '1',
    'ADMIN',
    'ADMIN',
    'Y',
    SYSDATE,
    'SYSTEM'
);

INSERT INTO TM_ROLE_INFO
(
    ROLE_ID,
    ROLE_NM,
    ROLE_DC,
    EXPOSURE_YN,
    FRST_REGIST_PNTTM,
    FRST_REGISTER_ID
)
VALUES
(
    '2',
    'USER',
    'USER',
    'Y',
    SYSDATE,
    'SYSTEM'
);

--------------------------------------------------------
--  DDL for Table TR_MENU_CHANNEL
--------------------------------------------------------

CREATE TABLE TR_MENU_CHANNEL
(
    MENU_ID            VARCHAR2(20),
    CHANNEL_ID         VARCHAR2(2),
    SERVICE_OPEN_DT    VARCHAR2(14),
    SERVICE_CLOSE_DT   VARCHAR2(14)
);

COMMENT ON COLUMN TR_MENU_CHANNEL.MENU_ID IS '메뉴 식별자';
COMMENT ON COLUMN TR_MENU_CHANNEL.CHANNEL_ID IS '채널 구분 식별자';
COMMENT ON COLUMN TR_MENU_CHANNEL.SERVICE_OPEN_DT IS '서비스 시작 시간 설정';
COMMENT ON COLUMN TR_MENU_CHANNEL.SERVICE_CLOSE_DT IS '서비스 종료 시간 설정';

--------------------------------------------------------
--  DDL for Table TR_USER_ROLE_MAPPING
--------------------------------------------------------

CREATE TABLE TR_USER_ROLE_MAPPING
(
    SEQ                 VARCHAR2(20),
    ESNTL_ID            VARCHAR2(20),
    USER_ID             VARCHAR2(20),
    ROLE_ID             VARCHAR2(20),
    FRST_REGIST_PNTTM   DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM     DATE,
    LAST_UPDUSR_ID      VARCHAR2(20)
);

--------------------------------------------------------
--  DDL for Table TS_SEQ
--------------------------------------------------------

CREATE TABLE TS_SEQ
(
    TNAME   VARCHAR2(50),
    SEQ     VARCHAR2(20)
);
```

---

# 4. 실행 후 확인

## 생성 테이블 확인

```sql
SELECT TABLE_NAME
FROM USER_TABLES
WHERE TABLE_NAME IN
(
    'TM_GNR_USER',
    'TM_REFRESH_TOKEN',
    'TM_ROLE_INFO',
    'TR_MENU_CHANNEL',
    'TR_USER_ROLE_MAPPING',
    'TS_SEQ'
)
ORDER BY TABLE_NAME;
```

## COMMENT 확인

```sql
SELECT TABLE_NAME,
       COLUMN_NAME,
       COMMENTS
FROM USER_COL_COMMENTS
WHERE TABLE_NAME IN
(
    'TM_GNR_USER',
    'TM_REFRESH_TOKEN',
    'TM_ROLE_INFO',
    'TR_MENU_CHANNEL',
    'TR_USER_ROLE_MAPPING',
    'TS_SEQ'
)
ORDER BY TABLE_NAME, COLUMN_NAME;
```

---

# 5. 참고 사항

## 5.1 더블쿼트 제거

원본 DDL에는 `"TM_GNR_USER"` 와 같이 더블쿼트가 포함되어 있었으나, 본 가이드에서는 Oracle 표준 방식으로 더블쿼트를 제거하였습니다.

```sql
CREATE TABLE TM_GNR_USER
(
    USER_ID VARCHAR2(20)
);
```

## 5.2 PRIMARY KEY 및 INDEX 미정의

현재 스크립트에는 PRIMARY KEY / FOREIGN KEY / INDEX가 정의되어 있지 않습니다.

운영 환경에서는 아래 항목 추가를 권장합니다.

- PRIMARY KEY
- UNIQUE INDEX
- FOREIGN KEY
- NOT NULL 제약조건
- DEFAULT 값
- TABLESPACE
- 권한 설정

## 5.3 비밀번호 저장 방식

비밀번호는 BCrypt 형태의 암호화 문자열로 저장됩니다.

예시:

```text
$2a$10$DYY/j3cXXq.QloNGhuUY6eWkGBIlPY7DEh/9RaSog.OrINbn24BVi
```

애플리케이션에서는 BCryptPasswordEncoder 등을 사용하여 검증해야 합니다.

---

# 6. 권장 파일명

```text
USER_ROLE_TABLE_CREATE_GUIDE.md
```