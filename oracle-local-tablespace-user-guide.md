# Oracle 로컬 DB 테이블스페이스 및 사용자 생성 가이드

> 본 문서는 로컬 PC의 Docker 환경에 설치한 Oracle DB에서 **테이블스페이스 생성**, **사용자 생성**, **권한 부여**, **접속 확인**까지 수행하는 절차를 정리한 가이드입니다.  


---

## 1. 문서 개요

Oracle DB를 로컬 개발환경에서 사용할 때는 일반적으로 다음 순서로 환경을 구성합니다.

1. Oracle DB 컨테이너 실행 확인
2. 관리자 계정으로 DB 접속
3. PDB 이름 확인
4. PDB로 세션 전환
5. 테이블스페이스 생성
6. 개발용 사용자 생성
7. 사용자 권한 부여
8. 생성한 사용자로 접속 확인
9. 테스트 테이블 생성 및 정상 동작 확인

---

## 2. 전제 조건

본 가이드는 아래 환경을 기준으로 작성되었습니다.

| 구분 | 내용 |
|---|---|
| OS | Windows PC |
| 실행 환경 | Docker Desktop |
| DB | Oracle AI Database 26ai Free |
| 컨테이너 방식 | Docker 컨테이너 기반 Oracle DB |
| 접속 방식 | SQL Developer, DBeaver, SQLcl, docker exec 등 |

> 참고: Oracle AI Database 26ai Free는 기존 Oracle XE 계열의 무료 개발용 DB 포지션을 이어가는 Oracle 무료 버전입니다.

---

## 3. 주요 개념 정리

### 3.1 CDB와 PDB

Oracle 12c 이후부터는 멀티테넌트 구조를 사용합니다.

| 구분 | 설명 |
|---|---|
| CDB | Container Database. Oracle DB 전체 컨테이너 역할을 하는 최상위 DB |
| PDB | Pluggable Database. 실제 애플리케이션 사용자가 접속해서 사용하는 DB 영역 |

일반적인 개발용 테이블, 사용자, 테이블스페이스는 **CDB가 아니라 PDB에 생성**하는 것이 좋습니다.

예를 들어 Docker Oracle Free 환경에서는 보통 다음과 같은 PDB 이름을 사용합니다.

```sql
FREEPDB1
```

다만 이미지나 설정에 따라 PDB 이름이 다를 수 있으므로 반드시 먼저 확인합니다.

---

### 3.2 테이블스페이스란?

테이블스페이스는 Oracle에서 테이블, 인덱스 등의 데이터 객체가 저장되는 논리적 저장 공간입니다.

쉽게 말하면 다음과 같습니다.

```text
사용자 계정 → 테이블 생성 → 테이블 데이터는 테이블스페이스에 저장
```

예를 들어 `QRY_DEV`라는 개발용 테이블스페이스를 만들고, `QRY_DEV_USER`라는 사용자의 기본 테이블스페이스로 지정하면 해당 사용자가 생성하는 테이블은 기본적으로 `QRY_DEV`에 저장됩니다.

---

### 3.3 사용자와 스키마

Oracle에서는 사용자를 생성하면 동일한 이름의 스키마가 함께 생성됩니다.

예를 들어 아래와 같이 사용자를 만들면,

```sql
CREATE USER QRY_DEV_USER IDENTIFIED BY password;
```

`QRY_DEV_USER`이라는 사용자와 `QRY_DEV_USER` 스키마가 만들어집니다.

즉, Oracle에서는 보통 다음을 거의 같은 의미로 사용합니다.

```text
사용자 = 스키마
```

---

## 4. Oracle 컨테이너 실행 확인

먼저 Oracle DB 컨테이너가 정상 실행 중인지 확인합니다.

```bash
docker ps
```

실행 중인 컨테이너 목록에서 Oracle DB 컨테이너를 확인합니다.

예시:

