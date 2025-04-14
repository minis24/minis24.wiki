# VSCode/Cursor AI에서 settings.json 설정 가이드: Java, Maven, Lombok 환경 구성

## 1. settings.json의 역할

`settings.json` 파일은 VSCode/Cursor AI의 설정을 저장하는 JSON 형식의 파일입니다. 이 파일을 통해 IDE 기능, 확장 프로그램 설정, 언어별 환경 설정 등을 커스터마이징할 수 있습니다. 특히 Java 개발 환경에서는 JDK 경로, Maven 설정, Lombok 지원 등 중요한 설정이 이 파일에 저장됩니다.

### 설정 범위
- **사용자 설정**: 모든 프로젝트에 적용되는 전역 설정
- **작업 공간 설정**: 현재 프로젝트에만 적용되는 설정
- **폴더 설정**: 특정 폴더에만 적용되는 설정

## 2. settings.json 편집 방법

### VS Code에서 settings.json 파일 열기
- Cmd+Shift+P(Mac) 또는 Ctrl+Shift+P(Windows)를 눌러 명령 팔레트 열기
- "Preferences: Open User Settings (JSON)" 입력하고 선택

### 작업 공간 설정 열기
- Cmd+Shift+P(Mac) 또는 Ctrl+Shift+P(Windows)를 눌러 명령 팔레트 열기
- "Preferences: Open Workspace Settings (JSON)" 입력하고 선택

### 파일 위치
- **사용자 설정(Windows)**: `%APPDATA%\Code\User\settings.json`
- **사용자 설정(macOS)**: `~/Library/Application Support/Code/User/settings.json`
- **작업 공간 설정**: `(프로젝트 루트)/.vscode/settings.json`

## 3. 현재 설정된 항목 (전체 코드)

```json
{
    "java.jdt.ls.java.home": "/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home",
    "java.format.settings.url": ".settings/org.eclipse.jdt.core.prefs",
    "java.configuration.updateBuildConfiguration": "automatic",
    "java.server.launchMode": "Standard",
    "java.jdt.ls.lombokSupport.enabled": true,
    "java.jdt.ls.lombokSupport.agent": true,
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
    ],
    "java.completion.favoriteStaticMembers": [
        "org.junit.Assert.*",
        "org.junit.Assume.*",
        "org.junit.jupiter.api.Assertions.*",
        "org.junit.jupiter.api.Assumptions.*",
        "org.mockito.Mockito.*",
        "org.mockito.ArgumentMatchers.*",
        "org.mockito.Answers.*"
    ],
    "java.completion.importOrder": [
        "java",
        "javax",
        "com",
        "org"
    ]
}
```

### 3.1 필수 항목 [롬복 & 메이븐]
```json
{
    "window.zoomLevel": 2,
    "git.openRepositoryInParentFolders": "never",
    "java.jdt.ls.lombokSupport.enabled": true,
    "java.jdt.ls.lombokSupport.agent": true,


    "maven.settingsFile": "/Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml",
    "java.configuration.maven.userSettings": "/Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml"


}
```



## 4. 주요 설정 항목 설명

### 4.1 JDK 관련 설정

```json
"java.jdt.ls.java.home": "/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home"
```

- **설명**: Java Language Server가 사용할 JDK의 경로를 지정합니다.
- **현재 값**: JDK 17이 `/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home` 경로에 설치되어 있음을 나타냅니다.
- **가능한 값**: 
  - 설치된 JDK의 절대 경로 (예: Windows의 경우 `C:\\Program Files\\Java\\jdk-17`)
  - 필요한 Java 버전의 JDK 경로를 지정해야 합니다 (JDK 8, 11, 17 등)

### 4.2 Java 기본 설정

```json
"java.format.settings.url": ".settings/org.eclipse.jdt.core.prefs",
"java.configuration.updateBuildConfiguration": "automatic",
"java.server.launchMode": "Standard"
```

- **java.format.settings.url**: 
  - **설명**: Java 코드 포맷팅 규칙이 정의된 파일 경로
  - **현재 값**: Eclipse 형식의 설정 파일 사용
  - **가능한 값**: 
    - 로컬 파일 경로 (.xml, .prefs)
    - URL (웹에서 호스팅되는 설정 파일)

