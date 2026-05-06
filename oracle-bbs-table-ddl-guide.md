# 게시판(BBS) 테이블 생성 가이드

게시판 기능 구성을 위한 Oracle Database DDL 생성 가이드입니다.

본 문서는 게시판 기능에 필요한 테이블 구조를 설명하고, 마지막에 전체 테이블 생성 및 COMMENT 등록 스크립트를 한 번에 실행할 수 있도록 통합 스크립트를 제공합니다.

---

# 1. 개요

게시판(BBS) 기능은 게시판 정보, 게시물, 게시물 본문, 첨부파일, 게시판 사용 대상, 게시판 템플릿 정보를 관리하기 위해 여러 개의 테이블로 구성됩니다.

## 구성 테이블

| 구분 | 테이블명 | 설명 |
|---|---|---|
| 게시물 | TM_BBS | 게시글의 제목, 작성자, 조회수, 게시 기간 등 기본 정보를 관리 |
| 첨부파일 | TM_BBS_ATCH_FILE | 게시글에 첨부된 파일의 경로, 파일명, 확장자, 크기 등을 관리 |
| 게시물 본문 | TM_BBS_CONTENT | 게시글 본문 내용을 CLOB 형태로 별도 관리 |
| 게시판 마스터 | TM_BBS_MASTER | 게시판명, 게시판 유형, 댓글 가능 여부, 첨부 가능 여부 등 게시판 설정 관리 |
| 게시판 템플릿 | TM_BBS_TEMPLATE | 게시판 화면 템플릿 경로 및 템플릿 유형 관리 |
| 게시판 사용 관리 | TM_BBS_USE | 게시판 사용 대상 및 사용 여부 관리 |
| 게시물-첨부파일 매핑 | TR_BBS_ATCH_FILE | 게시판, 게시글, 첨부파일 간의 연결 관계 관리 |

---

---

# 2. 테이블별 설명

## 2.1 게시물 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TM_BBS |
| 설명 | 게시판의 게시물 정보를 저장하는 테이블 |
| 주요 역할 | 게시글 제목, 게시자, 조회수, 게시 기간, 첨부파일 ID 등을 관리 |

### 주요 컬럼

| 컬럼명 | 타입 | 설명 |
|---|---|---|
| NTT_ID | VARCHAR2(20) | 게시물 아이디 |
| BBS_ID | VARCHAR2(10) | 게시판 아이디 |
| NTT_NO | NUMBER(20,0) | 게시물 번호 |
| NTT_SJ | VARCHAR2(2000) | 게시물 제목 |
| NTT_CN | CLOB | 게시물 내용 |
| REPLY_AT | CHAR(1) | 댓글 여부 |
| PARNTSCTT_NO | NUMBER(10,0) | 부모글 번호 |
| REPLY_LC | NUMBER(8,0) | 댓글 위치 |
| SORT_ORDR | NUMBER(8,0) | 정렬 순서 |
| RDCNT | NUMBER(10,0) | 조회수 |
| USE_AT | CHAR(1) | 사용 여부 |
| NTCE_BGNDE | CHAR(20) | 게시 시작일 |
| NTCE_ENDDE | CHAR(20) | 게시 종료일 |
| NTCR_ID | VARCHAR2(20) | 게시자 아이디 |
| NTCR_NM | VARCHAR2(20) | 게시자명 |
| PASSWORD | VARCHAR2(200) | 패스워드 |
| ATCH_FILE_ID | VARCHAR2(20) | 게시물 첨부파일 아이디 |
| FRST_REGIST_PNTTM | DATE | 최초등록시점 |
| FRST_REGISTER_ID | VARCHAR2(20) | 최초등록자 아이디 |
| LAST_UPDT_PNTTM | DATE | 최종수정시점 |
| LAST_UPDUSR_ID | VARCHAR2(20) | 최종수정자 아이디 |

---

## 2.2 첨부파일 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TM_BBS_ATCH_FILE |
| 설명 | 게시물에 첨부된 파일 정보를 저장하는 테이블 |
| 주요 역할 | 첨부파일 경로, 저장 파일명, 원본 파일명, 확장자, 파일 크기 등을 관리 |

### 주요 컬럼