```text
CONTAINER ID   IMAGE                          PORTS                    NAMES
xxxxxxxxxxxx   gvenzl/oracle-free:latest       0.0.0.0:1521->1521/tcp   oracle-free
```

컨테이너 이름이 `oracle-free`가 아니라면 이후 명령어에서 본인의 컨테이너 이름으로 변경해야 합니다.

---

## 5. Oracle 관리자 계정 접속

### 5.1 컨테이너 내부에서 SQL 접속

Docker 컨테이너 내부로 접속합니다.

```bash
docker exec -it oracle-free bash
```

이후 SQLPlus 또는 SQLcl을 사용하여 관리자 계정으로 접속합니다.

```bash
sqlplus sys/비밀번호@localhost:1521/FREE as sysdba
```

또는 컨테이너 내부에서 OS 인증이 가능한 경우 다음과 같이 접속할 수도 있습니다.

```bash
sqlplus / as sysdba
```

---

### 5.2 SQL Developer 또는 DBeaver에서 접속

GUI 툴에서 접속할 경우 일반적으로 아래 정보를 사용합니다.

| 항목 | 값 예시 |
|---|---|
| Host | localhost |
| Port | 1521 |
| Service Name | FREE 또는 FREEPDB1 |
| Username | sys |
| Password | 설치 시 지정한 비밀번호 |
| Role | SYSDBA |

> 사용자 생성 및 테이블스페이스 생성 작업은 관리자 권한이 필요하므로 `SYSDBA` 권한으로 접속합니다.

---

## 6. PDB 이름 확인

현재 Oracle DB에 생성된 PDB 목록을 확인합니다.

```sql
SHOW PDBS;
```   
<kbd><img width="300" src="https://github.com/user-attachments/assets/45473c2f-165a-4fd6-9179-1b58c537b80c" /></kbd>   

또는 아래 SQL을 실행합니다.

```sql
SELECT name, open_mode
FROM v$pdbs;
```   
<kbd><img width="300" src="https://github.com/user-attachments/assets/baade977-302b-40d3-83b5-5b69f09b56dc" /></kbd>  



실행 결과 예시:

```text
NAME       OPEN_MODE
---------- ----------
PDB$SEED   READ ONLY
FREEPDB1   READ WRITE
```

여기서 실제 개발에 사용할 PDB는 보통 `FREEPDB1`입니다.

---

## 7. PDB로 세션 전환

테이블스페이스와 사용자는 CDB가 아니라 PDB에 생성하는 것이 일반적입니다.

