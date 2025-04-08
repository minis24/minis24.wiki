# VS Code에서 스프링부트 메이븐 멀티모듈 프로젝트 개발 가이드

## 1. 필수 VS Code 플러그인 목록

### 필수 플러그인
- **Extension Pack for Java** (Microsoft)
  - Java 개발에 필요한 기본 도구들을 포함
  - Java Language Support
  - Debugger for Java
  - Java Test Runner
  - Maven for Java
  - Project Manager for Java
  - Visual Studio IntelliCode

- **Spring Boot Extension Pack** (Pivotal)
  - Spring Boot 개발에 필요한 도구들을 포함
  - Spring Boot Tools
  - Spring Initializr Java Support
  - Spring Boot Dashboard

- **Lombok Annotations Support for VS Code** (GabrielBB)
  - Lombok 어노테이션 지원

### 선택적 플러그인
- **GitLens**
  - Git 통합 및 코드 히스토리 관리
- **Docker**
  - Docker 컨테이너 관리
- **YAML**
  - YAML 파일 지원
- **Properties**
  - properties 파일 지원

## 2. Lombok 설치 및 VS Code 설정

### Lombok 설치
1. Lombok JAR 다운로드
   ```bash
   cd /Volumes/data/projects/001_microserver/local-resource/lib
   curl -O https://projectlombok.org/downloads/lombok.jar
   ```

2. VS Code 설정
   - VS Code 설정 파일 열기 (⌘ + ,)
   - 다음 설정 추가:
   ```json
   {
     "java.jdt.ls.java.home": "/Library/Java/JavaVirtualMachines/jdk-21.jdk/Contents/Home",
     "java.configuration.updateBuildConfiguration": "automatic",
     "java.configuration.maven.userSettings": "/Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml",
     "java.jdt.ls.lombokSupport.enabled": true
   }
   ```

3. VS Code 재시작
   - Command Palette (⌘ + ⇧ + P)에서 "Developer: Reload Window" 실행

## 3. Maven 설정 및 설치

### Maven 설치 (Mac OS)
1. Homebrew로 Maven 설치
   ```bash
   brew install maven
   ```

2. Maven 버전 확인
   ```bash
   mvn -v
   ```

### VS Code Maven 설정
1. VS Code 설정 파일에 다음 설정 추가:
   ```json
   {
     "maven.explorer.projectName": "m-admin",
     "maven.executable.path": "/opt/homebrew/bin/mvn",
     "maven.terminal.customEnv": [
       {
         "environmentVariable": "MAVEN_OPTS",
         "value": "-Xmx1024m"
       }
     ],
     "maven.view": "hierarchical"
   }
   ```

2. Maven 프로젝트 로드
   - Command Palette (⌘ + ⇧ + P)에서 "Maven: Load Project" 실행
   - 프로젝트 루트의 pom.xml 선택

## 4. Maven settings.xml 경로 설정

### VS Code에서 settings.xml 경로 설정
1. VS Code 설정 파일에 다음 설정 추가:
   ```json
   {
     "java.configuration.maven.userSettings": "/Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml"
   }
   ```

2. 프로젝트별 설정 (선택사항)
   - 프로젝트 루트에 `.vscode/settings.json` 파일 생성
   ```json
   {
     "java.configuration.maven.userSettings": "/Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml"
   }
   ```

3. Maven 실행 시 settings.xml 적용 확인
   ```bash
   mvn help:effective-settings
   ```

### Maven 명령어 실행 시 settings.xml 지정
```bash
mvn clean install -s /Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml
```

### launch.json에서 Maven 설정
```json
{
  "configurations": [
    {
      "type": "java",
      "name": "Spring Boot-Local",
      "request": "launch",
      "cwd": "${workspaceFolder}/microserver-admin/m-admin",
      "mainClass": "com.qry.microserver.adm.AdminApplication",
      "projectName": "m-admin",
      "args": "",
      "envFile": "${workspaceFolder}/.env",
      "vmArgs": [
        "-Dmaven.settings=/Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml"
      ]
    }
  ]
}
```

## 5. 프로젝트 구조 설정

### VS Code 프로젝트 설정
1. 프로젝트 루트에 `.vscode` 디렉토리 생성
2. `launch.json` 파일을 `.vscode` 디렉토리에 배치
3. 프로젝트별 설정을 위한 `settings.json` 파일 생성

### 멀티모듈 프로젝트 설정
1. 각 모듈의 `pom.xml` 파일이 올바른 위치에 있는지 확인
2. 부모 `pom.xml`에서 모듈 참조가 올바르게 설정되어 있는지 확인
3. VS Code에서 각 모듈을 개별적으로 로드할 수 있도록 설정

## 6. 디버깅 설정

### Spring Boot 애플리케이션 디버깅
1. `launch.json`에 디버그 설정 추가
2. 원하는 프로필(local, dev, prod)에 따라 VM 인수 설정
3. 환경 변수 및 시스템 속성 설정

### Maven 명령어 디버깅
1. Maven 명령어 실행 시 디버그 모드 활성화
2. 원격 디버깅 설정 (필요한 경우)

## 7. 문제 해결

### 일반적인 문제 및 해결 방법
1. **Lombok 관련 문제**
   - VS Code 재시작
   - Lombok 플러그인 재설치
   - 프로젝트 클린 및 리빌드

2. **Maven 관련 문제**
   - Maven 로컬 저장소 정리
   - 의존성 캐시 삭제
   - Maven 설정 파일 확인

3. **Java 관련 문제**
   - JDK 버전 확인
   - JAVA_HOME 환경 변수 설정
   - VS Code Java 확장 프로그램 업데이트

### 로그 확인
1. VS Code 출력 패널에서 Java 관련 로그 확인
2. Maven 빌드 로그 확인
3. Spring Boot 애플리케이션 로그 확인

## 8. 유용한 단축키

### VS Code 단축키
- Command Palette: ⌘ + ⇧ + P
- 터미널 열기: ⌘ + `
- 파일 검색: ⌘ + P
- 설정 열기: ⌘ + ,

### Java 관련 단축키
- 클래스 검색: ⌘ + P
- 심볼 검색: ⌘ + ⇧ + O
- 문제 패널: ⌘ + ⇧ + M
- 터미널에서 Maven 명령어 실행: ⌘ + ⇧ + `

## 9. 추가 리소스

### 공식 문서
- [VS Code Java 문서](https://code.visualstudio.com/docs/java/java-tutorial)
- [Spring Boot VS Code 확장 프로그램](https://marketplace.visualstudio.com/items?itemName=Pivotal.vscode-boot-dev-pack)
- [Maven 공식 문서](https://maven.apache.org/guides/index.html)

### 유용한 링크
- [VS Code Java 확장 프로그램 GitHub](https://github.com/redhat-developer/vscode-java)
- [Spring Boot VS Code 확장 프로그램 GitHub](https://github.com/spring-projects/sts4)
- [Lombok 공식 문서](https://projectlombok.org/features/all) 