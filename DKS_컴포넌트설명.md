
# OpenStack 컴포넌트 설명

OpenStack은 다양한 컴포넌트로 구성된 오픈소스 클라우드 컴퓨팅 플랫폼입니다. 아래는 각 컴포넌트에 대한 개념과 상세 설명입니다.

---

## 1. Horizon (Dashboard)

클라우드 서비스 사용자가 모든 오픈스택 컴포넌트를 간편하게 사용할 수 있도록 지원해주는 **대시보드 UI 서비스** 입니다.

- 사용자 친화적인 웹 인터페이스 제공
- 관리자와 사용자가 각종 리소스를 쉽게 관리 가능

---

## 2. Nova (Compute)

OpenStack에서 가장 핵심적인 컴포넌트로, **가상머신(VM) 인스턴스를 생성/관리** 하는 기능을 제공합니다.

- 사용자 요청에 따라 컴퓨팅 자원을 제공 및 관리
- AWS EC2, GCP Compute Engine과 유사한 서비스

---

## 3. Glance (Image)

다양한 하이퍼바이저에서 사용할 수 있는 **가상머신 이미지 관리 서비스** 입니다.

- 이미지 등록, 저장, 검색, 삭제 기능 제공
- Nova와 연동하여 VM 배포 시 이미지 제공
- AWS AMI, GCP Boot Disk와 유사한 서비스

---

## 4. Swift (Cloud Storage Service)

**Object 기반의 대용량 클라우드 스토리지 서비스** 로, 높은 확장성을 제공합니다.

- 유니크 ID 기반으로 객체 저장 및 조회
- 버킷과 유사한 컨테이너 구조
- AWS S3, GCP Cloud Storage와 유사한 서비스

---

## 5. Neutron (Networking)

OpenStack의 **네트워킹 서비스 컴포넌트** 로, 가상 네트워크의 생성, 변경, 삭제 등을 API로 제공합니다.

- 가상 네트워크, 서브넷, 라우터 구성 가능
- 플러그인 아키텍처로 다양한 네트워크 기술 연동
- AWS VPC, GCP Virtual Network와 유사한 서비스

---

## 6. Cinder (Block Storage)

Nova 인스턴스에 연결 가능한 **블록 스토리지 서비스** 입니다.

- 영속적인 스토리지 볼륨을 생성/삭제
- 인스턴스에 마운트 가능
- AWS EBS, GCP Persistent Disk와 유사한 서비스

---

## 7. Heat (Orchestration)

**Heat Orchestration Template (HOT)** 을 사용하여 다양한 OpenStack 리소스를 자동으로 생성하고 관리합니다.

- 인프라를 코드로 관리하는 방식 제공 (IaC)
- 복잡한 리소스 생성 순서를 정의 가능
- AWS CloudFormation, GCP Deployment Manager와 유사

---

## 8. Keystone (Identity Service)

OpenStack의 **인증 및 권한 관리 서비스** 입니다.

- 사용자, 프로젝트, 서비스 인증
- 토큰 기반 인증 제공
- AWS IAM, GCP IAM과 유사한 서비스

---

## 9. Ceilometer (Monitoring Service)

OpenStack 리소스의 **모니터링 및 메트릭 수집 서비스** 입니다.

- 리소스 사용량 및 이벤트 정보 수집
- Telemetry 서비스와 연계 가능
- AWS CloudWatch, GCP StackDriver와 유사

---

**📎 참고:** 각 서비스는 독립적으로 동작하지만, 서로 유기적으로 연동되어 OpenStack 클라우드 환경을 구성합니다.
