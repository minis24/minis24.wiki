# Windows 로컬 Docker 기반 Oracle Database 구성 가이드

> 목적: 기존 클라우드 환경의 Oracle DB에 더 이상 접속하지 않고, 개인 Windows PC에 로컬 Oracle Database 개발환경을 구성한다.  
> 대상: Docker가 아직 설치되지 않은 Windows PC  
> 구성 방식: Windows + WSL 2 + Docker Desktop + Oracle Database Free Docker Container

---

## 1. 구성 개요

### 1.1 최종 구성

```text
Windows PC
 └─ WSL 2
     └─ Docker Desktop
         └─ Oracle Database Free Container
             ├─ Listener Port : 1521
             ├─ Service Name  : FREEPDB1
             ├─ Admin User    : SYSTEM
             └─ Data Volume   : oracle-data
```

### 1.2 이 구성을 사용하는 이유

개발 및 테스트 용도로는 로컬 PC 안에 독립된 Oracle 서버를 구성하는 것이 안전하다.

Docker를 사용하면 Oracle Database를 Windows에 직접 설치하지 않고 컨테이너 형태로 실행할 수 있다.  
따라서 설치, 삭제, 재구성, 백업, 초기화가 비교적 단순하다.

---

## 2. 사전 확인 사항

### 2.1 Windows 버전 확인

PowerShell 또는 명령 프롬프트에서 아래 명령어를 실행한다.

```powershell
winver
```

Windows 10 또는 Windows 11 환경이면 Docker Desktop 사용이 가능하다.  
단, 회사 PC 또는 업무용 PC인 경우 보안 정책상 WSL 2, Docker Desktop 설치가 제한될 수 있다.

### 2.2 Docker Desktop 라이선스 주의

Docker Desktop은 개인 학습, 소규모 사용에는 무료로 사용할 수 있지만, 일정 규모 이상의 기업에서 상업적으로 사용할 경우 유료 구독이 필요할 수 있다.

Docker 공식 문서 기준으로, 대기업 상업적 사용은 조건에 따라 유료 구독이 필요하다.

> 참고: Docker Desktop 공식 설치 문서  
> https://docs.docker.com/desktop/setup/install/windows-install/

개인 로컬 개발환경 용도라도 회사 자산 PC에서 사용하는 경우에는 회사 정책을 확인하는 것이 좋다.

---

## 3. WSL 2 설치

Docker Desktop은 Windows에서 WSL 2 기반 엔진 사용을 권장한다.  
먼저 WSL 2를 설치한다.

### 3.1 PowerShell 관리자 권한 실행

Windows 시작 메뉴에서 `PowerShell` 검색 후, **관리자 권한으로 실행**한다.

### 3.2 WSL 설치

```powershell
wsl --install
```

설치가 완료되면 PC를 재부팅한다.

### 3.3 WSL 설치 확인

재부팅 후 PowerShell에서 아래 명령어를 실행한다.

```powershell
wsl --version
```

설치된 Linux 배포판 목록을 확인한다.

```powershell
wsl -l -v
```

예시:

```text
  NAME      STATE           VERSION
* Ubuntu    Running         2
```

`VERSION`이 `2`로 표시되어야 한다.

### 3.4 WSL 1로 표시되는 경우

만약 Ubuntu가 VERSION 1로 표시되면 아래 명령어로 WSL 2로 변경한다.

```powershell
wsl --set-version Ubuntu 2
```

기본 WSL 버전을 2로 설정한다.

```powershell
wsl --set-default-version 2
```

---

## 4. Docker Desktop 설치

### 4.1 Docker Desktop 다운로드

Docker Desktop for Windows를 다운로드하여 설치한다.

> Docker Desktop 공식 문서  
> https://docs.docker.com/desktop/

### 4.2 설치 옵션

설치 중 아래와 같은 옵션이 나오면 체크한다.

```text
Use WSL 2 instead of Hyper-V
```

Docker Desktop은 Windows에서 WSL 2 기반 엔진을 사용할 수 있으며, Docker 공식 문서에서도 WSL 2 백엔드 사용 절차를 안내하고 있다.