| 컬럼명 | 타입 | 설명 |
|---|---|---|
| ATCH_FILE_ID | VARCHAR2(20) | 첨부파일 일련번호 |
| FILE_SN | NUMBER(8,0) | 첨부파일 순서 |
| FILE_STRE_COURS | VARCHAR2(2000) | 첨부파일 경로 |
| STRE_FILE_NM | VARCHAR2(255) | 첨부파일 명칭 |
| ORIGNL_FILE_NM | VARCHAR2(255) | 첨부파일 본명칭 |
| FILE_EXTSN | VARCHAR2(20) | 첨부파일 확장자 |
| FILE_CN | VARCHAR2(2000) | 첨부파일 설명 |
| FILE_SIZE | NUMBER(8,0) | 첨부파일 용량 |
| USE_AT | VARCHAR2(1) | 사용유무 |

---

## 2.3 게시물 본문 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TM_BBS_CONTENT |
| 설명 | 게시물 본문 내용을 별도로 저장하는 테이블 |
| 주요 역할 | CLOB 타입의 게시물 본문 데이터를 분리 관리 |

### 주요 컬럼

| 컬럼명 | 타입 | 설명 |
|---|---|---|
| BBS_ID | VARCHAR2(20) | 게시판 아이디 |
| NTT_ID | VARCHAR2(20) | 게시물 아이디 |
| NTT_CN | CLOB | 게시물 내용 |
| FRST_REGIST_PNTTM | DATE | 최초등록시점 |
| FRST_REGISTER_ID | VARCHAR2(20) | 최초등록자 아이디 |
| LAST_UPDT_PNTTM | DATE | 최종수정시점 |
| LAST_UPDUSR_ID | VARCHAR2(20) | 최종수정자 아이디 |

---

## 2.4 게시판 마스터 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TM_BBS_MASTER |
| 설명 | 게시판의 기본 설정 정보를 관리하는 테이블 |
| 주요 역할 | 게시판명, 게시판 유형, 댓글 가능 여부, 파일 첨부 가능 여부, 템플릿 정보를 관리 |

### 주요 컬럼

| 컬럼명 | 타입 | 설명 |
|---|---|---|
| BBS_ID | VARCHAR2(10) | 게시판 아이디 |
| BBS_NM | VARCHAR2(255) | 게시판 명 |
| BBS_INTRCN | VARCHAR2(2400) | 게시판 소개 |
| BBS_TY_CODE | CHAR(6) | 게시판 유형코드 |
| BBS_ATTRB_CODE | CHAR(6) | 게시판 속성코드 |
| REPLY_POSBL_AT | CHAR(1) | 답장가능여부 |
| FILE_ATCH_POSBL_AT | CHAR(1) | 파일첨부가능여부 |
| ATCH_POSBL_FILE_NUMBER | NUMBER(2,0) | 첨부가능파일숫자 |
| ATCH_POSBL_FILE_SIZE | NUMBER(8,0) | 첨부가능파일사이즈 |
| USE_AT | CHAR(1) | 사용여부 |
| TEMPLATE_ID | CHAR(20) | 템플릿 아이디 |
| FRST_REGISTER_ID | VARCHAR2(20) | 최초등록자 아이디 |
| FRST_REGIST_PNTTM | DATE | 최초등록시점 |
| LAST_UPDUSR_ID | VARCHAR2(20) | 최종수정자 아이디 |
| LAST_UPDT_PNTTM | DATE | 최종수정시점 |

---

## 2.5 게시판 템플릿 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TM_BBS_TEMPLATE |
| 설명 | 게시판 템플릿 정보를 관리하는 테이블 |
| 주요 역할 | 템플릿 명, 템플릿 경로, 사용 여부, 템플릿 구분코드 관리 |

### 주요 컬럼

| 컬럼명 | 타입 | 설명 |
|---|---|---|
| TEMPLATE_ID | CHAR(20) | 템플릿 아이디 |
| TEMPLATE_NM | VARCHAR2(255) | 템플릿 명 |
| TEMPLATE_COURS | VARCHAR2(2000) | 템플릿 경로 |
| USE_AT | CHAR(1) | 사용여부 |
| TEMPLATE_SE_CODE | CHAR(6) | 템플릿 구분코드 |
| FRST_REGISTER_ID | VARCHAR2(20) | 최초등록자 아이디 |
| FRST_REGIST_PNTTM | DATE | 최초등록시점 |
| LAST_UPDUSR_ID | VARCHAR2(20) | 최종수정자 아이디 |
| LAST_UPDT_PNTTM | DATE | 최종수정시점 |

---

## 2.6 게시판 사용 관리 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TM_BBS_USE |
| 설명 | 게시판 사용 대상 및 사용 여부를 관리하는 테이블 |
| 주요 역할 | 특정 시스템, 커뮤니티, 동호회 등에서 게시판 사용 여부를 관리 |