따라서 다음 명령어로 세션을 PDB로 변경합니다.

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
```

현재 접속한 컨테이너가 변경되었는지 확인합니다.   


```sql
SHOW CON_NAME;
```   
<kbd><img width="300" src="https://github.com/user-attachments/assets/064980ed-bcb3-479c-b991-617d28cad983" /></kbd>   
<kbd><img width="300" src="https://github.com/user-attachments/assets/a15754d2-5247-4c8b-8adf-b35f4481bee9" /></kbd>   


결과 예시:

```text
CON_NAME
------------------------------
FREEPDB1
```

---

## 8. 데이터파일 경로 확인

테이블스페이스를 생성하려면 데이터파일이 저장될 경로를 지정해야 합니다.

Docker Oracle 환경에서는 보통 아래와 같은 경로를 사용합니다.

```text
/opt/oracle/oradata/FREE/FREEPDB1/
```

정확한 경로는 기존 데이터파일 조회를 통해 확인할 수 있습니다.

```sql
SELECT file_name
FROM dba_data_files;
```

결과 예시:

```text
/opt/oracle/oradata/FREE/FREEPDB1/system01.dbf
/opt/oracle/oradata/FREE/FREEPDB1/sysaux01.dbf
/opt/oracle/oradata/FREE/FREEPDB1/users01.dbf
/opt/oracle/oradata/FREE/FREEPDB1/undotbs01.dbf
```

위 결과를 보면 PDB의 데이터파일 경로가 다음임을 알 수 있습니다.

```text
/opt/oracle/oradata/FREE/FREEPDB1/
```

> Windows PC에서 Docker를 사용하더라도 Oracle 컨테이너 내부의 파일 경로는 Linux 경로를 사용합니다.  
> 따라서 Windows 경로인 `C:\...`가 아니라 `/opt/oracle/...` 형식의 경로를 사용해야 합니다.

---

## 9. 테이블스페이스 생성

### 9.1 기본 생성 SQL

아래 예시는 `QRY_DEV`라는 테이블스페이스를 생성하는 SQL입니다.

```sql
CREATE TABLESPACE QRY_DEV
DATAFILE '/opt/oracle/oradata/FREE/FREEPDB1/qry_dev01.dbf'
SIZE 1024M
AUTOEXTEND ON
NEXT 1024M
MAXSIZE UNLIMITED
LOGGING
PERMANENT
EXTENT MANAGEMENT LOCAL AUTOALLOCATE
SEGMENT SPACE MANAGEMENT AUTO;
```

---

### 9.2 SQL 항목별 설명

| 항목 | 설명 |
|---|---|
| `CREATE TABLESPACE QRY_DEV` | `QRY_DEV`라는 이름의 테이블스페이스 생성 |
| `DATAFILE` | 실제 데이터가 저장될 DBF 파일 경로 지정 |
| `SIZE 1024M` | 최초 데이터파일 크기를 1GB로 설정 |
| `AUTOEXTEND ON` | 공간이 부족할 경우 자동 확장 허용 |
| `NEXT 1024M` | 자동 확장 시 1GB 단위로 증가 |
| `MAXSIZE UNLIMITED` | 최대 크기 제한 없음 |
| `LOGGING` | Redo Log 기록 사용 |
| `PERMANENT` | 일반 테이블, 인덱스 등을 저장하는 영구 테이블스페이스 |
| `EXTENT MANAGEMENT LOCAL AUTOALLOCATE` | Extent 관리를 Oracle이 자동 수행 |
| `SEGMENT SPACE MANAGEMENT AUTO` | Segment 내부 공간 관리를 Oracle이 자동 수행 |

---

### 9.3 기존 Mac 환경 SQL과의 차이

기존에 Mac에서 사용했던 SQL 예시는 다음과 같았습니다.

```sql
CREATE TABLESPACE QRY_DEV
DATAFILE '/opt/oracle/oradata/XE/qry_dev.DBF'
SIZE 1024M AUTOEXTEND ON NEXT 1024M MAXSIZE UNLIMITED
LOGGING
PERMANENT
EXTENT MANAGEMENT LOCAL AUTOALLOCATE
BLOCKSIZE 8K
SEGMENT SPACE MANAGEMENT AUTO
FLASHBACK ON;
```

Windows Docker 환경에서 Oracle Free를 사용하는 경우에는 아래 부분을 수정하는 것이 좋습니다.

| 기존 | 변경 권장 |
|---|---|
| `/opt/oracle/oradata/XE/` | `/opt/oracle/oradata/FREE/FREEPDB1/` |
| `qry_dev.DBF` | `qry_dev01.dbf` |
| `BLOCKSIZE 8K` | 생략 가능 |
| `FLASHBACK ON` | 생략 가능 |

특히 Oracle Free 환경에서는 PDB 기준으로 데이터파일이 생성되므로, `XE` 경로를 그대로 사용하면 경로 오류가 발생할 수 있습니다.

---

## 10. 테이블스페이스 생성 확인

테이블스페이스가 정상 생성되었는지 확인합니다.

```sql
SELECT tablespace_name, status, contents
FROM dba_tablespaces
WHERE tablespace_name = 'QRY_DEV';
```

결과 예시:

```text
TABLESPACE_NAME   STATUS   CONTENTS
----------------  -------  ---------
QRY_DEV        ONLINE   PERMANENT
```

데이터파일도 함께 확인합니다.

```sql
SELECT tablespace_name, file_name, bytes / 1024 / 1024 AS size_mb, autoextensible
FROM dba_data_files
WHERE tablespace_name = 'QRY_DEV';
```

결과 예시:

```text
TABLESPACE_NAME   FILE_NAME                                                SIZE_MB   AUTOEXTENSIBLE
----------------  --------------------------------------------------------  -------   --------------
DFPCEN_DEV        /opt/oracle/oradata/FREE/FREEPDB1/dfpcen_dev01.dbf        1024      YES
```

---

## 11. 사용자 생성

### 11.1 개발용 사용자 생성 SQL

아래 예시는 `DFPCEN`이라는 개발용 사용자를 생성하는 SQL입니다.

```sql
CREATE USER QRY_DEV_01
IDENTIFIED BY "비밀번호"
DEFAULT TABLESPACE QRY_DEV
TEMPORARY TABLESPACE TEMP
QUOTA UNLIMITED ON QRY_DEV;
```

실제 사용 예시는 다음과 같습니다.

```sql
CREATE USER QRY_DEV_01
IDENTIFIED BY "qwer1234"
DEFAULT TABLESPACE QRY_DEV
TEMPORARY TABLESPACE TEMP
QUOTA UNLIMITED ON QRY_DEV;
```

> 비밀번호는 개발환경 기준 예시입니다. 실제 프로젝트에서는 보안 기준에 맞게 별도 관리해야 합니다.

<kbd><img width="300" src="https://github.com/user-attachments/assets/dd62b01c-293d-4efe-95e0-092650760b36" /></kbd> 


---

### 11.2 SQL 항목별 설명

| 항목 | 설명 |
|---|---|
| `CREATE USER DFPCEN` | `DFPCEN` 사용자 생성 |
| `IDENTIFIED BY` | 사용자 비밀번호 지정 |
| `DEFAULT TABLESPACE DFPCEN_DEV` | 사용자의 기본 테이블스페이스 지정 |
| `TEMPORARY TABLESPACE TEMP` | 정렬, 임시 작업 등에 사용할 임시 테이블스페이스 지정 |
| `QUOTA UNLIMITED ON DFPCEN_DEV` | 해당 테이블스페이스를 제한 없이 사용 가능하도록 설정 |

---

## 12. 사용자 권한 부여

사용자 생성만으로는 DB 접속 및 객체 생성이 불가능합니다. 필요한 권한을 부여해야 합니다.

### 12.1 기본 개발 권한 부여

개발용 로컬 환경에서는 아래 권한을 부여하면 일반적인 테이블, 뷰, 시퀀스, 프로시저 생성이 가능합니다.

```sql
GRANT CREATE SESSION TO QRY_DEV_01;
GRANT CREATE TABLE TO QRY_DEV_01;
GRANT CREATE VIEW TO QRY_DEV_01;
GRANT CREATE SEQUENCE TO QRY_DEV_01;
GRANT CREATE PROCEDURE TO QRY_DEV_01;
GRANT CREATE TRIGGER TO QRY_DEV_01;
```

---

### 12.2 개발 편의 권한 부여

로컬 개발환경에서는 아래와 같이 `CONNECT`, `RESOURCE` 롤을 부여하는 경우도 많습니다.

```sql
GRANT CONNECT, RESOURCE TO QRY_DEV_01;
```

다만 운영환경에서는 필요한 최소 권한만 부여하는 것이 원칙입니다.

---

### 12.3 로컬 개발용 전체 권한 예시

로컬 개발 테스트 목적이라면 아래 정도로 구성할 수 있습니다.

```sql
GRANT CREATE SESSION TO QRY_DEV_01;
GRANT CREATE TABLE TO QRY_DEV_01;
GRANT CREATE VIEW TO QRY_DEV_01;
GRANT CREATE SEQUENCE TO QRY_DEV_01;
GRANT CREATE PROCEDURE TO QRY_DEV_01;
GRANT CREATE TRIGGER TO QRY_DEV_01;
GRANT CREATE SYNONYM TO QRY_DEV_01;
GRANT CREATE TYPE TO QRY_DEV_01;
```

필요 시 아래 권한도 추가할 수 있습니다.

```sql
GRANT UNLIMITED TABLESPACE TO QRY_DEV_01;
```

하지만 이미 사용자 생성 시 아래 옵션을 지정했다면,

```sql
QUOTA UNLIMITED ON QRY_DEV_01
```

반드시 `UNLIMITED TABLESPACE` 권한을 추가로 줄 필요는 없습니다.

---

## 13. 사용자 생성 확인

생성된 사용자를 확인합니다.

```sql
SELECT username, account_status, default_tablespace, temporary_tablespace
FROM dba_users
WHERE username = 'QRY_DEV_01';
```

결과 예시:

```text
USERNAME   ACCOUNT_STATUS   DEFAULT_TABLESPACE   TEMPORARY_TABLESPACE
---------  ---------------  ------------------   --------------------
QRY_DEV_01     OPEN             QRY_DEV           TEMP
```

사용자에게 부여된 권한을 확인합니다.

```sql
SELECT *
FROM dba_sys_privs
WHERE grantee = 'QRY_DEV_01';
```

롤 권한을 확인합니다.

```sql
SELECT *
FROM dba_role_privs
WHERE grantee = 'QRY_DEV_01';
```

테이블스페이스 사용 권한을 확인합니다.

```sql
SELECT username, tablespace_name, max_bytes
FROM dba_ts_quotas
WHERE username = 'QRY_DEV_01';
```

---

## 14. 생성한 사용자로 접속

### 14.1 접속 정보

생성한 사용자는 PDB 서비스명으로 접속해야 합니다.

| 항목 | 값 예시 |
|---|---|
| Host | localhost |
| Port | 1521 |
| Service Name | FREEPDB1 |
| Username | QRY_DEV_01|
| Password | qwer1234 |

> 주의: `FREE`가 아니라 `FREEPDB1`로 접속해야 사용자가 생성된 PDB에 정상 접속됩니다.

---

### 14.2 SQLPlus 접속 예시

```bash
sqlplus QRY_DEV_01/qwer1234@localhost:1521/FREEPDB1
```

---

### 14.3 SQL Developer 접속 예시

| 항목 | 값 |
|---|---|
| Connection Name | local-dfpcen |
| Username | QRY_DEV_01|
| Password | qwer1234 |
| Hostname | localhost |
| Port | 1521 |
| Service name | FREEPDB1 |

---

## 15. 테스트 테이블 생성

사용자 접속 후 테스트 테이블을 생성합니다.

```sql
CREATE TABLE TEST_USER_INFO (
    USER_ID      VARCHAR2(20) PRIMARY KEY,
    USER_NAME    VARCHAR2(100) NOT NULL,
    CREATED_AT   DATE DEFAULT SYSDATE
);
```

데이터를 입력합니다.

```sql
INSERT INTO TEST_USER_INFO (USER_ID, USER_NAME)
VALUES ('test01', '테스트사용자');