> 참고: Docker Desktop WSL 2 backend 공식 문서  
> https://docs.docker.com/desktop/features/wsl/

### 4.3 Docker Desktop 설정 확인

Docker Desktop 실행 후 아래 설정을 확인한다.

```text
Settings > General
- Use the WSL 2 based engine 체크
```

추가로 WSL 통합 설정을 확인한다.

```text
Settings > Resources > WSL Integration
- Enable integration with my default WSL distro 체크
- Ubuntu 체크
```

### 4.4 Docker 설치 확인

PowerShell에서 아래 명령어를 실행한다.

```powershell
docker --version
```

예시:

```text
Docker version 28.x.x, build xxxxx
```

Docker Compose 버전도 확인한다.

```powershell
docker compose version
```

Docker가 정상 동작하는지 테스트한다.

```powershell
docker run hello-world
```

정상 실행되면 Docker 설치가 완료된 것이다.

---

## 5. Oracle Docker 이미지 선택

### 5.1 추천 이미지

개발용 로컬 Oracle DB 구성에는 아래 이미지를 사용한다.

```text
gvenzl/oracle-free
```

이 이미지는 Oracle Database Free 기반의 Docker 이미지로 많이 사용된다.

> Docker Hub  
> https://hub.docker.com/r/gvenzl/oracle-free

### 5.2 이미지 태그 선택

이 가이드에서는 아래 태그를 기준으로 설명한다.

```text
gvenzl/oracle-free:23-slim
```

태그 의미:

| 태그 | 설명 |
|---|---|
| `23-slim` | 상대적으로 용량이 작은 Oracle Database Free 23 계열 이미지 |
| `23` | 일반 Oracle Database Free 23 계열 이미지 |
| `latest` | 최신 태그이나, 운영/문서화 목적에서는 명시적 태그 사용 권장 |

개발환경 문서에서는 `latest`보다 `23-slim`처럼 명시적인 태그를 사용하는 것이 좋다.  
나중에 이미지 버전이 바뀌어도 동일한 환경을 재현하기 쉽기 때문이다.

---

## 6. Oracle 컨테이너 실행 방식

Oracle 컨테이너를 실행하는 방식은 두 가지가 있다.

| 방식 | 설명 | 추천 |
|---|---|---|
| `docker run` | 명령어 한 줄로 실행 | 최초 테스트용 |
| `docker compose` | 설정 파일로 실행 | 지속 운영용 |

처음에는 `docker run`으로 동작을 확인하고, 이후에는 `docker-compose.yml`로 관리하는 것을 권장한다.

---

## 7. docker run 방식으로 Oracle 실행

### 7.1 데이터 볼륨 생성

Oracle DB 데이터가 컨테이너 삭제 후에도 유지되도록 Docker Volume을 생성한다.

```powershell
docker volume create oracle-data
```

볼륨 확인:

```powershell
docker volume ls
```

예시:

```text
DRIVER    VOLUME NAME
local     oracle-data
```

### 7.2 Oracle 컨테이너 실행

PowerShell에서 아래 명령어를 실행한다.

```powershell
docker run -d `
  --name oracle-free `
  -p 1521:1521 `
  -e ORACLE_PASSWORD=Oracle1234 `
  -e ORACLE_DATABASE=ORACLE_QRY_DB `
  -v oracle-data:/opt/oracle/oradata `
  gvenzl/oracle-free:23-slim
```   


```powershell
docker run -d `
  --name oracle-free `
  -p 1521:1521 `
  -e ORACLE_PASSWORD=Oracle1234 `
  -v oracle-data:/opt/oracle/oradata `
  gvenzl/oracle-free:23-slim
