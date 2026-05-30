# AI Data Platform & Local LLM Study Roadmap

## 목표

본 스터디의 목표는 단순히 AI를 사용하는 수준이 아니라,

- Local LLM 구축
- RAG 구축
- Agent 구축
- AI 데이터 플랫폼 이해
- LLM Serving 구조 이해

를 통해 AI 플랫폼 아키텍트 수준의 역량을 확보하는 것이다.

---

# STEP 1. Local LLM 시작

## 목표

내 PC에서 LLM을 직접 실행한다.

## 실습

### Ollama 설치

```bash
brew install ollama
```

### 모델 실행

```bash
ollama run qwen3:8b
```

```bash
ollama run gemma3:12b
```

---

## 학습 내용

- LLM이란?
- Parameter(7B,14B,32B)
- Quantization(Q4,Q8)
- Context Window
- Prompt Engineering
- GPU / Unified Memory

---

## 결과물

- 로컬 AI 챗봇 실행

---

# STEP 2. RAG 구축

## 목표

문서를 AI가 검색하고 답변하도록 만든다.

---

## 실습

### 데이터

- PDF
- PPT
- Word
- Markdown

### 구성

```text
Document
 ↓
Chunking
 ↓
Embedding
 ↓
Vector DB
 ↓
LLM
```

---

## 학습 내용

### RAG

- Chunking
- Embedding
- Similarity Search

### Vector DB

- ChromaDB
- Qdrant

### Embedding Model

- BGE
- Nomic

---

## 결과물

- 제안서 AI 검색 서비스

---

# STEP 3. AI Agent

## 목표

AI가 스스로 작업을 수행하도록 만든다.

---

## 예시

```text
사용자 질문

↓

문서 검색

↓

RFP 검색

↓

답변 생성

↓

장표 초안 작성
```

---

## 학습 내용

### Agent

- Tool Calling
- Memory
- Planning

### Framework

- LangChain
- LangGraph

### MCP

- Model Context Protocol

---

## 결과물

- 제안서 작성 Agent

---

# STEP 4. AI Data Platform

## 목표

AI가 사용할 데이터를 수집/가공/저장하는 구조를 이해한다.

---

## 구조

```text
DB

File

Log

↓

Object Storage

↓

Iceberg

↓

Spark

↓

AI
```

---

## 학습 내용

### Storage

- MinIO
- S3

### Lakehouse

- Iceberg
- Delta Lake

### Processing

- Spark
- Kafka

### Metadata

- Catalog
- Governance

---

## 결과물

- AI 데이터 플랫폼 아키텍처 설계

---

# STEP 5. LLM Serving Platform

## 목표

LLM을 API 서비스로 제공한다.

---

## 구조

```text
Qwen

↓

Serving Engine

↓

API

↓

Gateway

↓

Agent
```

---

## 학습 내용

### Inference Engine

- Ollama
- MLX
- vLLM

### API

- FastAPI
- Spring Boot

### Platform

- Kubernetes
- Gateway
- Monitoring

---

## 결과물

- 사내 AI 플랫폼 PoC

---

# 최종 목표

## 구축 대상

### AI 비서

- 제안서 검색
- PPT 검색
- RFP 검색

### AI Agent

- 장표 초안 생성
- 문서 요약
- API 문서 생성

### AI Platform

- Object Storage
- Iceberg
- Spark
- LLM
- Agent

---

# 추천 장비

## 현재 장비

M2 Pro Mac Mini
32GB Memory

가능 범위

- Ollama
- MLX
- Qwen 8B
- Qwen 14B
- Gemma
- RAG
- Agent

충분히 가능

---

## 업그레이드 권장

M5 Pro 이상

권장 메모리

48GB 이상

목적

- 32B 이상 모델
- 대규모 Context
- Multi Agent
- Production 수준 실습