# Kubernetes 비대면 채널 아키텍처 (Ingress & Gateway 내부 배치)

## 1. 개요
본 문서는 NGINX Ingress Controller와 Spring Cloud Gateway를 **클러스터 내부 Pod로 배치**한 구조를 설명한다.
   
Ingress Controller와 API Gateway는 모두 Kubernetes 내부 Pod로 배치되며,  

외부 LB를 통해 유입된 트래픽을 클러스터 내부에서 계층적으로 라우팅한다.  
 
---

## 2. 아키텍처 구조

```
[ 사용자 ]
   |
[ External LB ]
   |
   v
┌──────────────────────────────────────────────┐
│        비대면 채널 통합 클러스터            │
│                                              │
│  Node 1                                      │
│   ├─ Pod : NGINX Ingress Controller          │
│   └─ Pod : Spring Cloud Gateway              │
│                                              │
│  Node 2                                      │
│   ├─ Pod : 개인채널 UI / BFF                 │
│   └─ Pod : 기업채널 UI / BFF                 │
│                                              │
│  Node 3                                      │
│   ├─ Pod : 업무 서비스                        │
│   ├─ Pod : 업무 공통 서비스                   │
│   └─ Pod : 시스템 공통 서비스                 │
│                                              │
│  Node 4                                      │
│   ├─ Pod : 내부 연계 API                      │
│   └─ Pod : 연계 Adapter                      │
└──────────────────────────────────────────────┘
   |
   | 인증 / 거래인증 호출
   v
┌──────────────────────────────────────────────┐
│            통합인증 클러스터                │
│                                              │
│  Node A                                      │
│   ├─ Pod : 인증 Gateway / API                │
│   └─ Pod : 본인확인                          │
│                                              │
│  Node B                                      │
│   ├─ Pod : 간편인증 / 공동인증서              │
│   ├─ Pod : OTP / 전자서명 / 거래인증          │
│   └─ Pod : 인증 이력 / 정책 관리              │
└──────────────────────────────────────────────┘
```

---

## 3. 트래픽 흐름

```
사용자
 → External LB
 → NGINX Ingress Controller (Pod)
 → Spring Cloud Gateway (Pod)
 → BFF
 → 업무 서비스
 → (필요 시) 내부 연계 API
 → 통합인증 클러스터
```

---

## 4. 핵심 설계 포인트

- Ingress Controller는 클러스터 내부 Pod로 동작
- Spring Cloud Gateway 또한 내부 Pod로 배치
- External LB는 외부 트래픽만 전달
- Gateway 이후 서비스는 내부 네트워크 통신
- 인증 시스템은 별도 클러스터로 분리


2️⃣ Spring Cloud Gateway 위치

❌ 기존: 클러스터 외부처럼 보임

✅ 수정: 클러스터 내부 Pod

👉 역할

인증 헤더 처리

라우팅

필터   

---

## 5. 요약

- Ingress = 클러스터 진입점 (Pod)
- Gateway = API 제어/라우팅 (Pod)
- Node = 실행 서버
- Pod = 실제 애플리케이션 단위