### 주요 컬럼

| 컬럼명 | 타입 | 설명 |
|---|---|---|
| BBS_ID | CHAR(20) | 게시판 아이디 |
| TRGET_ID | CHAR(20) | 대상시스템 아이디 |
| USE_AT | CHAR(1) | 사용여부 |
| REGIST_SE_CODE | CHAR(6) | 등록 구분 |
| FRST_REGIST_PNTTM | DATE | 최초등록시점 |
| FRST_REGISTER_ID | VARCHAR2(20) | 최초등록자 아이디 |
| LAST_UPDT_PNTTM | DATE | 최종수정시점 |
| LAST_UPDUSR_ID | VARCHAR2(20) | 최종수정자 아이디 |


## 2.7 게시물-첨부파일 매핑 테이블

| 항목 | 내용 |
|---|---|
| 테이블명 | TR_BBS_ATCH_FILE |
| 설명 | 게시판, 게시글, 첨부파일 간의 매핑 관계를 관리하는 테이블 |
| 주요 역할 | 게시글과 첨부파일을 연결하는 관계 정보 관리 |

### 주요 컬럼

| 컬럼명 | 타입 | 설명 |
|---|---|---|
| SEQ | VARCHAR2(20) | 일련번호 |
| BBS_ID | VARCHAR2(20) | 게시판 일련번호 |
| NTT_ID | VARCHAR2(20) | 게시글 일련번호 |
| ATCH_FILE_ID | VARCHAR2(20) | 첨부파일 일련번호 |
| FRST_REGIST_PNTTM | DATE | 최초등록시점 |
| FRST_REGISTER_ID | VARCHAR2(20) | 최초등록자 아이디 |
| LAST_UPDT_PNTTM | DATE | 최종수정시점 |
| LAST_IPDUST_ID | VARCHAR2(20) | 최종수정자 아이디 |

> 참고: `LAST_IPDUST_ID` 컬럼명은 오타 가능성이 있어 보입니다.  
> 기존 공통 컬럼 규칙이 `LAST_UPDUSR_ID`라면 변경 여부를 검토하는 것이 좋습니다.



---

# 3. 전체 실행 스크립트

아래 스크립트는 게시판 기능에 필요한 테이블과 COMMENT를 한 번에 생성하는 통합 실행 스크립트입니다.

> SQL Developer, DBeaver, SQL*Plus 등에서 한 번에 복사하여 실행할 수 있습니다.