```

### 7.3 명령어 설명

| 옵션 | 설명 |
|---|---|
| `docker run` | 새 컨테이너 실행 |
| `-d` | 백그라운드 실행 |
| `--name oracle-free` | 컨테이너 이름 지정 |
| `-p 1521:1521` | Windows PC의 1521 포트를 컨테이너의 1521 포트와 연결 |
| `-e ORACLE_PASSWORD=Oracle1234` | SYS, SYSTEM 관리자 계정 초기 비밀번호 설정 |
| `-e ORACLE_DATABASE=ORACLE_QRY_DB` | CDB=FREE, PDB=ORACLE_QRY_DB,Service Name =ORACLE_QRY_DB |
| `-v oracle-data:/opt/oracle/oradata` | Oracle 데이터 파일을 Docker Volume에 저장 |
| `gvenzl/oracle-free:23-slim` | 사용할 Oracle 이미지 |

`ORACLE_PASSWORD`는 최초 컨테이너 초기화 시 반드시 필요하다.  
이 값은 Oracle의 `SYS`, `SYSTEM` 계정 비밀번호로 사용된다.   
-e ORACLE_DATABASE를 설정하면 디폴트 FREEPDB1 -> ORACLE_QRY_DB 로 변경된다

> 참고: gvenzl/oracle-free Docker Hub 문서  
> https://hub.docker.com/r/gvenzl/oracle-free

### 7.4 컨테이너 상태 확인

```powershell
docker ps
```

예시:

```text
CONTAINER ID   IMAGE                     PORTS                    NAMES
xxxxxxx        gvenzl/oracle-free:23-slim 0.0.0.0:1521->1521/tcp   oracle-free
```

### 7.5 Oracle 초기화 로그 확인

Oracle DB는 최초 실행 시 내부 데이터베이스 초기화가 필요하므로 시간이 걸린다.

```powershell
docker logs -f oracle-free
```

로그에서 아래와 비슷한 메시지가 나오면 사용할 준비가 된 것이다.

```text
DATABASE IS READY TO USE!
```

```
CONTAINER: starting up...
CONTAINER: first database startup, initializing...
CONTAINER: uncompressing database data files, please wait...
CONTAINER: done uncompressing database data files, duration: 2 seconds.
CONTAINER: starting up Oracle Database...

LSNRCTL for Linux: Version 23.26.1.0.0 - Production on 29-APR-2026 05:09:14

Copyright (c) 1991, 2026, Oracle.  All rights reserved.

Starting /opt/oracle/product/26ai/dbhomeFree/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 23.26.1.0.0 - Production
System parameter file is /opt/oracle/product/26ai/dbhomeFree/network/admin/listener.ora
Log messages written to /opt/oracle/diag/tnslsnr/22c5385c4ca1/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=ipc)(KEY=EXTPROC_FOR_FREE)))
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=22c5385c4ca1)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=IPC)(KEY=EXTPROC_FOR_FREE)))
STATUS of the LISTENER
------------------------
Alias                     LISTENER
Version                   TNSLSNR for Linux: Version 23.26.1.0.0 - Production
Start Date                29-APR-2026 05:09:14
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Default Service           FREE
Listener Parameter File   /opt/oracle/product/26ai/dbhomeFree/network/admin/listener.ora
Listener Log File         /opt/oracle/diag/tnslsnr/22c5385c4ca1/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=ipc)(KEY=EXTPROC_FOR_FREE)))
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=22c5385c4ca1)(PORT=1521)))
The listener supports no services
The command completed successfully
ORACLE instance started.

Total System Global Area 1603375136 bytes
Fixed Size                  5009440 bytes
Variable Size             587202560 bytes
Database Buffers         1006632960 bytes
Redo Buffers                4530176 bytes
Database mounted.
Database opened.

CONTAINER: Resetting SYS and SYSTEM passwords.

User altered.


User altered.


#########################
DATABASE IS READY TO USE!
#########################
```


---

## 8. Oracle 접속 정보

### 8.1 기본 접속 정보

| 항목 | 값 |
|---|---|
| Host | `localhost` |
| Port | `1521` |
| Service Name | `FREEPDB1` |
| 관리자 계정 | `SYSTEM` |
| 비밀번호 | `Oracle1234` |

### 8.2 JDBC URL

Spring Boot 또는 Java 애플리케이션에서 사용하는 JDBC URL은 아래와 같다.

```text
jdbc:oracle:thin:@localhost:1521/FREEPDB1
```

### 8.3 SQL Developer 또는 DBeaver 접속 정보

SQL Developer 또는 DBeaver에서 새 접속을 생성할 때 아래와 같이 입력한다.

```text
Connection Type : Basic
Host            : localhost
Port            : 1521
Service Name    : FREEPDB1
Username        : SYSTEM
Password        : Oracle1234
```

주의할 점은 SID가 아니라 **Service Name** 방식으로 접속하는 것이다.

---

## 9. 컨테이너 내부에서 SQL 접속

SQL Developer나 DBeaver 없이도 컨테이너 내부에서 SQL Plus로 접속할 수 있다.

```powershell
docker exec -it oracle-free sqlplus system/Oracle1234@FREEPDB1
```

접속 후 테스트 SQL을 실행한다.

```sql
SELECT name FROM v$database;

