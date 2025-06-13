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
version: "3"

services:
  server:
    image: gitea/gitea:1.21.11
    container_name: gitea
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - GITEA__server__ROOT_URL=http://<EC2_PUBLIC_IP>:3000/
    restart: always
    ports:
      - "3000:3000"   # Web UI
      - "2222:22"     # SSH access to repositories
    volumes:
      - ./gitea:/data
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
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

## ✅ 구성 요약

| 요소         | 경로                          |
|--------------|-------------------------------|
| 설정/데이터  | `~/gitea/gitea`               |
| Web UI 포트  | `3000`                        |
| SSH 포트     | `2222`                        |
| 시간 동기화  | 호스트의 시간 설정 공유       |

---

## ✅ 필요 시 HTTPS 구성

도메인이 있다면 Nginx + Let's Encrypt로 HTTPS 구성 가능. 요청 시 가이드 제공.

---

**문의나 추가 설정 필요 시 언제든 말씀해주세요!**