```sql
--------------------------------------------------------
--  DDL for Table TM_BBS
--------------------------------------------------------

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
    FRST_REGIST_PNTTM   DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM     DATE,
    LAST_UPDUSR_ID      VARCHAR2(20)
);

COMMENT ON COLUMN TM_BBS.NTT_ID IS '게시물 아이디';
COMMENT ON COLUMN TM_BBS.BBS_ID IS '게시판 아이디';
COMMENT ON COLUMN TM_BBS.NTT_NO IS '게시물 번호';
COMMENT ON COLUMN TM_BBS.NTT_SJ IS '게시물 제목';
COMMENT ON COLUMN TM_BBS.NTT_CN IS '게시물 내용';
COMMENT ON COLUMN TM_BBS.REPLY_AT IS '댓글여부';
COMMENT ON COLUMN TM_BBS.PARNTSCTT_NO IS '부모글 번호';
COMMENT ON COLUMN TM_BBS.REPLY_LC IS '댓글위치';
COMMENT ON COLUMN TM_BBS.SORT_ORDR IS '정렬순서(DESC,ASC)';
COMMENT ON COLUMN TM_BBS.RDCNT IS '조회수';
COMMENT ON COLUMN TM_BBS.USE_AT IS '사용여부';
COMMENT ON COLUMN TM_BBS.NTCE_BGNDE IS '게시 시작일';
COMMENT ON COLUMN TM_BBS.NTCE_ENDDE IS '게시 종료일';
COMMENT ON COLUMN TM_BBS.NTCR_ID IS '게시자 아이디';
COMMENT ON COLUMN TM_BBS.NTCR_NM IS '게시자명';
COMMENT ON COLUMN TM_BBS.PASSWORD IS '패스워드';
COMMENT ON COLUMN TM_BBS.ATCH_FILE_ID IS '게시물 첨부파일 아이디';
COMMENT ON COLUMN TM_BBS.FRST_REGIST_PNTTM IS '최초등록시점';
COMMENT ON COLUMN TM_BBS.FRST_REGISTER_ID IS '최초등록자 아이디';
COMMENT ON COLUMN TM_BBS.LAST_UPDT_PNTTM IS '최종수정시점';
COMMENT ON COLUMN TM_BBS.LAST_UPDUSR_ID IS '최종수정자 아이디';

--------------------------------------------------------
--  DDL for Table TM_BBS_ATCH_FILE
--------------------------------------------------------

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
    FRST_REGIST_PNTTM   DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM     DATE,
    LAST_UPDUSR_ID      VARCHAR2(20),
    USE_AT              VARCHAR2(1)
);

COMMENT ON COLUMN TM_BBS_ATCH_FILE.ATCH_FILE_ID IS '첨부파일 일련번호';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.FILE_SN IS '첨부파일순서-동일한 첨부파일 일련번호의 파일의 순번';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.FILE_STRE_COURS IS '첨부파일 경로';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.STRE_FILE_NM IS '첨부파일 명칭';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.ORIGNL_FILE_NM IS '첨부파일 본명칭';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.FILE_EXTSN IS '첨부파일 확장자';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.FILE_CN IS '첨부파일 설명';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.FILE_SIZE IS '첨부파일 용량';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.FRST_REGIST_PNTTM IS '최초등록시간';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.FRST_REGISTER_ID IS '최초 등록자';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.LAST_UPDT_PNTTM IS '최종 수정시간';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.LAST_UPDUSR_ID IS '최종 수정자';
COMMENT ON COLUMN TM_BBS_ATCH_FILE.USE_AT IS '사용유무';

--------------------------------------------------------
--  DDL for Table TM_BBS_CONTENT
--------------------------------------------------------

CREATE TABLE TM_BBS_CONTENT
(
    BBS_ID              VARCHAR2(20),
    NTT_ID              VARCHAR2(20),
    NTT_CN              CLOB,
    FRST_REGIST_PNTTM   DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM     DATE,
    LAST_UPDUSR_ID      VARCHAR2(20)
);

COMMENT ON COLUMN TM_BBS_CONTENT.BBS_ID IS '게시판 아이디';
COMMENT ON COLUMN TM_BBS_CONTENT.NTT_ID IS '게시물 아이디';
COMMENT ON COLUMN TM_BBS_CONTENT.NTT_CN IS '게시물 내용';
COMMENT ON COLUMN TM_BBS_CONTENT.FRST_REGIST_PNTTM IS '최초등록시점';
COMMENT ON COLUMN TM_BBS_CONTENT.FRST_REGISTER_ID IS '최초등록자 아이디';
COMMENT ON COLUMN TM_BBS_CONTENT.LAST_UPDT_PNTTM IS '최종수정시점';
COMMENT ON COLUMN TM_BBS_CONTENT.LAST_UPDUSR_ID IS '최종수정자 아이디';

--------------------------------------------------------
--  DDL for Table TM_BBS_MASTER
--------------------------------------------------------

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
    FRST_REGIST_PNTTM          DATE,
    LAST_UPDUSR_ID             VARCHAR2(20),
    LAST_UPDT_PNTTM            DATE
);

COMMENT ON COLUMN TM_BBS_MASTER.BBS_ID IS '게시판 아이디';
COMMENT ON COLUMN TM_BBS_MASTER.BBS_NM IS '게시판 명 ';
COMMENT ON COLUMN TM_BBS_MASTER.BBS_INTRCN IS '게시판 소개';
COMMENT ON COLUMN TM_BBS_MASTER.BBS_TY_CODE IS '게시판 유형코드[BBST01 : 일반게시판,익명게시판,공지게시판,공지게시판]';
COMMENT ON COLUMN TM_BBS_MASTER.BBS_ATTRB_CODE IS '게시판 속성코드';
COMMENT ON COLUMN TM_BBS_MASTER.REPLY_POSBL_AT IS '답장가능여부';
COMMENT ON COLUMN TM_BBS_MASTER.FILE_ATCH_POSBL_AT IS '파일첨부가능여부';
COMMENT ON COLUMN TM_BBS_MASTER.ATCH_POSBL_FILE_NUMBER IS '첨부가능파일숫자';
COMMENT ON COLUMN TM_BBS_MASTER.ATCH_POSBL_FILE_SIZE IS '첨부가능파일사이즈 ';
COMMENT ON COLUMN TM_BBS_MASTER.USE_AT IS '사용여부';
COMMENT ON COLUMN TM_BBS_MASTER.TEMPLATE_ID IS '템플릿 아이디';
COMMENT ON COLUMN TM_BBS_MASTER.FRST_REGISTER_ID IS '최초등록자 아이디';
COMMENT ON COLUMN TM_BBS_MASTER.FRST_REGIST_PNTTM IS '최초등록시점';
COMMENT ON COLUMN TM_BBS_MASTER.LAST_UPDUSR_ID IS '최종수정자 아이디';
COMMENT ON COLUMN TM_BBS_MASTER.LAST_UPDT_PNTTM IS '최종수정시점';

--------------------------------------------------------
--  DDL for Table TM_BBS_TEMPLATE
--------------------------------------------------------

CREATE TABLE TM_BBS_TEMPLATE
(
    TEMPLATE_ID          CHAR(20),
    TEMPLATE_NM          VARCHAR2(255),
    TEMPLATE_COURS       VARCHAR2(2000),
    USE_AT               CHAR(1),
    TEMPLATE_SE_CODE     CHAR(6),
    FRST_REGISTER_ID     VARCHAR2(20),
    FRST_REGIST_PNTTM    DATE,
    LAST_UPDUSR_ID       VARCHAR2(20),
    LAST_UPDT_PNTTM      DATE
);

--------------------------------------------------------
--  DDL for Table TM_BBS_USE
--------------------------------------------------------

CREATE TABLE TM_BBS_USE
(
    BBS_ID              CHAR(20),
    TRGET_ID            CHAR(20),
    USE_AT              CHAR(1),
    REGIST_SE_CODE      CHAR(6),
    FRST_REGIST_PNTTM   DATE,
    FRST_REGISTER_ID    VARCHAR2(20),
    LAST_UPDT_PNTTM     DATE,
    LAST_UPDUSR_ID      VARCHAR2(20)
);

COMMENT ON COLUMN TM_BBS_USE.BBS_ID IS '게시판 아이디';
COMMENT ON COLUMN TM_BBS_USE.TRGET_ID IS '대상시스템 아이디:SYSTEM_DEFAULT_BOARD,동호회,커뮤니티';
COMMENT ON COLUMN TM_BBS_USE.USE_AT IS '사용여부';
COMMENT ON COLUMN TM_BBS_USE.REGIST_SE_CODE IS '등록 구분 COM001[단일 게시판 이용등록:REGC01,커뮤니티 등록:REGC02,동호회 등록:REGC03]';
COMMENT ON COLUMN TM_BBS_USE.FRST_REGIST_PNTTM IS '최초등록시점';
COMMENT ON COLUMN TM_BBS_USE.FRST_REGISTER_ID IS '최초등록자 아이디';
COMMENT ON COLUMN TM_BBS_USE.LAST_UPDT_PNTTM IS '최종수정시점';
COMMENT ON COLUMN TM_BBS_USE.LAST_UPDUSR_ID IS '최종수정자 아이디';


--------------------------------------------------------
--  DDL for Table TR_BBS_ATCH_FILE
--------------------------------------------------------

  CREATE TABLE "TR_BBS_ATCH_FILE" 
   (	"SEQ" VARCHAR2(20), 
	"BBS_ID" VARCHAR2(20), 
	"NTT_ID" VARCHAR2(20), 
	"ATCH_FILE_ID" VARCHAR2(20), 
	"FRST_REGIST_PNTTM" DATE, 
	"FRST_REGISTER_ID" VARCHAR2(20), 
	"LAST_UPDT_PNTTM" DATE, 
	"LAST_IPDUST_ID" VARCHAR2(20)
   ) ;

   COMMENT ON COLUMN "TR_BBS_ATCH_FILE"."SEQ" IS '일련번호';
   COMMENT ON COLUMN "TR_BBS_ATCH_FILE"."BBS_ID" IS '게시판 일련번호';
   COMMENT ON COLUMN "TR_BBS_ATCH_FILE"."NTT_ID" IS '게시글 일련번호';
   COMMENT ON COLUMN "TR_BBS_ATCH_FILE"."ATCH_FILE_ID" IS '첨부파일일련번호';

```

