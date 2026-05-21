# 은행 데이터 수집 솔루션 분류 가이드

## 1. 개요

은행의 AIOps(AI Operations) 구축을 위해서는 다양한 업무 시스템 및 운영 시스템으로부터 데이터를 안정적으로 수집하고 통합하는 체계가 필요하다.

특히 은행 환경은 다음과 같은 특성을 가진다.

- 대규모 이기종 시스템 운영
- 실시간 거래 처리
- 전문 기반 인터페이스 구조
- 대량 로그 및 이벤트 발생
- 높은 보안 및 감사 요구사항
- 다양한 데이터 형태(정형/비정형/문서/이벤트)

따라서 AIOps 구축 시에는 업무 시스템, 인터페이스, 로그, DB, 파일, 문서, 인프라 등 다양한 데이터 소스로부터 데이터를 수집할 수 있는 체계적인 데이터 수집 플랫폼 구성이 필요하다.

---

# 2. 은행 데이터 수집 영역 구성

은행 데이터 수집 영역은 일반적으로 다음과 같은 영역으로 구성된다.

| 구분 | 설명 |
|---|---|
| 로그 수집 | WAS/WEB/AP 서버 로그 및 시스템 로그 수집 |
| 실시간 이벤트 수집 | Kafka/MQ/EAI/MCI 기반 실시간 이벤트 수집 |
| ETL/배치 수집 | DW/ODS/DataMart 대상 배치 데이터 수집 |
| CDC 수집 | DB 변경 데이터 실시간 추출 |
| 파일 수집 | 스토리지 및 파일 시스템 데이터 수집 |
| 문서/BPR 수집 | ECM/BPR/OCR 기반 문서 데이터 수집 |
| APM/Metric 수집 | 시스템 성능 및 Trace 데이터 수집 |

---

# 3. 데이터 수집 솔루션 분류

---

# 3.1 로그 수집(Log Collection)

WAS, WEB, Application, OS 등의 로그 데이터를 실시간 또는 배치 방식으로 수집한다.

| 유형 | 대표 솔루션 | 설명 |
|---|---|---|
| 로그 수집 | WiseLog | 금융권 로그 통합 수집 |
| 로그 수집 | Fluentd | 실시간 로그 파이프라인 |
| 로그 수집 | Logstash | ELK 기반 로그 수집 |
| 로그 수집 | Filebeat | 경량 파일 로그 수집 |
| 로그 수집 | Vector | 고성능 로그 처리 |
| 로그 수집 | rsyslog/syslog-ng | OS 시스템 로그 수집 |

### 주요 수집 대상

- WEB Access Log
- WAS Transaction Log
- Application Log
- OS Syslog
- Batch Log
- Security Audit Log

---

# 3.2 실시간 스트림/이벤트 수집(Stream/Event Collection)

업무 시스템 간 인터페이스 전문 및 이벤트 데이터를 실시간으로 수집한다.

| 유형 | 대표 솔루션 | 설명 |
|---|---|---|
| 메시지 브로커 | Kafka | 대규모 이벤트 스트리밍 |
| 메시지 큐 | MQ | 비동기 메시징 |
| 인터페이스 | EAI | 시스템 연계 전문 처리 |
| 인터페이스 | MCI | 대외/채널 인터페이스 |
| Stream Platform | Pulsar | 대용량 스트림 처리 |
| Event Bus | RabbitMQ | 이벤트 기반 메시징 |

### 주요 수집 대상

- 금융 거래 전문
- 대외 연계 전문
- API 호출 이벤트
- 실시간 사용자 이벤트
- 인증/승인 이벤트

---

# 3.3 ETL / 배치 데이터 수집

정형 데이터를 DW, ODS, DataMart 등으로 적재하기 위한 배치 기반 수집 영역이다.

| 유형 | 대표 솔루션 | 설명 |
|---|---|---|
| ETL | Informatica | 금융권 표준 ETL |
| ETL | IBM DataStage | 대용량 ETL |
| ETL | Talend | 오픈소스 ETL |
| Workflow | Airflow | 배치 오케스트레이션 |
| Workflow | Control-M | 금융권 배치 운영 |
| Batch | Spring Batch | Java 배치 처리 |

### 주요 수집 대상

- 계정계 거래 데이터
- DW 적재 데이터
- 일배치/월배치 데이터
- 통계 데이터

---

# 3.4 CDC(Change Data Capture)

