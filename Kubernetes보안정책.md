
# 🛡️ Kubernetes 보안 정책: PSS & PSA 가이드

Kubernetes 1.25부터 `PodSecurityPolicy(PSP)`가 deprecated 되었고, 이후 버전에서는 완전히 제거되었습니다. 이에 따라 **Pod Security Standards(PSS)** 와 **Pod Security Admission(PSA)** 이 새로운 보안 기준으로 도입되었습니다.

---

## 🔹 PSS: Pod Security Standards

**PSS**는 Kubernetes 클러스터 내에서 사용할 수 있는 **표준화된 보안 수준**을 정의합니다.

### 📊 세 가지 보안 수준

| 수준        | 설명                                                                 |
|-------------|----------------------------------------------------------------------|
| Privileged  | 거의 모든 권한을 허용하며 보안 제약이 없습니다.                         |
| Baseline    | 일반적인 애플리케이션에 필요한 최소한의 보안 조치를 적용합니다.        |
| Restricted  | 보안에 민감한 환경에서 사용하며 엄격한 보안 정책이 적용됩니다.         |

### 🚫 예시 제약 (Baseline 및 Restricted)

- Privileged 컨테이너 금지
- 호스트 네트워크 및 호스트 PID/IPC 금지
- root 사용자 제한
- 특수한 volume 마운트 제한 등

---

## 🔸 PSA: Pod Security Admission

**PSA**는 Pod 생성 시점에 보안 수준을 검사하고 정책을 적용하는 **Admission Controller**입니다.

### 📌 PSA 정책 적용 방법

네임스페이스에 라벨을 설정하여 PSS를 적용합니다.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: secure-ns
  labels:
    pod-security.kubernetes.io/enforce: "restricted"
    pod-security.kubernetes.io/enforce-version: "latest"
    pod-security.kubernetes.io/warn: "baseline"
    pod-security.kubernetes.io/audit: "privileged"
```

| 라벨 키                                | 설명 |
|----------------------------------------|------|
| `enforce`                              | Pod 생성 시 해당 보안 수준을 **강제** |
| `warn`                                 | 위반 시 **경고 로그** 출력 |
| `audit`                                | 위반 시 **감사 로그** 기록 |
| `pod-security.kubernetes.io/*-version` | 정책 기준 버전 (예: `"latest"`, `"v1.26"` 등) |

---

## ⚖️ PSA vs PSP 비교

| 항목           | PSP (Deprecated)                        | PSA (도입됨)                        |
|----------------|------------------------------------------|-------------------------------------|
| 정책 정의 방식 | 세부 제어 가능하지만 복잡함              | 간단한 라벨 설정 기반               |
| 적용 시점      | Admission 시점                           | Admission 시점                      |
| 유연성         | 사용자 정의 정책 가능                    | 제한된 표준 정책만 지원             |
| 상태           | Kubernetes 1.25부터 완전히 제거됨         | Kubernetes 1.25부터 기본 활성화됨   |

---

## ✅ 내부 적용 예시 (Kubernetes 1.26 이상 기준)

- 모든 네임스페이스에 `baseline` 수준을 `enforce`로 적용
- 보안이 중요한 네임스페이스는 `restricted`로 적용
- 개발 및 테스트 네임스페이스는 `warn` 또는 `audit`로 유연성 확보

---

## 📚 참고 링크

- [Kubernetes 공식 문서 - Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kubernetes 공식 문서 - Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