---

# 4. 실행 후 확인 방법

테이블이 정상 생성되었는지 아래 쿼리로 확인할 수 있습니다.

```sql
SELECT TABLE_NAME
FROM USER_TABLES
WHERE TABLE_NAME IN (
    'TM_BBS',
    'TM_BBS_ATCH_FILE',
    'TM_BBS_CONTENT',
    'TM_BBS_MASTER',
    'TM_BBS_TEMPLATE',
    'TM_BBS_USE',   
    'TR_BBS_ATCH_FILE'
)
ORDER BY TABLE_NAME;
```

컬럼 COMMENT가 정상 등록되었는지 확인하려면 아래 쿼리를 실행합니다.

```sql
SELECT TABLE_NAME,
       COLUMN_NAME,
       COMMENTS
FROM USER_COL_COMMENTS
WHERE TABLE_NAME IN (
    'TM_BBS',
    'TM_BBS_ATCH_FILE',
    'TM_BBS_CONTENT',
    'TM_BBS_MASTER',
    'TM_BBS_TEMPLATE',
    'TM_BBS_USE',
    'TR_BBS_ATCH_FILE'
)
ORDER BY TABLE_NAME, COLUMN_NAME;
```

---

# 5. 참고 사항

## 5.1 더블쿼트 제거

