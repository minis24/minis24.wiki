# 🐳 Gitea 설치 가이드 (Amazon Linux + Docker Compose)

Amazon Linux EC2 인스턴스에서 Docker Compose를 이용해 Gitea를 설치하는 방법입니다.

---

## ✅ 1. 설치 디렉토리 생성

```bash
mkdir -p ~/gitea
cd ~/gitea
```

---

## ✅ 2. `docker-compose.yml` 작성

```yaml
version: "3.8"

networks:
  gitea:
    external: false

services:
  gitea:
    image: gitea/gitea:latest
    container_name: gitea
    environment:
      # 👉 DB 연결 정보 (.env에서 불러옵니다)
      - DB_TYPE=postgres
      - DB_HOST=db:5432
      - DB_NAME=gitea
      - DB_USER=gitea
      - DB_PASS=${GITEA_DB_PASS}

      # 👉 UID/GID 설정 (Amazon Linux의 ec2-user: UID 1000, GID 1000)
      - USER_UID=1000
      - USER_GID=1000

      # 👉 Gitea 웹 URL 설정 (EC2 Public IP 또는 도메인으로 교체)
      - GITEA__server__ROOT_URL=http://${GITEA_HOST}

      # 👉 SSH 설정
      - GITEA__ssh__PORT=22                    # Gitea 내부 SSH 서비스 포트
      - GITEA__ssh__LISTEN_PORT=22             # 컨테이너 내부 포트
      - GITEA__ssh__DOMAIN=${GITEA_HOST}       # SSH URL용 도메인/IP
      - GITEA__ssh__START_SSH_SERVER=true

      # 👉 Gitea Actions 활성화
      - GITEA__actions__ENABLED=true
      - GITEA__actions__LOG_STORAGE_TYPE=file
      - GITEA__actions__LOG_FILE_PATH=/data/gitea/log/actions_log

      # 👉 Large File Storage (옵션)
      - GITEA__repository__LFS_START_SERVER=true
      
      # 👇 이 부분을 다음과 같이 변경하세요!
      - GITEA__ui__CUSTOM_STYLESHEETS=css/custom.css # Gitea 내부 public/css 경로를 기준으로 함

    restart: always
    ports:
      - "3000:3000"     # HTTP 접속(http://<호스트IP주소>:3000/)
      - "2222:22"     # SSH 접속 (외부 → 컨테이너)

    volumes:
      - /srv/gitea:/data  # 데이터 저장소 (영속성 유지)

      # 👇 Gitea의 public/css 디렉토리로 custom.css 파일을 바로 마운트
      #    주의: custom.css 파일이 /srv/gitea/public/css/ 에 직접 있어야 합니다.
      #    아니면 Gitea의 data 폴더 아래에 custom 폴더를 만들고 그 안에 public/css/custom.css 로 넣을 수도 있습니다.
      #    가장 일반적인 방법은 아래와 같습니다.
      - /srv/gitea/custom:/data/gitea/custom # custom 디렉토리 전체를 마운트하여 Gitea 설정에 따름
      
    networks:
      - gitea

  db:
    image: postgres:15
    container_name: gitea-db
    environment:
      - POSTGRES_USER=gitea
      - POSTGRES_PASSWORD=${GITEA_DB_PASS}
      - POSTGRES_DB=gitea

    restart: always

    volumes:
      - /srv/gitea-db:/var/lib/postgresql/data

    networks:
      - gitea
```

> 🔁 `<EC2_PUBLIC_IP>` 부분은 실제 퍼블릭 IP로 바꿔주세요.  
> 예: `http://3.39.12.34:3000/`

- `/etc/timezone`와 `/etc/localtime`을 공유하여 컨테이너와 호스트의 시간 동기화 유지
- `./gitea:/data`는 호스트의 `gitea` 디렉토리와 컨테이너의 `/data`를 공유

---

## ✅ 3. 컨테이너 실행

```bash
docker compose up -d
```

---

## ✅ 4. 웹 브라우저 접속

```text
http://<EC2_PUBLIC_IP>:3000
```

설정 마법사 화면이 뜹니다. 아래 항목 설정:

| 항목               | 값 (예시)                    |
|--------------------|------------------------------|
| Site Title         | Gitea                       |
| Repository Root    | `/data/git/repositories`   |
| Database Type      | SQLite (기본값)            |
| Admin Account      | 원하는 ID/PW                |

SQLite는 간단한 테스트용입니다. 운영 시 MySQL/PostgreSQL 권장.

---

## ✅ 5. SSH 포트 클론 주의

SSH 포트는 기본적으로 `2222`입니다.

```bash
git clone ssh://git@<EC2_IP>:2222/<username>/<repo>.git
```

---

## ✅ 6. 시스템 재부팅 시 자동 실행 설정

```bash
sudo crontab -e
```

맨 아래에 다음 추가:

```bash
@reboot cd /home/ec2-user/gitea && docker compose up -d
```

---

## ✅ 구성 요소 요약

| 구성 요소           | 설명                                                                 |
|--------------------|----------------------------------------------------------------------|
| **웹 UI 포트**      | `3000` (호스트 접근 시: 예시 `http://<EC2_IP>:3000`)                  |
| **SSH 포트**        | `22` (컨테이너 내부) / `2222` (호스트 외부에서 접근 시 사용)          |
| **설정/데이터 경로** | `/srv/gitea` (호스트) → `/data` (컨테이너 내부)                      |
| **데이터베이스**     | PostgreSQL (`gitea-db` 컨테이너 사용)                                |
| **DB 데이터 경로**   | `/srv/gitea-db` (호스트) → `/var/lib/postgresql/data` (컨테이너 내부) |
| **기본 접속 URL**    | `http://<EC2_PUBLIC_IP>:3000` (Gitea 웹 UI 주소)                     |
| **초기 관리자 계정** | 웹 UI 초기 설정 화면에서 직접 생성 필요                              |
| **자동 실행 설정**   | `@reboot` 명령어를 `crontab -e`에 등록해 시스템 부팅 시 자동 실행     |
| **시간 동기화**      | `/etc/timezone`, `/etc/localtime` 볼륨 마운트 시 적용 가능 (옵션)     |

---

## ✅ 필요 시 HTTPS 구성

도메인이 있다면 Nginx + Let's Encrypt로 HTTPS 구성 가능. 요청 시 가이드 제공.

---

**문의나 추가 설정 필요 시 언제든 말씀해주세요!**