# VSCode/Cursor AI에서 Java 개발 환경 설정 가이드: Maven과 Lombok 설정

## 1. settings.json 설정 가이드

### 1.1 Java 기본 설정
```json
{
    "java.jdt.ls.java.home": "/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home",
    "java.configuration.updateBuildConfiguration": "automatic",
    "java.server.launchMode": "Standard"
}
```
- **java.jdt.ls.java.home**: Java Language Server가 사용하는 JDK 경로를 지정
- **java.configuration.updateBuildConfiguration**: Maven/Gradle 설정 변경 시 자동 업데이트 여부
- **java.server.launchMode**: Java Language Server 실행 모드 설정

### 1.2 Lombok 설정 (핵심)
```json
{
    "java.jdt.ls.lombokSupport.enabled": true,
    "java.jdt.ls.lombokSupport.agent": true
}
```
- **java.jdt.ls.lombokSupport.enabled**: Lombok 어노테이션 처리 활성화
  - `true`: IDE에서 Lombok 어노테이션 처리 지원
  - `false`: Lombok 지원 비활성화
- **java.jdt.ls.lombokSupport.agent**: Lombok 에이전트 활성화
  - `true`: 컴파일 시 Lombok 어노테이션 처리
  - `false`: 에이전트 비활성화

### 1.3 Maven 설정 (핵심)
```json
{
    "maven.executable.path": "mvn",
    "maven.terminal.customEnv": [
        {
            "environmentVariable": "JAVA_HOME",
            "value": "/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home"
        }
    ],
    "maven.excludedFolders": [
        "**/.*",
        "**/node_modules",
        "**/target",
        "**/bin"
    ]
}
```
- **maven.executable.path**: Maven 실행 파일 경로
- **maven.terminal.customEnv**: Maven 실행 시 사용할 환경 변수 설정
- **maven.excludedFolders**: Maven 프로젝트에서 제외할 폴더 패턴

### 1.4 코드 품질 및 자동화 설정
```json
{
    "java.format.settings.url": ".vscode/java-formatter.xml",
    "java.completion.importOrder": [
        "java",
        "javax",
        "com",
        "org"
    ],
    "java.completion.favoriteStaticMembers": [
        "org.junit.Assert.*",
        "org.junit.Assume.*",
        "org.junit.jupiter.api.Assertions.*"
    ]
}
```
- **java.format.settings.url**: Java 코드 포맷팅 설정 파일 경로
- **java.completion.importOrder**: import 문 정렬 순서
- **java.completion.favoriteStaticMembers**: 자주 사용하는 정적 멤버 자동 완성 목록

---