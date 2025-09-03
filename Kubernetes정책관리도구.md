
# Kyverno vs OPA(Open Policy Agent)

Kubernetes 보안 및 정책 관리에서 Kyverno와 OPA는 대표적인 오픈소스 정책 엔진입니다. 각각의 특징과 사용 목적에 따라 선택이 달라질 수 있습니다.

---

## ✅ 개요

| 항목 | Kyverno | OPA (Open Policy Agent) |
|------|---------|--------------------------|
| 목적 | Kubernetes 정책 관리 전용 | 범용 정책 엔진 (Kubernetes 포함) |
| 언어 | YAML 기반 정책 정의 | Rego라는 자체 DSL 사용 |
| 진입장벽 | 낮음 (쿠버네티스 친화적) | 높음 (Rego 학습 필요) |
| 통합 | Kubernetes 리소스와 자연스럽게 통합 | 별도의 Admission Controller 필요 |
| 학습 곡선 | 완만함 | 상대적으로 가파름 |

---

## 🔍 상세 비교

### 1. 정책 정의 방식

- **Kyverno**
  - Kubernetes 리소스처럼 YAML로 작성
  - 정책을 마치 `Deployment`, `ConfigMap`처럼 다룰 수 있음

- **OPA (Rego)**
  - `Rego` 라는 도메인 특화 언어 사용
  - 유연성은 높지만 학습 필요

### 2. 통합 및 확장성

- **Kyverno**
  - Kubernetes 전용이기 때문에 CRD, Webhook 등 기본 통합 제공
  - Helm, Kustomize 등과 잘 작동

- **OPA**
  - 다양한 플랫폼과 통합 가능 (API Gateway, Envoy, Terraform 등)
  - Kubernetes 외 환경에서도 사용 가능

### 3. 주요 사용 사례

| 사용 시나리오 | 추천 도구 |
|---------------|-----------|
| 쿠버네티스에 국한된 정책 관리 | ✅ Kyverno |
| 다양한 환경에서 공통된 정책 필요 | ✅ OPA |
| CI/CD 파이프라인에서 보안 정책 검증 | 둘 다 가능 |

---

## 🛠 예시

### Kyverno 정책 예시
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-labels
spec:
  validationFailureAction: enforce
  rules:
    - name: check-team-label
      match:
        resources:
          kinds:
            - Pod
      validate:
        message: "team label is required"
        pattern:
          metadata:
            labels:
              team: "?*"
```

### OPA (Rego) 정책 예시
```rego
package kubernetes.admission

deny[msg] {
  input.request.kind.kind == "Pod"
  not input.request.object.metadata.labels.team
  msg := "team label is required"
}
```

---

## 🧠 결론

- Kyverno는 쿠버네티스를 위한 **간편하고 직관적인 정책 관리 도구**
- OPA는 다양한 플랫폼에서 사용할 수 있는 **범용적이고 강력한 정책 엔진**

✅ 쿠버네티스 전용 환경이라면 **Kyverno**,  
✅ 확장성과 복잡한 정책이 요구된다면 **OPA**를 고려하세요.
