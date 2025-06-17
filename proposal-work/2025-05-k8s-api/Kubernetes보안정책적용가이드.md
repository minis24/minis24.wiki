# Kubernetes 보안 정책 적용 가이드

이 문서는 Kubernetes 클러스터에서 보안 정책을 적용하기 위한 4가지 주요 접근 방식인 **PSS**, **PSA**, **OPA**, **Kyverno**에 대해 설명하고, 적용 방법과 선택 기준을 제시합니다.

---

## 1. PSS (Pod Security Standards)

Kubernetes의 공식적인 Pod 보안 기준으로, Pod가 클러스터에서 어떤 보안 조건을 만족해야 하는지 정의한 표준입니다. 이 기준은 직접 적용되지 않으며, PSA(Pod Security Admission) 또는 Kyverno, OPA와 같은 정책 엔진을 통해 구현됩니다.

### 적용 대상 및 적용 방식
- **적용 대상**: Kubernetes에서 생성되는 모든 **Pod** 객체
- **적용 방식**: PSA 또는 외부 정책 엔진을 통해 적용되며, Pod의 spec 필드에 설정된 컨테이너, 볼륨, 보안 설정 등을 검사

### 보안 수준 (Profile)

| 레벨       | 설명                                                                                  |
|------------|-----------------------------------------------------------------------------------------|
| privileged | 거의 모든 보안 제한이 해제된 상태 (테스트 환경 권장). 예: hostPath, hostNetwork 사용 허용 등 |
| baseline   | 기본적인 보안 설정이 적용된 상태 (개발 환경 적합). 예: privileged 컨테이너는 금지됨         |
| restricted | 가장 강력한 보안 설정이 적용된 상태 (운영 환경 권장). 예: 모든 컨테이너에 seccomp, runAsNonRoot 요구 |

---

## 2. PSA (Pod Security Admission)

PSS를 네임스페이스 수준에서 적용하는 Kubernetes 내장 기능입니다. Kubernetes v1.25부터 기본 활성화되어 PodSecurityPolicy(PSP)를 대체합니다.

### 적용 대상 및 적용 방식
- **적용 대상**: Pod 및 Pod을 생성하는 모든 리소스 (e.g. Deployment, StatefulSet 등)
- **적용 위치**: Kubernetes API Server의 **Admission Controller** 단계에서 평가됨
- **적용 단위**: 네임스페이스 (Namespace 단위로 보안 수준 라벨 설정)

### PSA 작동 방식
- 사용자가 리소스를 생성하거나 수정할 때, 해당 네임스페이스에 적용된 PSS 정책을 기준으로 Admission Controller가 허용 여부를 판단

### 라벨 기반 정책 적용

```bash
kubectl label namespace <namespace> \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest
```

### 모드 종류

| 모드     | 설명                                         |
|----------|----------------------------------------------|
| enforce  | 정책 위반 리소스를 거부                      |
| audit    | 정책 위반 사항을 감사 로그로 기록           |
| warn     | kubectl 사용자에게 경고 메시지 출력         |

### PSA 적용 프로세스 요약
1. 클러스터가 v1.23 이상인지 확인
2. 적절한 보안 수준(baseline/restricted) 선택
3. 네임스페이스에 정책 라벨 부착
4. 테스트 및 정책 운영

---

## 3. OPA (Open Policy Agent) - Gatekeeper

OPA는 범용 정책 엔진으로, Kubernetes에선 Gatekeeper 프로젝트를 통해 연동됩니다.

### 특징
- 강력한 논리 기반 정책 언어 **Rego** 사용
- 다양한 시스템과 연계 가능 (API Gateway, CI/CD 등)
- 정책 작성 유연하지만 러닝커브가 있음

### 정책 구성 요소
- `ConstraintTemplate`: Rego 기반 정책 템플릿
- `Constraint`: 특정 리소스에 적용할 정책 인스턴스

### 예시: 이미지 레지스트리 제한
```rego
violation[{"msg": msg}] {
  input.review.object.spec.containers[_].image
  not startswith(input.review.object.spec.containers[_].image, "my.registry/")
  msg := sprintf("허용되지 않은 이미지 레지스트리: %v", [input.review.object.spec.containers[_].image])
}
```

```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sAllowedRepos
metadata:
  name: restrict-image-repos
spec:
  match:
    kinds:
    - apiGroups: [""]
      kinds: ["Pod"]
```

---

## 4. Kyverno

Kyverno는 Kubernetes 네이티브 YAML 기반 정책 엔진으로, 사용성과 자동화에 초점이 맞춰져 있습니다.

### 특징
- **YAML** 형식으로 정책 작성 (Rego 불필요)
- `Validation`, `Mutation`, `Generation` 지원
- PSP 마이그레이션 지원

### 정책 예시
**Validation (네임스페이스 제한)**
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: restrict-ns-creation
spec:
  validationFailureAction: enforce
  rules:
  - name: check-namespace
    match:
      resources:
        kinds: ["Pod"]
        namespaces: ["secure-ns"]
    validate:
      message: "이 네임스페이스에는 Pod 생성이 제한됩니다."
      deny: {}
```

**Mutation (라벨 자동 추가)**
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-team-label
spec:
  rules:
  - name: add-label
    match:
      resources:
        kinds: ["Pod"]
    mutate:
      patchStrategicMerge:
        metadata:
          labels:
            team: frontend
```

---

## 5. OPA vs Kyverno 비교

| 항목             | OPA (Gatekeeper)                            | Kyverno                                |
|------------------|---------------------------------------------|----------------------------------------|
| 정책 언어        | Rego                                       | YAML                                   |
| 사용 난이도      | 높음 (Rego 학습 필요)                      | 낮음 (쿠버네티스 경험자에게 익숙함)    |
| Mutation 지원    | 거의 없음                                  | 있음 (라벨 주입, 리소스 생성 등)       |
| 적합 환경        | 복잡한 조건의 세밀한 정책이 필요한 경우    | 운영 자동화, 빠른 적용이 필요한 경우   |
| 쿠버네티스 외 지원 | 가능 (API Gateway 등)                    | 없음 (Kubernetes 전용)                 |

---

## 6. 어떤 정책 도구를 선택할까?

| 사용 시나리오                                  | 추천 도구  |
|------------------------------------------------|------------|
| 운영 환경에 기본적인 Pod 보안 정책만 적용       | PSA + PSS |
| 네임스페이스마다 정책 적용을 자동화하고 싶다면   | PSA       |
| 이미지, 볼륨, 이름 규칙 등 복잡한 조건 제어      | OPA       |
| YAML 기반, 간단한 규칙 및 자동화 적용           | Kyverno   |

---

## 7. 참고 자료
- [Kubernetes PSS 공식 문서](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [OPA Gatekeeper](https://github.com/open-policy-agent/gatekeeper)
- [Kyverno 공식 홈페이지](https://kyverno.io/)
- [PSA 설명 문서](https://kubernetes.io/docs/concepts/security/pod-security-admission/)

---

> 작성자: 장관(Minister)  
> 문서 생성일: 2025-04-18

