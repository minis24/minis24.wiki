# 🔐 OIDC 도입 가이드

---

## ✅ OIDC란?

**OIDC(OpenID Connect)** 는 OAuth 2.0을 기반으로 사용자 인증을 처리하는 표준 프로토콜입니다.  
하나의 인증 시스템(Identity Provider, IdP)을 통해 여러 애플리케이션에서 인증을 받을 수 있으며,  
JWT 기반 토큰을 통해 **사용자 정보(ID 토큰)**를 안전하게 전달합니다.

---

## 🎯 도입 목적

### 1. 콘솔 인증 강화
- 관리 콘솔(Grafana, Harbor 등)에 대한 사용자 인증을 통합 관리
- 기존 로컬 계정 기반 인증에서 벗어나 **SSO(Single Sign-On)** 환경 구축
- MFA(다중 인증), 계정 잠금 등의 보안 기능을 IdP에서 활용 가능

### 2. 백엔드 컴포넌트 간 신뢰 기반 연결 확보
- 백엔드 서비스 간 통신에서 인증 정보를 OIDC 토큰으로 전달하여 **신뢰 확보**
- 예: Grafana가 Prometheus API 호출 시 인증된 사용자로서의 토큰 전달

### 3. 통합 인증 및 권한 세분화
- 모든 컴포넌트(Grafana, Harbor, ArgoCD 등)가 동일한 IdP를 통해 인증
- 사용자 역할(Role)과 권한을 매핑하여 리소스 접근 권한을 세분화 관리

---

## 🧩 적용 대상 예시

| 컴포넌트 | OIDC 연동 목적 |
|----------|----------------|
| **Grafana** | SSO + Role Mapping으로 팀별 대시보드 접근 제어 |
| **Harbor** | 사용자 인증을 외부 IdP로 위임하여 계정 관리 통합 |
| **ArgoCD** | SSO 기반 인증과 RBAC을 통해 배포 권한 통제 |
| **Kubernetes Dashboard** | 클러스터 관리 UI 접근을 OIDC로 제한 |
| **Prometheus/Alertmanager** | Web UI 접근 시 인증 적용 가능 |

---

## 🏗️ 전제 조건

- OIDC 지원 Identity Provider 필요  
  예: **Keycloak**, **Dex**, **Auth0**, **Azure AD**, **Google Workspace** 등

- 컴포넌트는 OIDC 연동 설정을 지원해야 함

- 경우에 따라 클러스터 내부에 OIDC Proxy 구성 가능 (`oauth2-proxy`, `keycloak-gatekeeper` 등)

---

## 📌 요약

| 항목 | 설명 |
|------|------|
| 도입 목적 | 인증 통합, 보안 강화, 권한 세분화 |
| 적용 대상 | Grafana, Harbor, ArgoCD, K8s Dashboard 등 |
| 기술 방식 | OAuth2 + OIDC (IdP 기반 인증) |
| 효과 | 관리 효율 향상 + 사용자 경험 개선 + 보안 강화 |

---

## 📚 참고 링크

- [OpenID Connect 공식 문서](https://openid.net/connect/)
- [OAuth2 vs OIDC](https://auth0.com/docs/protocols/protocol-oauth2-vs-openid-connect)
- [Keycloak OIDC 설정 가이드](https://www.keycloak.org/docs/latest/server_admin/#oidc)