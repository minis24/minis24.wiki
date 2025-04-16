
# 🔐 Federation (페더레이션) 가이드

## 📌 개요

Federation(페더레이션)은 서로 독립된 인증 시스템(Identity Provider, IdP) 간에 신뢰 관계를 설정하여, 사용자 인증을 공유하거나 연동하는 방식입니다. 이를 통해 사용자 인증 과정을 단순화하고, 시스템 간 통합 인증 환경을 구축할 수 있습니다.

## 🧠 Federation이란?

페더레이션은 "하나의 사용자 인증으로 여러 시스템이나 도메인에 접근할 수 있게 하는 기술적 방식"입니다. 주로 OIDC(OpenID Connect), SAML(Security Assertion Markup Language) 같은 프로토콜을 기반으로 구성됩니다.

> 예: 회사 A와 회사 B가 각자 인증 시스템을 보유하고 있을 때, 페더레이션을 통해 A의 사용자가 B의 리소스에 접근할 수 있도록 구성

## ✅ Federation의 장점

- **SSO(Single Sign-On) 제공**
- **조직 간 사용자 인증 공유**
- **인증 흐름 단순화 및 보안 강화**
- **중앙 사용자 디렉토리 불필요** (각 시스템이 인증 책임)
- **효율적인 사용자 관리 및 접근 제어**

## 🧩 Federation 구성 요소

| 구성 요소 | 설명 |
|------------|------|
| **Identity Provider (IdP)** | 사용자 인증을 제공하는 주체 (예: Okta, Azure AD, Google, Keycloak 등) |
| **Service Provider (SP)** | 인증을 요구하는 서비스 (예: Grafana, Harbor, Jenkins 등) |
| **Federation Broker** | 여러 IdP와 SP를 중개하는 시스템 (예: Keycloak 자체가 브로커 역할 가능) |

## 🔗 Federation 관련 기술

| 기술/표준 | 설명 |
|-----------|------|
| **OIDC Federation** | 여러 OIDC 기반 인증 서버 간의 신뢰 설정 |
| **SAML Federation** | 엔터프라이즈 환경에서 널리 쓰이는 페더레이션 방식 |
| **OAuth2** | 권한 위임을 위한 표준 프로토콜, Federation에 일부 연동 가능 |

## 💡 실사용 시나리오 예시

### 예: 조직 내 다양한 시스템의 통합 인증
- **목표**: 하나의 계정으로 Grafana, Harbor, Jenkins 등에 접근
- **구성**:
  - Keycloak을 Federation Broker로 설정
  - 회사 내부 IdP 또는 외부 IdP(Google, Azure AD 등)와 연결
  - 개별 서비스(Grafana 등)에서는 Keycloak을 OIDC Provider로 설정

### 예: 파트너사 또는 외부 조직과 인증 연동
- 외부 협력사 계정을 별도로 관리하지 않고, 그들의 IdP를 Federation 방식으로 연결해 인증만 위임

## 🚨 주의사항
- Federation 설정 시 **IdP 간의 신뢰 관계 구성 필수**
- **SSL 인증서 및 메타데이터 정확성** 확보 필요
- 사용자 속성(Attribute) 매핑에 대한 명확한 정의 필요 (이름, 이메일, 역할 등)

## 📚 참고 자료
- [OpenID Connect Federation 공식 문서](https://openid.net/specs/openid-federation-1_0.html)
- [SAML 2.0 Technical Overview](https://docs.oasis-open.org/security/saml/v2.0/saml-tech-overview-2.0-os.pdf)
- [Keycloak Federation 구성 가이드](https://www.keycloak.org/docs/latest/server_admin/#identity-broker)

---

Federation은 복잡한 인증 환경을 단순화하고, 다양한 시스템 간의 사용자 경험을 통합하는 데 매우 유용한 구조입니다. 조직의 인증 아키텍처를 효율화하고자 한다면 꼭 고려해야 할 개념입니다.