COMMIT;
```

조회합니다.

```sql
SELECT *
FROM TEST_USER_INFO;
```

결과 예시:

```text
USER_ID   USER_NAME      CREATED_AT
--------  -------------  -------------------
test01    테스트사용자   2026-04-30 10:00:00
```

---

## 16. 전체 실행 SQL 예시

아래 SQL은 테이블스페이스 생성부터 사용자 생성, 권한 부여까지 한 번에 정리한 예시입니다.

```sql
-- 1. PDB로 전환
ALTER SESSION SET CONTAINER = FREEPDB1;

-- 2. 현재 컨테이너 확인
SHOW CON_NAME;

-- 3. 테이블스페이스 생성
CREATE TABLESPACE DFPCEN_DEV
DATAFILE '/opt/oracle/oradata/FREE/FREEPDB1/dfpcen_dev01.dbf'
SIZE 1024M
AUTOEXTEND ON
NEXT 1024M
MAXSIZE UNLIMITED
LOGGING
PERMANENT
EXTENT MANAGEMENT LOCAL AUTOALLOCATE
SEGMENT SPACE MANAGEMENT AUTO;

-- 4. 사용자 생성
CREATE USER DFPCEN
IDENTIFIED BY "Dfpcen1234!"
DEFAULT TABLESPACE DFPCEN_DEV
TEMPORARY TABLESPACE TEMP
QUOTA UNLIMITED ON DFPCEN_DEV;

