
# ☕ MicroServer 프로젝트 STS 임포트 가이드

이 문서는 GitHub에서 클론한 MicroServer 프로젝트를 **Spring Tool Suite (STS)** 에 임포트하는 방법을 설명합니다.  
STS에서의 메뉴 설명, Maven 관련 개념, 설정 방법과 함께 개발자가 참고하면 좋은 개념들을 포함하였습니다.

---

## 📌 프로젝트 임포트 절차 개요



```mermaid
graph TD
    A[GitHub에서 프로젝트 클론] --> B[STS 실행]
    B --> C[Project Explorer에서 마우스 우클릭]
    C --> D[Import > Projects from Folder or Archive]
    D --> E[Git Clone 경로 선택]
    E --> F[모든 모듈 선택 후 완료]
    F --> G[Project Explorer로 보기 변경]
    G --> H[롬복 설정]
    H --> I[Maven 설정 수행 - settings.xml]
    I --> J[Maven Update Project]
    J --> K[Maven Install 수행]
```




---

## 📁 프로젝트 임포트 상세 절차

### 1. Project Explorer 우클릭하여 임포트 시작

- STS 좌측 Project Explorer에서 마우스 우클릭  
<kbd><img width="150" src="https://github.com/user-attachments/assets/96ade218-3f80-4a1d-b7be-165834759e96" style="border: 1px solid black;" /></kbd>

- `Import > Projects from Folder or Archive` 선택 후 `Next >` 클릭  
<kbd><img width="500" src="https://github.com/user-attachments/assets/7aa9191f-13c2-4eb5-8b15-6a4322e2c443" style="border: 1px solid black;" /></kbd>

### 2. Git Clone 한 폴더 선택

- 디렉토리 경로 선택  
<kbd><img width="500" src="https://github.com/user-attachments/assets/f9cb004c-c7f4-4bca-bab5-febc5e1ea9ea" style="border: 1px solid black;" /></kbd>

- 프로젝트 전체 선택 후 완료  
<kbd><img width="500" src="https://github.com/user-attachments/assets/829edf36-dcfc-404c-813e-490b11791584" style="border: 1px solid black;" /></kbd>

---

### 3. Project Explorer로 변경

- 상단 View 메뉴에서 Project Explorer로 전환  
<kbd><img width="300" src="https://github.com/user-attachments/assets/e6e5b90c-6bc7-4c37-9970-1e3c55e68bb8" style="border: 1px solid black;" /></kbd>  
- 변경된 모습  
<kbd><img width="300" src="https://github.com/user-attachments/assets/10f5efa9-a0a2-4cb8-b2cc-7ff3697e1e6c" style="border: 1px solid black;" /></kbd>

---

### 4. 빨간색 Problem 해결하기

1. **롬복 설정 필수**  
→ [☕ (7) Lombok 설정 가이드](./롬복설정)

2. **Maven 설정 수행**  
→ [☕ (6) Maven 설정 가이드](./maven설정)

3. **Maven > Update Project**  
- Project Explorer에서 마우스 우클릭 > Maven > Update Project  
<kbd><img width="300" src="https://github.com/user-attachments/assets/18a92857-fb19-4890-9594-747878e45d3e" style="border: 1px solid black;" /></kbd>  
- 전체 선택 후 OK 클릭  
<kbd><img width="300" src="https://github.com/user-attachments/assets/2e4f9660-aa51-4971-94ce-b100cdb7b945" style="border: 1px solid black;" /></kbd>

---

## 🚀 Maven Install 수행

### 1. 공통모듈 설치
- `module-common` > 마우스 우클릭 > `Run As > Maven install`  
<kbd><img width="500" src="https://github.com/user-attachments/assets/c802af43-f62a-4c35-8dfc-6da2b6f0fb00" style="border: 1px solid black;" /></kbd>

### 2. 어드민 모듈 설치
- `m-admin` > 마우스 우클릭 > `Run As > Maven install`  
<kbd><img width="500" src="https://github.com/user-attachments/assets/f69ff170-f78a-4235-b3c9-712a19636562" style="border: 1px solid black;" /></kbd>

---

## 📚 STS의 Import 메뉴 항목 설명

| 항목 | 설명 |
|------|------|
| **Existing Maven Projects** | `.project` 파일이 있는 Maven 프로젝트를 임포트할 때 사용 |
| **Projects from Folder or Archive** | 폴더 전체 또는 압축된 소스를 임포트할 때 사용 |
| **Git Projects** | Git으로 관리되는 프로젝트를 임포트할 때 적합 |

---

## ⚙ Maven 용어 정리

| 용어 | 설명 |
|------|------|
| **Maven Goal** | Maven에서 실행 가능한 작업 단위 (ex. `clean`, `install`, `package`) |
| **Install** | 해당 모듈을 로컬 레포지토리에 패키징하여 저장 |
| **Update Project** | 의존성 재설정 및 프로젝트 구조 재동기화 |
| **settings.xml** | Maven의 전역 설정 파일로, 레포지토리 경로 및 사용자 환경 지정 |

---

## 📌 settings.xml 예시 설명

```xml
<settings>
  <localRepository>C:/maven-repo</localRepository>
  <profiles>
    <profile>
      <id>local</id>
      <properties>
        <project.resourcepath>C:/projects/microserver/local-resource</project.resourcepath>
      </properties>
      <repositories>
        <repository>
          <id>local-repository</id>
          <url>file://C:/projects/microserver/local-resource/lib</url>
        </repository>
      </repositories>
    </profile>
  </profiles>
</settings>
```

- `localRepository`: 메이븐 로컬 저장소 경로  
- `profile`: 개발 환경 구성을 위한 설정 블록  
- `repository`: 외부 라이브러리 경로를 지정 (예: 로컬 라이브러리)

---

## 🔎 참고: Spring & Maven 개념

### 🟢 Spring Boot
- Java 기반 웹 애플리케이션 프레임워크
- 의존성 관리, 자동 구성(Auto Configuration) 기능 제공

### 🟣 Maven
- 프로젝트 빌드, 라이브러리 관리 자동화 도구
- `pom.xml` 파일 기반으로 라이프사이클 실행

---

**작성자**: MicroServer 아키텍트  
**버전**: v1.0  
**문서 최종 수정일**: 2025-04-06












  