SELECT sysdate FROM dual;
```

SQL Plus 종료:

```sql
EXIT;
```

---

## 10. 개발용 계정 생성

애플리케이션 개발 시에는 `SYSTEM` 계정을 직접 사용하지 않는 것이 좋다.  
별도의 개발용 계정을 생성한다.

### 10.1 SYSTEM 계정으로 접속

```powershell
docker exec -it oracle-free sqlplus system/Oracle1234@FREEPDB1
```

### 10.2 appuser 생성

```sql
CREATE USER appuser IDENTIFIED BY appuser123
DEFAULT TABLESPACE users
TEMPORARY TABLESPACE temp
QUOTA UNLIMITED ON users;
```

### 10.3 권한 부여

개발용 기본 권한을 부여한다.

```sql
GRANT CONNECT, RESOURCE TO appuser;
```

필요 시 테이블, 시퀀스, 뷰 생성 권한을 명시적으로 부여할 수 있다.

```sql
GRANT CREATE SESSION TO appuser;
GRANT CREATE TABLE TO appuser;
GRANT CREATE SEQUENCE TO appuser;
GRANT CREATE VIEW TO appuser;
```

### 10.4 appuser 접속 테스트

```powershell
docker exec -it oracle-free sqlplus appuser/appuser123@FREEPDB1
```

테스트 테이블 생성:

```sql
CREATE TABLE test_user (
    id NUMBER PRIMARY KEY,
    name VARCHAR2(100),
    created_at DATE DEFAULT SYSDATE
);

INSERT INTO test_user (id, name) VALUES (1, 'local oracle test');

COMMIT;

SELECT * FROM test_user;
```

---

## 11. Spring Boot 연동 예시

### 11.1 application.yml

```yaml
spring:
  datasource:
    url: jdbc:oracle:thin:@localhost:1521/FREEPDB1
    username: appuser
    password: appuser123
    driver-class-name: oracle.jdbc.OracleDriver
```

### 11.2 Maven 의존성 예시

Oracle JDBC 드라이버를 Maven에 추가한다.

```xml
<dependency>
    <groupId>com.oracle.database.jdbc</groupId>
    <artifactId>ojdbc11</artifactId>
    <version>23.5.0.24.07</version>
</dependency>
```

Spring Boot 3.x와 Java 17 이상 환경에서는 `ojdbc11` 사용을 권장한다.

### 11.3 접속 확인용 SQL

애플리케이션에서 아래 SQL이 정상 실행되면 연결이 된 것이다.

```sql
SELECT 1 FROM dual;
```

---

## 12. docker compose 방식으로 운영

반복적으로 Oracle 컨테이너를 실행해야 한다면 `docker-compose.yml`을 사용하는 것이 편하다.

### 12.1 작업 폴더 생성

예시 경로:

```text
C:\docker\oracle
```

PowerShell에서 생성:

```powershell
mkdir C:\docker\oracle
cd C:\docker\oracle
```

### 12.2 docker-compose.yml 작성

`C:\docker\oracle\docker-compose.yml` 파일을 생성하고 아래 내용을 작성한다.

```yaml
services:
  oracle:
    image: gvenzl/oracle-free:23-slim
    container_name: oracle-free
    ports:
      - "1521:1521"
    environment:
      ORACLE_PASSWORD: Oracle1234
    volumes:
      - oracle-data:/opt/oracle/oradata
    restart: unless-stopped