Database 변경 데이터를 실시간으로 추출 및 복제한다.

| 유형 | 대표 솔루션 | 설명 |
|---|---|---|
| CDC | Oracle GoldenGate | Oracle CDC |
| CDC | HVR(Fivetran) | 실시간 데이터 복제 |
| CDC | Debezium | Kafka 기반 CDC |
| CDC | IBM InfoSphere CDC | 이기종 DB CDC |
| CDC | Qlik Replicate | 실시간 복제 |

### 주요 수집 대상

- 거래 테이블 변경
- 고객 정보 변경
- 실시간 DW 적재
- 실시간 분석 데이터

---

# 3.5 파일 및 스토리지 데이터 수집

파일 시스템 및 오브젝트 스토리지 데이터를 수집한다.

| 유형 | 대표 솔루션 | 설명 |
|---|---|---|
| 파일 수집 | SFTP/NFS Agent | 파일 기반 수집 |
| Storage | MinIO | S3 호환 오브젝트 스토리지 |
| BigData | Hadoop HDFS | 분산 파일 시스템 |
| Cloud Storage | Amazon S3 | 클라우드 스토리지 |
| Flow 기반 수집 | Apache NiFi | 파일 및 데이터 흐름 제어 |

### 주요 수집 대상

- 배치 파일
- CSV/Excel
- 이미지 파일
- 전문 원문 파일
- 백업 파일

---

# 3.6 문서/BPR/OCR 데이터 수집

문서 기반 비정형 데이터를 수집 및 분석한다.

| 유형 | 대표 솔루션 | 설명 |
|---|---|---|
| 문서 연계 | ECM Connector | 문서관리시스템 연계 |
| OCR | Upstage OCR | AI OCR |
| OCR | ABBYY | 금융권 OCR |
| 검색엔진 | Elasticsearch | 전문 검색 |
| AI 분석 | LangChain/RAG | 문서 AI 분석 |

### 주요 수집 대상

- BPR 문서
- 신청서 이미지
- OCR 데이터
- PDF 문서
- 계약 문서

---

# 3.7 APM / Metric / Trace 수집

시스템 운영 상태 및 성능 데이터를 수집한다.

| 유형 | 대표 솔루션 | 설명 |
|---|---|---|
| APM | Dynatrace | 통합 성능 관리 |
| APM | AppDynamics | 트랜잭션 추적 |
| APM | Pinpoint | 오픈소스 APM |
| Metric | Prometheus | 메트릭 수집 |
| Trace | Jaeger | 분산 Trace |
| Observability | OpenTelemetry | 표준 수집 프레임워크 |

### 주요 수집 대상

- CPU/Memory 사용률
- TPS
- 응답시간
- 장애 이벤트
- Trace 데이터
- Pod/Container 상태

---

# 4. 은행 AIOps 데이터 수집 아키텍처 방향

은행의 AIOps 플랫폼은 단순 로그 수집이 아닌, 다양한 운영 데이터를 통합 분석 가능한 구조로 설계되어야 한다.

## 주요 방향

- 실시간 이벤트 기반 데이터 수집
- 대용량 로그 및 전문 처리
- 정형/비정형 데이터 통합
- 이기종 시스템 연계
- AI/ML 기반 분석 지원
- 통합 데이터 허브 구성
- 운영 데이터 Single View 제공

---

# 5. 기대 효과

| 구분 | 기대 효과 |
|---|---|
| 운영 효율화 | 장애 대응 시간 단축 |
| 실시간 분석 | 이상 징후 조기 탐지 |
| AI 분석 | 장애 예측 및 RCA 분석 |
| 통합 운영 | 운영 데이터 단일화 |
| 확장성 | 신규 시스템 연계 용이 |
| 데이터 활용 | AI 기반 운영 자동화 |

---

# 6. 결론

은행 AIOps 환경에서는 로그, 인터페이스, DB, 파일, 문서, Metric 등 다양한 데이터를 통합 수집할 수 있는 플랫폼 구성이 핵심이다.

특히 실시간 스트림 데이터와 대규모 로그 데이터를 안정적으로 처리할 수 있는 아키텍처와 AI/ML 분석 기반의 데이터 활용 체계를 함께 고려해야 한다.

이를 통해 장애 탐지, 이상 분석, 원인 분석(RCA), 운영 자동화 등 차세대 지능형 운영 체계를 구현할 수 있다.