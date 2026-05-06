# 게시판(BBS) 테이블 생성 가이드

게시판 기능 구성을 위한 테이블 생성 스크립트입니다.

- 게시판 마스터 관리
- 게시물 관리
- 게시물 본문 관리
- 첨부파일 관리
- 게시판 사용 관리
- 게시판 템플릿 관리

구성으로 이루어져 있습니다.

---

# 1. 게시물 테이블 (TM_BBS)

게시판의 게시물 정보를 저장하는 테이블입니다.

## 테이블 생성 스크립트

```sql
CREATE TABLE TM_BBS
(
    NTT_ID              VARCHAR2(20),
    BBS_ID              VARCHAR2(10),
    NTT_NO              NUMBER(20,0),
    NTT_SJ              VARCHAR2(2000),
    NTT_CN              CLOB,
    REPLY_AT            CHAR(1),
    PARNTSCTT_NO        NUMBER(10,0),
    REPLY_LC            NUMBER(8,0),
    SORT_ORDR           NUMBER(8,0),
    RDCNT               NUMBER(10,0),
    USE_AT              CHAR(1),
    NTCE_BGNDE          CHAR(20),
    NTCE_ENDDE          CHAR(20),
    NTCR_ID             VARCHAR2(20),
    NTCR_NM             VARCHAR2(20),
    PASSWORD            VARCHAR2(200),
    ATCH_FILE_ID        VARCHAR2(20),
    FRST_REGIST_PNTTM  DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM    DATE,
    LAST_UPDUSR_ID      VARCHAR2(20)
);
```

## 컬럼 설명

| 컬럼명 | 설명 |
|---|---|
| NTT_ID | 게시물 아이디 |
| BBS_ID | 게시판 아이디 |
| NTT_NO | 게시물 번호 |
| NTT_SJ | 게시물 제목 |
| NTT_CN | 게시물 내용 |
| REPLY_AT | 댓글 여부 |
| PARNTSCTT_NO | 부모글 번호 |
| REPLY_LC | 댓글 위치 |
| SORT_ORDR | 정렬 순서 |
| RDCNT | 조회수 |
| USE_AT | 사용 여부 |
| NTCE_BGNDE | 게시 시작일 |
| NTCE_ENDDE | 게시 종료일 |
| NTCR_ID | 게시자 아이디 |
| NTCR_NM | 게시자명 |
| PASSWORD | 게시물 비밀번호 |
| ATCH_FILE_ID | 첨부파일 아이디 |

---

# 2. 첨부파일 테이블 (TM_BBS_ATCH_FILE)

게시물 첨부파일 정보를 저장하는 테이블입니다.

## 테이블 생성 스크립트

```sql
CREATE TABLE TM_BBS_ATCH_FILE
(
    ATCH_FILE_ID        VARCHAR2(20),
    FILE_SN             NUMBER(8,0),
    FILE_STRE_COURS     VARCHAR2(2000),
    STRE_FILE_NM        VARCHAR2(255),
    ORIGNL_FILE_NM      VARCHAR2(255),
    FILE_EXTSN          VARCHAR2(20),
    FILE_CN             VARCHAR2(2000),
    FILE_SIZE           NUMBER(8,0),
    FRST_REGIST_PNTTM  DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM    DATE,
    LAST_UPDUSR_ID      VARCHAR2(20),
    USE_AT              VARCHAR2(1)
);
```

## 주요 컬럼 설명

| 컬럼명 | 설명 |
|---|---|
| ATCH_FILE_ID | 첨부파일 일련번호 |
| FILE_SN | 첨부파일 순번 |
| FILE_STRE_COURS | 파일 저장 경로 |
| STRE_FILE_NM | 저장 파일명 |
| ORIGNL_FILE_NM | 원본 파일명 |
| FILE_EXTSN | 파일 확장자 |
| FILE_SIZE | 파일 크기 |

---