volumes:
  oracle-data:
```

### 12.3 실행

```powershell
docker compose up -d
```

### 12.4 로그 확인

```powershell
docker compose logs -f
```

### 12.5 중지

```powershell
docker compose down
```

`docker compose down`은 컨테이너는 삭제하지만, 기본적으로 named volume인 `oracle-data`는 삭제하지 않는다.  
따라서 DB 데이터는 유지된다.

### 12.6 데이터까지 삭제하고 초기화하는 경우

정말로 DB 데이터를 모두 삭제하려면 아래 명령어를 실행한다.

```powershell
docker compose down -v
```

주의: `-v` 옵션은 volume까지 삭제하므로 DB 데이터가 사라진다.

---

## 13. 컨테이너 관리 명령어

### 13.1 실행 중인 컨테이너 확인

```powershell
docker ps
```

### 13.2 전체 컨테이너 확인

```powershell
docker ps -a
```

### 13.3 Oracle 컨테이너 중지

```powershell
docker stop oracle-free
```

### 13.4 Oracle 컨테이너 시작

```powershell
docker start oracle-free
```

### 13.5 Oracle 컨테이너 재시작

```powershell
docker restart oracle-free
```

### 13.6 Oracle 컨테이너 로그 확인

```powershell
docker logs -f oracle-free
```

### 13.7 Oracle 컨테이너 삭제

```powershell
docker rm -f oracle-free
```

주의: 컨테이너를 삭제해도 `oracle-data` 볼륨은 남아 있다.

### 13.8 Oracle 데이터 볼륨 삭제

```powershell
docker volume rm oracle-data
```

주의: 볼륨을 삭제하면 DB 데이터가 삭제된다.

---

## 14. 데이터 백업 및 복구

로컬 개발환경이라도 테이블, 테스트 데이터가 쌓이면 백업이 필요할 수 있다.

### 14.1 expdp를 이용한 백업 개념

Oracle에서는 Data Pump Export인 `expdp`를 사용하여 스키마 단위 백업을 수행할 수 있다.

예시:

```powershell
docker exec -it oracle-free bash
```

컨테이너 내부에서 디렉터리 확인:

```bash
ls /opt/oracle
```

Data Pump는 Oracle Directory Object 설정이 필요할 수 있으므로, 단순 개발환경에서는 SQL 스크립트 기반 백업도 가능하다.

### 14.2 간단한 DDL 백업 방법

개발 중인 테이블 생성 스크립트는 별도 SQL 파일로 관리하는 것을 권장한다.

예시 폴더 구조:

```text
db
 ├─ ddl
 │   ├─ 001_create_tables.sql
 │   └─ 002_create_sequences.sql
 └─ dml
     └─ 001_insert_test_data.sql
```

GitHub에는 DB 데이터 파일 자체를 올리지 말고, DDL/DML 스크립트만 올리는 것이 좋다.

---

## 15. GitHub에 올릴 때 권장 구조

Oracle 실행 가이드를 GitHub에 올릴 경우 아래와 같은 구조를 권장한다.

```text
oracle-local-docker-guide
 ├─ README.md
 ├─ docker-compose.yml
 └─ sql
     ├─ 01_create_user.sql
     ├─ 02_create_tables.sql
     └─ 03_insert_sample_data.sql
```

### 15.1 README.md

현재 문서를 `README.md`로 저장한다.

### 15.2 docker-compose.yml

Oracle 컨테이너 실행 설정을 저장한다.

```yaml
services:
  oracle:
    image: gvenzl/oracle-free:23-slim
    container_name: oracle-free
    ports:
      - "1521:1521"
    environment:
      ORACLE_PASSWORD: Oracle1234
    volumes:
      - oracle-data:/opt/oracle/oradata
    restart: unless-stopped

volumes:
  oracle-data:
```

### 15.3 sql/01_create_user.sql

```sql
CREATE USER appuser IDENTIFIED BY appuser123
DEFAULT TABLESPACE users
TEMPORARY TABLESPACE temp
QUOTA UNLIMITED ON users;

