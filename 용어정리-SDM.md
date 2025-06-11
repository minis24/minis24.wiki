
<kbd><img width="800" src="https://github.com/user-attachments/assets/dcaa8783-e3e0-4f08-845e-013b2c6332e7" style="border: 1px solid black;" /></kbd>

# SDM(Security Domain Management) 구조와 역할

SE(Secure Element) 내부에는 SD(Security Domain)라는 개념이 있으며, 이는 SE 내에서 특정 애플리케이션을 관리하고 보안 정책을 적용하는 역할을 합니다.  
SD는 세 가지 유형으로 나뉘며, 각 도메인은 고유한 목적과 기능을 수행합니다.

---

## 1. APSD (Application Provider Security Domain) - 애플리케이션 제공자 보안 도메인

### 역할 및 기능
APSD는 애플리케이션 제공자(AP)가 SE 내부에서 애플리케이션을 설치하고 관리할 수 있도록 하는 보안 도메인입니다.  
즉, SE 내에서 특정 애플리케이션을 보호하고 운영하는 역할을 합니다.

### 주요 특징
- APSD는 특정 애플리케이션 제공자(AP)가 소유하며, 해당 AP가 관리하는 애플리케이션을 보호함.
- SE 내부에서 애플리케이션의 설치, 삭제, 업데이트 등의 작업을 수행할 수 있음.
- 다른 SD와 독립적인 보안 환경을 유지하여, 애플리케이션 간 보안 격리를 보장함.
- 금융 서비스, 교통카드, 신원 인증 등의 애플리케이션이 APSD 내에서 실행될 수 있음.

### 예제
- **모바일 결제 서비스**: VISA, MasterCard 등 금융 기관이 SE 내부에 결제 애플리케이션을 설치하고 관리.
- **교통카드 애플리케이션**: T-money, Suica 등 교통카드 앱이 APSD 내에서 실행.

---

## 2. DMSD (Device Manufacturer Security Domain) - 디바이스 제조사 보안 도메인

### 역할 및 기능
DMSD는 디바이스 제조사가 소유하는 보안 도메인으로, SE의 초기 설정 및 보안 정책을 담당합니다.  
기기를 출고 및 배포할 때 제조사가 기본 보안 설정을 수행하는 공간입니다.

### 주요 특징
- 제조사(삼성, 애플 등)가 DMSD를 통해 기본 애플리케이션을 사전 설치하고 보안 정책 설정 가능.
- DMSD는 다른 SD(APSD, AMSD 등)를 생성할 수 있는 권한을 가짐.
- SE의 루트 보안 도메인 역할을 수행하며, 출고 후에는 보통 변경이 제한됨.
- 일부 경우, 제조사는 SE 보안 패치 및 펌웨어 업데이트 수행 가능.

### 예제
- **스마트폰 초기 설정**: 제조사가 SE에 인증 애플리케이션(eSIM 등)을 설치 및 보호.
- **eSIM 활성화**: 제조사가 DMSD를 통해 eSIM 프로파일 관리.
- **IoT 보안 모듈**: 기기 정품 인증용 보안 키 사전 설치.

---

## 3. AMSD (Application Management Security Domain) - 애플리케이션 관리 보안 도메인

### 역할 및 기능
AMSD는 SE 내 애플리케이션을 **원격으로 관리**할 수 있도록 하는 보안 도메인입니다.  
TSM(Trusted Service Manager)이나 다른 관리 주체가 SE의 애플리케이션을 제어하도록 설계됩니다.

### 주요 특징
- 애플리케이션의 원격 배포, 삭제, 업데이트 등을 수행할 수 있음.
- 여러 APSD를 통합적으로 관리 가능.
- SD 간 권한 위임 및 확장 가능.
- 금융, 교통, 신원 인증 등의 서비스가 동적으로 업데이트될 때 사용.

### 예제
- **모바일 결제 업데이트**: Apple Pay, Google Pay 등의 보안 패치를 원격으로 배포.
- **eSIM 관리**: 통신사가 사용자 eSIM 설정을 원격으로 추가/삭제.
- **기업 보안 정책**: 기업이 직원 기기에 원격으로 정책 배포 및 앱 제어.

---


## 🔐 SE 내부 보안 도메인 유형 정리

| SD 유형 | 소유자 | 역할 | 예제 |
|--------|--------|------|------|
| **APSD**<br>(Application Provider Security Domain) | 애플리케이션 제공자<br>(VISA, 교통카드, 인증 서비스 제공업체) | SE 내에서 특정 애플리케이션을 설치, 관리 | 모바일 결제, 교통카드, 전자 신분증 |
| **DMSD**<br>(Device Manufacturer Security Domain) | 디바이스 제조사<br>(삼성, 애플, IoT 제조사) | SE의 초기 설정 및 기본 보안 정책 관리 | 스마트폰 SE 초기 설정, eSIM 사전 설치, IoT 보안 |
| **AMSD**<br>(Application Management Security Domain) | 서비스 관리자<br>(TSM, 이동통신사, 금융 기관) | SE 내 애플리케이션의 원격 배포, 업데이트, 삭제 | 원격 결제 앱 업데이트, eSIM 프로파일 관리 |