- **java.configuration.updateBuildConfiguration**: 
  - **설명**: 빌드 설정 파일(pom.xml, build.gradle)이 변경될 때 업데이트 동작 설정
  - **현재 값**: `automatic` (자동 업데이트)
  - **가능한 값**: 
    - `automatic`: 변경 시 자동으로 업데이트
    - `interactive`: 변경 시 사용자에게 확인 후 업데이트
    - `disabled`: 업데이트 하지 않음

- **java.server.launchMode**: 
  - **설명**: Java Language Server 실행 모드
  - **현재 값**: `Standard` (표준 모드)
  - **가능한 값**: 
    - `Standard`: 기본 실행 모드
    - `LightWeight`: 경량 모드 (제한된 기능 제공)
    - `Hybrid`: 하이브리드 모드

### 4.3 Lombok 설정 (핵심)

```json
"java.jdt.ls.lombokSupport.enabled": true,
"java.jdt.ls.lombokSupport.agent": true
```

- **java.jdt.ls.lombokSupport.enabled**: 
  - **설명**: Lombok 어노테이션 처리 지원 여부를 설정
  - **현재 값**: `true` (활성화됨)
  - **가능한 값**: 
    - `true`: Lombok 지원 활성화
    - `false`: Lombok 지원 비활성화
  - **중요성**: @Slf4j, @Data, @Builder 등의 Lombok 어노테이션을 인식하고 코드 완성 기능을 제공

- **java.jdt.ls.lombokSupport.agent**: 
  - **설명**: Lombok 에이전트를 사용한 런타임 어노테이션 처리 설정
  - **현재 값**: `true` (활성화됨)
  - **가능한 값**: 
    - `true`: Lombok 에이전트 활성화
    - `false`: Lombok 에이전트 비활성화
  - **중요성**: 컴파일 시점에 Lombok이 생성하는 코드를 IDE에서 인식하도록 함

> **💡 Lombok 설정의 중요성**: Lombok 설정이 제대로 되어 있지 않으면 @Slf4j, @Data 등의 어노테이션이 작동하지 않아 컴파일 에러가 발생합니다. 특히 log 변수 사용시 "cannot find symbol" 에러의 주요 원인이 됩니다.

### 4.4 Maven 설정 (핵심)

```json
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
```

- **maven.executable.path**: 
  - **설명**: Maven 실행 파일 경로
  - **현재 값**: `mvn` (PATH 환경 변수에 등록된 Maven 사용)
  - **가능한 값**: 
    - Maven 실행 파일의 절대 경로 (예: `/usr/local/bin/mvn` 또는 `C:\\apache-maven\\bin\\mvn.cmd`)
    - `mvn`: PATH에 등록된 Maven 사용

- **maven.terminal.customEnv**: 
  - **설명**: Maven 실행 시 사용할 환경 변수 설정
  - **현재 값**: JAVA_HOME이 JDK 17로 설정됨
  - **가능한 값**: 
    - 환경 변수 이름과 값을 포함하는 객체 배열
    - Maven 실행에 필요한 다른 환경 변수도 추가 가능 (예: MAVEN_OPTS, M2_HOME 등)

- **maven.excludedFolders**: 
  - **설명**: Maven 프로젝트 검색에서 제외할 폴더 패턴
  - **현재 값**: 숨김 폴더, node_modules, target, bin 폴더 제외
  - **가능한 값**: 
    - 제외할 폴더 경로의 glob 패턴 배열
    - 대규모 프로젝트에서 성능 향상을 위해 불필요한 폴더 제외

> **💡 Maven 설정의 중요성**: 올바른 Maven 설정은 프로젝트 빌드, 의존성 해결, 테스트 실행 등 개발 과정의 핵심입니다. 특히 멀티 모듈 프로젝트에서는 정확한 Maven 설정이 필수적입니다.

### 4.5 코드 완성 및 품질 설정