GRANT CONNECT, RESOURCE TO appuser;
GRANT CREATE SESSION TO appuser;
GRANT CREATE TABLE TO appuser;
GRANT CREATE SEQUENCE TO appuser;
GRANT CREATE VIEW TO appuser;
```

---

## 16. GitHub 업로드 절차

### 16.1 로컬 폴더 생성

```powershell
mkdir C:\workspace\oracle-local-docker-guide
cd C:\workspace\oracle-local-docker-guide
```

### 16.2 파일 생성

아래 파일을 생성한다.

```text
README.md
docker-compose.yml
sql/01_create_user.sql
```

### 16.3 Git 초기화

```powershell
git init
```

### 16.4 파일 추가

```powershell
git add .
```

### 16.5 커밋

```powershell
git commit -m "Add Oracle local Docker setup guide"
```

### 16.6 GitHub 원격 저장소 연결

GitHub에서 새 Repository를 생성한 후, 안내되는 원격 저장소 주소를 연결한다.

예시:

```powershell
git remote add origin https://github.com/{GitHub계정}/oracle-local-docker-guide.git
```

### 16.7 main 브랜치 설정

```powershell
git branch -M main
```

### 16.8 GitHub 업로드

```powershell
git push -u origin main
```

---

## 17. 보안 주의사항

### 17.1 실제 비밀번호 노출 주의

가이드에서는 예시로 아래 비밀번호를 사용했다.

```text
Oracle1234
appuser123
```

GitHub에 공개 저장소로 올릴 경우 실제 사용하는 비밀번호를 그대로 올리지 않는 것이 좋다.

### 17.2 .env 파일 사용 권장

비밀번호를 분리하려면 `.env` 파일을 사용할 수 있다.

#### .env

```env
ORACLE_PASSWORD=Oracle1234
APP_USER=appuser
APP_USER_PASSWORD=appuser123
```

#### docker-compose.yml

```yaml
services:
  oracle:
    image: gvenzl/oracle-free:23-slim
    container_name: oracle-free
    ports:
      - "1521:1521"
    environment:
      ORACLE_PASSWORD: ${ORACLE_PASSWORD}
    volumes:
      - oracle-data:/opt/oracle/oradata
    restart: unless-stopped

volumes:
  oracle-data:
```

### 17.3 .gitignore

`.env` 파일은 GitHub에 올리지 않는 것이 좋다.

`.gitignore` 파일에 아래 내용을 추가한다.

```gitignore
.env
```

---

## 18. 자주 발생하는 문제와 해결 방법

### 18.1 docker 명령어가 인식되지 않는 경우

증상:

```text
'docker' is not recognized as an internal or external command
```

확인 사항:

1. Docker Desktop이 설치되었는지 확인
2. Docker Desktop이 실행 중인지 확인
3. PowerShell을 새로 열어서 다시 실행
4. PC 재부팅 후 다시 확인

### 18.2 Docker Desktop이 시작되지 않는 경우

확인 사항:

1. WSL 2 설치 여부 확인
2. 가상화 기능 활성화 여부 확인
3. Windows 기능에서 아래 항목 활성화 여부 확인

```text
- Windows Subsystem for Linux
- Virtual Machine Platform
```

PowerShell 관리자 권한으로 아래 명령어를 실행할 수 있다.

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

실행 후 재부팅한다.

### 18.3 1521 포트 충돌

증상:

```text
Bind for 0.0.0.0:1521 failed: port is already allocated
```

원인:

이미 PC에서 1521 포트를 사용 중이다.

해결 방법:

호스트 포트를 1522로 변경한다.

```yaml
ports:
  - "1522:1521"
