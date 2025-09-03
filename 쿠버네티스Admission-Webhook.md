# 🛡️ Kubernetes API 서버 보호를 위한 Validation & Mutation Webhook 가이드

---

## 🔐 왜 Webhook이 필요한가?

Kubernetes API 서버는 클러스터의 모든 리소스 요청의 중심 통로입니다.  
만약 사용자가 `kubectl`이나 REST API를 이용하여 **보안상 문제가 있는 요청**을 직접 API 서버에 보내면?

➡️ 클러스터 전체 보안에 위협이 될 수 있습니다.

이를 방지하기 위해 Kubernetes는 **Admission Webhook** 기능을 제공합니다.

---

## ⚙️ Admission Webhook 이란?

Kubernetes에서 리소스가 생성/수정되기 전에, API 서버가 외부 Webhook 서버에 요청을 전달하여  
해당 요청을 **검증(Validation)** 하거나 **수정(Mutation)** 할 수 있도록 한 구조입니다.

### 📂 Webhook 종류

| Webhook 종류        | 설명 |
|---------------------|------|
| **Mutation Webhook**   | 리소스를 수정 가능. 예: Label 자동 추가, default 설정 등 🔧 |
| **Validation Webhook** | 리소스를 검증하고 거부 가능. 예: 보안 정책 위반 차단 등 ❌ |

---

## 🔄 요청 흐름도

```
사용자 → API 서버
        → [MutatingAdmissionWebhook] → [ValidatingAdmissionWebhook]
            → etcd 저장소 (성공 시)
```

1. 사용자가 리소스를 생성/변경 요청
2. API 서버는 Mutation Webhook에 먼저 요청 → 리소스 수정
3. 이후 Validation Webhook에 요청 → 유효성 검사
4. 둘 다 성공 시 etcd에 저장

---

## ✏️ Mutation Webhook 사용 예시

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: add-default-label
webhooks:
  - name: add.label.k8s.io
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["pods"]
    clientConfig:
      service:
        name: webhook-server
        namespace: default
        path: "/mutate"
      caBundle: <base64-ca>
```

---

## ✅ Validation Webhook 사용 예시

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: deny-untrusted-images
webhooks:
  - name: image-policy.example.com
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["pods"]
    clientConfig:
      service:
        name: webhook-server
        namespace: kube-system
        path: "/validate"
      caBundle: <base64-ca>
```

> 위 설정은 승인되지 않은 이미지 레지스트리 사용을 차단하는 Validation Webhook 예시입니다.

---

## ✨ 사용 목적 요약

| 목적 | 설명 |
|------|------|
| 직접 API 호출 시 유효하지 않은 요청 거부 | Validation Webhook |
| 리소스 생성 시 자동 수정 (라벨 추가 등) | Mutation Webhook |
| 보안 정책 기반 제어 구현 | OPA Gatekeeper, Kyverno 등과 연동 |
| 보안 강화 (예: 미승인 이미지, hostPath 사용 금지 등) | Webhook + 정책 |

---

## 🔐 보안 강화 예시

- 모든 Pod에 `securityContext` 자동 삽입
- `hostPath` 마운트 사용 금지
- 특정 Namespace에는 특정 사용자만 접근 허용
- NetworkPolicy 미설정 시 거부

---

## 🚀 Webhook 서버는 어떻게 구성할까?

보통 Webhook 서버는 다음과 같은 환경으로 개발합니다:

- 언어: Go, Spring Boot, Node.js 등
- HTTPS TLS 인증 필수
- Kubernetes 내부 서비스로 등록 필요
- Webhook 호출 경로: `/mutate`, `/validate` 등

---

## 📌 요약 정리

| 구성 요소 | 설명 |
|-----------|------|
| `MutatingAdmissionWebhook` | 요청 수정 Hook |
| `ValidatingAdmissionWebhook` | 요청 유효성 검사 Hook |
| `Webhook Server` | 사용자 정의 검증 로직 처리 서버 |
| 사용 목적 | API 서버 보호, 보안 정책 적용, 자동 설정 삽입 등 |

---

## 📚 참고 자료

- [Kubernetes 공식 문서 - Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [Kyverno](https://kyverno.io/)
- [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/)