```json
"java.completion.favoriteStaticMembers": [
    "org.junit.Assert.*",
    "org.junit.Assume.*",
    "org.junit.jupiter.api.Assertions.*",
    "org.junit.jupiter.api.Assumptions.*",
    "org.mockito.Mockito.*",
    "org.mockito.ArgumentMatchers.*",
    "org.mockito.Answers.*"
],
"java.completion.importOrder": [
    "java",
    "javax",
    "com",
    "org"
]
```

- **java.completion.favoriteStaticMembers**: 
  - **설명**: 자주 사용하는 정적 멤버의 자동 완성 설정
  - **현재 값**: JUnit과 Mockito의 정적 메서드 포함
  - **가능한 값**: 
    - 자주 사용하는 정적 임포트 패턴 문자열 배열

- **java.completion.importOrder**: 
  - **설명**: import 문 정렬 순서
  - **현재 값**: java, javax, com, org 순서
  - **가능한 값**: 
    - 임포트할 패키지 네임스페이스의 우선순위 배열
    - 회사/프로젝트 고유 패키지를 포함하도록 커스터마이징 가능

## 5. 추가 권장 설정 항목

### 5.1 메모리 및 성능 최적화

```json
"java.jdt.ls.vmargs": "-Xmx2G -XX:+UseG1GC -XX:+UseStringDeduplication"
```
- **설명**: Java Language Server에 할당되는 메모리 및 JVM 옵션 설정
- **권장 값**: 대규모 프로젝트의 경우 `-Xmx2G` 이상 설정

### 5.2 테스트 실행 설정

```json
"java.test.config": {
    "vmArgs": ["-ea", "-Djava.awt.headless=true"],
    "env": { "key": "value" }
}
```
- **설명**: Java 테스트 실행 시 VM 인자 및 환경 변수 설정

### 5.3 디버깅 설정

```json
"java.debug.settings.hotCodeReplace": "auto",
"java.debug.settings.enableRunDebugCodeLens": true
```
- **설명**: Hot Code Replace 설정 및 디버그 코드 렌즈 활성화

### 5.4 Maven 확장 설정

```json
"maven.view": "hierarchical",
"maven.pomfile.autoUpdateEffectivePOM": true,
"maven.terminal.useJavaHome": true,
"maven.downloadSources": true
```
- **설명**: Maven 뷰 모드, 효과적인 POM 자동 업데이트, JAVA_HOME 사용, 소스 다운로드 설정
- **중요성**: Maven 프로젝트 관리 효율성 향상

### 5.5 추가 Lombok 설정

```json
"lombok.jdt.ls.lombokSupport.lombok.version": "1.18.30"
```
- **설명**: 사용할 Lombok 버전 명시적 설정
- **중요성**: JDK 버전과 호환되는 Lombok 버전 사용 보장


## 6. Maven 컴파일러 플러그인 설정 (pom.xml)

Maven 프로젝트에서 Lombok을 올바르게 활성화하려면 `pom.xml`에 컴파일러 플러그인 설정이 필요합니다:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.11.0</version>
    <configuration>
        <source>17</source>
        <target>17</target>
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>1.18.30</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

> **💡 중요**: 이 설정은 Maven 빌드 시 Lombok 어노테이션 처리를 활성화하는 핵심 설정입니다. IDE 설정과 별개로 빌드 시스템에서도 Lombok이 작동하도록 합니다.

## 7. 트러블슈팅

### 7.1 Lombok 관련 문제

- **"cannot find symbol" 에러**: 
  - Lombok 설정 확인 (`java.jdt.ls.lombokSupport.enabled`, `java.jdt.ls.lombokSupport.agent`)
  - Maven 컴파일러 플러그인의 어노테이션 프로세서 설정 확인
  - Lombok 확장 프로그램 설치 확인

- **Hot reload 문제**: 
  - 프로젝트 정리: `mvn clean`
  - Java Language Server 재시작: Command Palette → "Java: Clean Language Server Workspace"

### 7.2 Maven 관련 문제

- **의존성 해결 실패**: 
  - Maven 캐시 정리: `mvn dependency:purge-local-repository`
  - 강제 업데이트: `mvn -U clean install`

- **빌드 실패**: 
  - 오류 로그 확인: "Output" 패널 → "Maven"
  - Maven 설정 확인: `settings.xml` 검토