-- 5. 권한 부여
GRANT CREATE SESSION TO DFPCEN;
GRANT CREATE TABLE TO DFPCEN;
GRANT CREATE VIEW TO DFPCEN;
GRANT CREATE SEQUENCE TO DFPCEN;
GRANT CREATE PROCEDURE TO DFPCEN;
GRANT CREATE TRIGGER TO DFPCEN;
GRANT CREATE SYNONYM TO DFPCEN;
GRANT CREATE TYPE TO DFPCEN;

-- 6. 생성 확인
SELECT username, account_status, default_tablespace, temporary_tablespace
FROM dba_users
WHERE username = 'DFPCEN';

SELECT tablespace_name, status, contents
FROM dba_tablespaces
WHERE tablespace_name = 'DFPCEN_DEV';
```

---

## 17. 삭제 및 재생성 방법

테스트 과정에서 사용자를 다시 만들고 싶다면 먼저 기존 사용자를 삭제합니다.

```sql
DROP USER DFPCEN CASCADE;
```

`CASCADE` 옵션은 해당 사용자가 보유한 테이블, 뷰, 시퀀스 등 객체를 함께 삭제합니다.

테이블스페이스까지 삭제하려면 아래 SQL을 실행합니다.

```sql
DROP TABLESPACE DFPCEN_DEV INCLUDING CONTENTS AND DATAFILES;
```

| 옵션 | 설명 |
|---|---|
| `INCLUDING CONTENTS` | 테이블스페이스 내부 객체까지 삭제 |
| `AND DATAFILES` | 실제 DBF 데이터파일까지 삭제 |

> 주의: 삭제 명령은 복구가 어렵기 때문에 운영환경에서는 신중하게 실행해야 합니다.

---

## 18. 자주 발생하는 오류와 해결 방법

### 18.1 ORA-65096: invalid common user or role name

#### 원인

CDB에 접속한 상태에서 일반 사용자명을 생성하려고 할 때 발생합니다.

```sql
CREATE USER DFPCEN IDENTIFIED BY "Dfpcen1234!";
```

CDB에서는 일반 사용자 생성이 제한되며, 공통 사용자는 `C##` 접두어가 필요합니다.