# 3. 게시물 본문 테이블 (TM_BBS_CONTENT)

게시물 본문(CLOB) 데이터를 별도 관리하기 위한 테이블입니다.

## 테이블 생성 스크립트

```sql
CREATE TABLE TM_BBS_CONTENT
(
    BBS_ID              VARCHAR2(20),
    NTT_ID              VARCHAR2(20),
    NTT_CN              CLOB,
    FRST_REGIST_PNTTM  DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM    DATE,
    LAST_UPDUSR_ID      VARCHAR2(20)
);
```

---

# 4. 게시판 마스터 테이블 (TM_BBS_MASTER)

게시판 기본 설정 및 속성을 관리하는 테이블입니다.

## 테이블 생성 스크립트

```sql
CREATE TABLE TM_BBS_MASTER
(
    BBS_ID                     VARCHAR2(10),
    BBS_NM                     VARCHAR2(255),
    BBS_INTRCN                 VARCHAR2(2400),
    BBS_TY_CODE                CHAR(6),
    BBS_ATTRB_CODE             CHAR(6),
    REPLY_POSBL_AT             CHAR(1),
    FILE_ATCH_POSBL_AT         CHAR(1),
    ATCH_POSBL_FILE_NUMBER     NUMBER(2,0),
    ATCH_POSBL_FILE_SIZE       NUMBER(8,0),
    USE_AT                     CHAR(1),
    TEMPLATE_ID                CHAR(20),
    FRST_REGISTER_ID           VARCHAR2(20),
    FRST_REGIST_PNTTM         DATE,
    LAST_UPDUSR_ID             VARCHAR2(20),
    LAST_UPDT_PNTTM           DATE
);
```

## 주요 기능

- 게시판 유형 관리
- 첨부파일 허용 여부 관리
- 댓글 허용 여부 관리
- 게시판 템플릿 연결 관리

---

# 5. 게시판 템플릿 테이블 (TM_BBS_TEMPLATE)

게시판 UI 템플릿 정보를 관리하는 테이블입니다.

## 테이블 생성 스크립트

```sql
CREATE TABLE TM_BBS_TEMPLATE
(
    TEMPLATE_ID          CHAR(20),
    TEMPLATE_NM          VARCHAR2(255),
    TEMPLATE_COURS       VARCHAR2(2000),
    USE_AT               CHAR(1),
    TEMPLATE_SE_CODE     CHAR(6),
    FRST_REGISTER_ID     VARCHAR2(20),
    FRST_REGIST_PNTTM   DATE,
    LAST_UPDUSR_ID       VARCHAR2(20),
    LAST_UPDT_PNTTM     DATE
);
```

---

# 6. 게시판 사용 관리 테이블 (TM_BBS_USE)

게시판 사용 대상 및 사용 여부를 관리하는 테이블입니다.

## 테이블 생성 스크립트

```sql
CREATE TABLE TM_BBS_USE
(
    BBS_ID              CHAR(20),
    TRGET_ID            CHAR(20),
    USE_AT              CHAR(1),
    REGIST_SE_CODE      CHAR(6),
    FRST_REGIST_PNTTM  DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM    DATE,
    LAST_UPDUSR_ID      VARCHAR2(20)
);
```

## 주요 컬럼 설명

| 컬럼명 | 설명 |
|---|---|
| BBS_ID | 게시판 아이디 |
| TRGET_ID | 대상 시스템 아이디 |
| USE_AT | 사용 여부 |
| REGIST_SE_CODE | 등록 구분 코드 |

---

# 참고 사항

- Oracle 기준으로 작성된 DDL입니다.
- 게시물 본문은 CLOB 타입으로 저장됩니다.
- 게시물과 첨부파일은 `ATCH_FILE_ID` 기준으로 연결됩니다.
- 실제 운영 시 PK/INDEX/FK 정책은 프로젝트 표준에 따라 추가 정의가 필요합니다.