```

이 경우 접속 정보도 변경된다.

```text
Host: localhost
Port: 1522
Service Name: FREEPDB1
```

JDBC URL:

```text
jdbc:oracle:thin:@localhost:1522/FREEPDB1
```

### 18.4 컨테이너는 실행 중인데 DB 접속이 안 되는 경우

Oracle 컨테이너는 최초 실행 시 초기화 시간이 필요하다.  
컨테이너가 실행 중이어도 DB가 아직 준비되지 않았을 수 있다.

로그 확인:

```powershell
docker logs -f oracle-free
```

아래 메시지가 나올 때까지 기다린다.

```text
DATABASE IS READY TO USE!
```

### 18.5 비밀번호를 바꿨는데 반영되지 않는 경우

`ORACLE_PASSWORD`는 최초 DB 초기화 시점에 반영된다.  
이미 `oracle-data` 볼륨에 DB가 생성되어 있으면 환경변수를 바꿔도 기존 비밀번호는 변경되지 않는다.

완전히 초기화하려면 컨테이너와 볼륨을 삭제해야 한다.

```powershell
docker rm -f oracle-free
docker volume rm oracle-data
```

이후 다시 실행한다.

주의: 이 작업은 DB 데이터를 모두 삭제한다.

---

## 19. 권장 운영 방식

### 19.1 개인 개발환경 기준 권장

```text
1. Docker Desktop 실행
2. docker compose up -d
3. SQL Developer 또는 DBeaver 접속
4. 개발 및 테스트 수행
5. 사용하지 않을 때는 docker compose down
```

### 19.2 PC 부팅 시 자동 실행

`docker-compose.yml`에 아래 설정이 있으면 Docker Desktop 실행 후 컨테이너가 자동 재시작될 수 있다.

```yaml
restart: unless-stopped
```

단, 항상 자동 실행되는 것이 싫다면 해당 옵션을 제거한다.

---

## 20. 최종 점검 체크리스트

| 점검 항목 | 확인 |
|---|---|
| WSL 2 설치 완료 |  |
| Docker Desktop 설치 완료 |  |
| Docker WSL 2 based engine 활성화 |  |
| `docker run hello-world` 성공 |  |
| Oracle 이미지 다운로드 완료 |  |
| Oracle 컨테이너 실행 완료 |  |
| `DATABASE IS READY TO USE!` 로그 확인 |  |
| SQL Developer 또는 DBeaver 접속 성공 |  |
| `appuser` 개발 계정 생성 |  |
| Spring Boot JDBC 연결 확인 |  |
| GitHub README.md 업로드 |  |

---

## 21. 빠른 실행 요약

이미 Docker Desktop이 설치되어 있다면 아래 순서만 실행하면 된다.

```powershell
mkdir C:\docker\oracle
cd C:\docker\oracle
```

`docker-compose.yml` 작성:

```yaml
services:
  oracle:
    image: gvenzl/oracle-free:23-slim
    container_name: oracle-free
    ports:
      - "1521:1521"
    environment:
      ORACLE_PASSWORD: Oracle1234
    volumes:
      - oracle-data:/opt/oracle/oradata
    restart: unless-stopped

volumes:
  oracle-data:
```

실행:

```powershell
docker compose up -d
```

로그 확인:

```powershell
docker compose logs -f
```

접속 정보:

```text
Host         : localhost
Port         : 1521
Service Name : FREEPDB1
User         : SYSTEM
Password     : Oracle1234
```

JDBC URL:

```text
jdbc:oracle:thin:@localhost:1521/FREEPDB1
```

---

## 22. 참고 자료

- Docker Desktop for Windows 설치 문서  
  https://docs.docker.com/desktop/setup/install/windows-install/

- Docker Desktop WSL 2 backend 문서  
  https://docs.docker.com/desktop/features/wsl/

- Microsoft WSL 2 + Docker Desktop 가이드  
  https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers

- gvenzl/oracle-free Docker Hub  
  https://hub.docker.com/r/gvenzl/oracle-free

- gvenzl/oci-oracle-free GitHub  
  https://github.com/gvenzl/oci-oracle-free

---

## 23. 마무리

이 구성을 사용하면 기존 클라우드 Oracle 서버에 접속하지 않고도 Windows PC 내부에서 독립적인 Oracle Database 개발환경을 운영할 수 있다.

개발자는 로컬 Oracle 컨테이너를 통해 테이블 생성, SQL 테스트, Spring Boot 연동, 데이터 초기화 테스트 등을 수행할 수 있으며, GitHub에 올린 `README.md`와 `docker-compose.yml`을 기준으로 동일한 환경을 반복 구성할 수 있다.