원본 스크립트에는 아래와 같이 테이블명과 컬럼명에 더블쿼트가 포함되어 있습니다.

```sql
CREATE TABLE "TM_BBS"
(
    "NTT_ID" VARCHAR2(20)
);
```

Oracle에서는 더블쿼트를 사용하지 않아도 객체명이 대문자로 생성됩니다.

따라서 본 가이드에서는 실행 편의성과 유지보수성을 위해 더블쿼트를 제거했습니다.

```sql
CREATE TABLE TM_BBS
(
    NTT_ID VARCHAR2(20)
);
```

## 5.2 PRIMARY KEY 미정의

현재 스크립트에는 PRIMARY KEY가 정의되어 있지 않습니다.

따라서 실제 운영 환경에서는 프로젝트 표준에 따라 아래 항목을 추가 검토해야 합니다.

- PRIMARY KEY
- FOREIGN KEY
- INDEX
- NOT NULL 제약조건
- DEFAULT 값
- 테이블스페이스
- 권한 부여

## 5.3 첨부파일 연결 기준

게시물 테이블 `TM_BBS`의 `ATCH_FILE_ID`와 첨부파일 테이블 `TM_BBS_ATCH_FILE`의 `ATCH_FILE_ID`를 기준으로 게시물과 첨부파일을 연결할 수 있습니다.

```text
TM_BBS.ATCH_FILE_ID = TM_BBS_ATCH_FILE.ATCH_FILE_ID
```

다만 현재 스크립트에는 FOREIGN KEY 제약조건이 정의되어 있지 않으므로, 실제 참조 무결성 보장이 필요한 경우 FK 추가 여부를 검토해야 합니다.

## 5.4 게시물 본문 분리 구조

`TM_BBS` 테이블에도 `NTT_CN` 컬럼이 있고, `TM_BBS_CONTENT` 테이블에도 `NTT_CN` 컬럼이 존재합니다.

```text
TM_BBS.NTT_CN
TM_BBS_CONTENT.NTT_CN
```

두 테이블 모두 게시물 내용을 저장할 수 있는 구조이므로, 실제 애플리케이션에서 어느 테이블을 기준으로 본문을 관리할지 확인이 필요합니다.

일반적으로는 아래와 같이 역할을 분리할 수 있습니다.

| 테이블 | 역할 |
|---|---|
| TM_BBS | 게시물 기본 정보 및 요약 정보 관리 |
| TM_BBS_CONTENT | 대용량 게시물 본문 내용 관리 |



## 5.5 TR_BBS_ATCH_FILE 추가 목적

`TR_BBS_ATCH_FILE` 테이블은 게시글과 첨부파일 간의 관계를 관리하기 위한 매핑 테이블입니다.

기존 `TM_BBS` 테이블에도 `ATCH_FILE_ID` 컬럼이 존재하지만, 별도 매핑 테이블을 두면 게시글과 첨부파일의 관계를 더 유연하게 관리할 수 있습니다.

예를 들어 하나의 게시글에 여러 첨부파일을 연결하거나, 첨부파일 관계 정보를 별도로 관리해야 하는 경우 활용할 수 있습니다.

## 5.6 첨부파일 연결 구조

```text
TM_BBS.NTT_ID
        ↓
TR_BBS_ATCH_FILE.NTT_ID
        ↓
TR_BBS_ATCH_FILE.ATCH_FILE_ID
        ↓
TM_BBS_ATCH_FILE.ATCH_FILE_ID
```
---

# 6. 권장 파일명

GitHub에 업로드하는 경우 아래 파일명을 권장합니다.

```text
BBS_TABLE_CREATE_GUIDE.md
```