#### 해결 방법

PDB로 전환 후 사용자를 생성합니다.

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
SHOW CON_NAME;
```

그 다음 사용자 생성 SQL을 다시 실행합니다.

---

### 18.2 ORA-01119 또는 ORA-27040: 데이터파일 생성 오류

#### 원인

`DATAFILE` 경로가 잘못되었거나 Oracle 컨테이너 내부에 해당 디렉터리가 없을 때 발생합니다.

#### 해결 방법

기존 데이터파일 경로를 먼저 확인합니다.

```sql
SELECT file_name
FROM dba_data_files;
```

확인된 경로를 기준으로 테이블스페이스를 생성합니다.

예:

```sql
DATAFILE '/opt/oracle/oradata/FREE/FREEPDB1/dfpcen_dev01.dbf'
```

---

### 18.3 ORA-01045: user lacks CREATE SESSION privilege

#### 원인

사용자는 생성되었지만 DB 접속 권한이 없는 경우입니다.

#### 해결 방법

관리자 계정으로 접속하여 `CREATE SESSION` 권한을 부여합니다.

```sql
GRANT CREATE SESSION TO DFPCEN;
```

---

### 18.4 ORA-01950: no privileges on tablespace

#### 원인

사용자에게 테이블스페이스 사용량 Quota가 부여되지 않은 경우입니다.

#### 해결 방법

해당 테이블스페이스에 대한 Quota를 부여합니다.

```sql
ALTER USER DFPCEN QUOTA UNLIMITED ON DFPCEN_DEV;
```

또는 사용자 생성 시 다음 옵션을 포함합니다.

```sql
QUOTA UNLIMITED ON DFPCEN_DEV
```

---

### 18.5 ORA-01017: invalid username/password; logon denied

#### 원인

사용자명, 비밀번호, 또는 접속 Service Name이 잘못된 경우입니다.

#### 확인 사항

1. 사용자명이 맞는지 확인
2. 비밀번호가 맞는지 확인
3. `FREE`가 아닌 `FREEPDB1`에 접속하고 있는지 확인
4. 사용자가 `FREEPDB1`에 생성되어 있는지 확인

---

## 19. 권장 구성 예시

로컬 개발환경에서는 다음과 같이 구성하는 것을 권장합니다.

| 구분 | 권장값 |
|---|---|
| PDB | FREEPDB1 |
| 테이블스페이스 | QRY_DEV |
| 데이터파일 | `/opt/oracle/oradata/FREE/FREEPDB1/qry_dev01.dbf` |
| 사용자 | QRY_DEV_01 |
| 기본 테이블스페이스 | QRY_DEV |
| 임시 테이블스페이스 | TEMP |
| 접속 서비스명 | FREEPDB1 |

---

## 20. 최종 정리

Oracle 로컬 개발환경에서 테이블스페이스와 사용자를 생성할 때 핵심은 다음과 같습니다.

1. Oracle Free Docker 환경에서는 일반적으로 PDB인 `FREEPDB1`에 작업한다.
2. 테이블스페이스 데이터파일 경로는 Windows 경로가 아니라 컨테이너 내부 Linux 경로를 사용한다.
3. 사용자 생성 시 기본 테이블스페이스와 Quota를 함께 지정한다.
4. 사용자가 접속하려면 `CREATE SESSION` 권한이 필요하다.
5. 개발용 객체 생성을 위해 테이블, 뷰, 시퀀스, 프로시저 생성 권한을 부여한다.
6. SQL Developer나 DBeaver에서는 Service Name을 `FREEPDB1`로 지정한다.

---

## 부록. 빠른 실행용 SQL

아래 SQL만 실행해도 기본 개발용 테이블스페이스와 사용자를 생성할 수 있습니다.

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;

CREATE TABLESPACE QRY_DEV
DATAFILE '/opt/oracle/oradata/FREE/FREEPDB1/qry_dev01.dbf'
SIZE 1024M
AUTOEXTEND ON
NEXT 1024M
MAXSIZE UNLIMITED
LOGGING
PERMANENT
EXTENT MANAGEMENT LOCAL AUTOALLOCATE
SEGMENT SPACE MANAGEMENT AUTO;

CREATE USER QRY_DEV_01
IDENTIFIED BY "qwer1234"
DEFAULT TABLESPACE QRY_DEV
TEMPORARY TABLESPACE TEMP
QUOTA UNLIMITED ON QRY_DEV;

GRANT CREATE SESSION TO QRY_DEV_01;
GRANT CREATE TABLE TO QRY_DEV_01;
GRANT CREATE VIEW TO QRY_DEV_01;
GRANT CREATE SEQUENCE TO QRY_DEV_01;
GRANT CREATE PROCEDURE TO QRY_DEV_01;
GRANT CREATE TRIGGER TO QRY_DEV_01;
GRANT CREATE SYNONYM TO QRY_DEV_01;
GRANT CREATE TYPE TO QRY_DEV_01;
```

