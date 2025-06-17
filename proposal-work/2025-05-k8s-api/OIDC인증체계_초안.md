# Keycloak 기반 OIDC 연계 및 삼성전자 AD 계정 통합 인증 제안서

## 장표 1: 인증 기준 수립 및 표준 권한

- **목표**: 사내 AD 계정과 외부 서비스의 인증/접근 통합
- **기준 체계 수립**
  - 인증 프로토콜: OIDC (OpenID Connect)
  - 토큰 유형: ID Token, Access Token, Refresh Token
  - 권한 모델: RBAC (Role-Based Access Control)
- **표준 권한 정의**
  - 사용자(Role) 별 기본 권한 매트릭스
  - 최소 권한 원칙 적용 (Least Privilege)
  - 권한 상속 및 사용자 그룹 기준 권한 부여

## 장표 2: 통합 인증 시스템 구성 및 연계

- **통합 인증 구성 요소**
  - Keycloak (OIDC Provider)
  - Active Directory (LDAP/LDAPS 연동)
  - 서비스 시스템 (Grafana, Harbor, Samsung Knox 등)
- **연계 흐름**
  1. 사용자는 웹 서비스 접속 시 Keycloak으로 리다이렉트
  2. Keycloak이 AD 인증 수행 (LDAP)
  3. 인증 성공 시 OIDC 토큰 발급
  4. 발급된 토큰을 통해 서비스에 로그인 및 권한 확인
- **SSO 흐름 예시**
  - 1회 로그인으로 모든 연동 시스템 접근 가능

## 장표 3: 사용자/권한 관리 인터페이스

- **관리자용 인터페이스 구성**
  - Keycloak Admin Console
    - 사용자 계정 정보 확인 및 수정
    - 사용자 그룹/역할 매핑
    - 로그인 기록 및 감사 로그 확인
- **AD 사용자 자동 동기화**
  - 스케줄 기반 사용자/그룹 동기화
  - 필터링을 통한 접근 대상 사용자 제한
- **사용자 속성 매핑**
  - AD의 속성(Attribute)을 OIDC 클레임으로 매핑
  - 예: sAMAccountName → preferred_username

## 장표 4: 사용자/그룹 별 프로젝트 관리

- **프로젝트 기준 관리 모델 적용**
  - 그룹(Group) 단위로 프로젝트 권한 설정
  - 사용자(Project Member)는 그룹을 통해 권한 상속
- **프로젝트 구성 예시**
  - Project A: 개발자 그룹, 운영자 그룹, 관리자 그룹
  - Project B: QA 그룹, 외부 협력사 그룹
- **Keycloak 역할 관리 연계**
  - 각 프로젝트 별 Role 정의
  - 역할 → 서비스 토큰에 Scope로 부여

## 장표 5: RBAC 기반 권한 관리

- **RBAC 모델 정의**
  - 역할(Role) 단위로 권한 부여
  - 역할은 사용자에게 직접 또는 그룹을 통해 할당
- **역할 구성 예시**
  - `viewer`: 읽기 전용 (Grafana Viewer 등)
  - `editor`: 쓰기 권한
  - `admin`: 전체 제어 권한
- **서비스별 RBAC 적용 사례**
  - Grafana: Role → Dashboard 접근 제어
  - Harbor: Role → 이미지 레지스트리 권한 제어
  - Knox: Role → 기기 제어 및 정책 적용
- **정책 기반 접근 제어(PBAC) 확장 고려**

## 장표 6: 기대 효과 및 향후 계획

- **기대 효과**
  - AD 기반 계정으로 모든 시스템 접근 가능 (SSO)
  - 인증 시스템 중앙 집중화로 관리 효율성 향상
  - 보안 정책 강화 및 감사 기능 확보
- **향후 계획**
  - MFA 연동
  - Keycloak 클러스터링
  - 정책기반 접근제어(PBAC)로 고도화
