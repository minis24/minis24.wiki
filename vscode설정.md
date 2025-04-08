# VSCode에서 Java 프로젝트 실행 설정 가이드 (launch.json)

이 가이드는 VSCode에서 Java 프로젝트를 실행하기 위한 launch.json 설정 방법을 설명합니다.

## 목차
1. [사전 준비사항](#사전-준비사항)
2. [launch.json 설정 방법](#launchjson-설정-방법)
3. [프로젝트 실행 방법](#프로젝트-실행-방법)
4. [환경별 설정 관리](#환경별-설정-관리)
5. [문제 해결 가이드](#문제-해결-가이드)
6. [디버깅 가이드](#디버깅-가이드)

## 사전 준비사항

### VSCode 필수 확장 프로그램 설치
1. Java Extension Pack
   - Java 개발에 필요한 기본 확장 프로그램 모음
   - 설치 방법: VSCode 확장 마켓플레이스에서 'Java Extension Pack' 검색 후 설치

2. Spring Boot Extension Pack (선택사항)
   - Spring Boot 프로젝트 개발 시 필요
   - 설치 방법: VSCode 확장 마켓플레이스에서 'Spring Boot Extension Pack' 검색 후 설치

## launch.json 설정 방법

### launch.json 파일 생성
1. VSCode에서 `Command + Shift + P` (Mac) 또는 `Ctrl + Shift + P` (Windows) 를 눌러 명령 팔레트를 엽니다.
2. 명령 팔레트에 "Java: Create Java Launch Config" 를 입력하고 선택합니다.
3. `.vscode` 폴더에 `launch.json` 파일이 자동으로 생성됩니다.

### launch.json 기본 설정
아래는 기본적인 launch.json 설정 예시입니다:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "java",
            "name": "Microserver Admin Local",
            "request": "launch",
            "mainClass": "${workspaceFolder}/src/main/java/your/main/class/path/Application.java",
            "projectName": "microserver-admin",
            "vmArgs": [
                "-Djava.security.egd=file:/dev/./urandom",
                "-Dspring.profiles.active=local",
                "-DPROJECT_NAME=m-admin",
                "-DSERVER.PORT=8443",
                "-DRUNNING.MODE=LOCAL",
                "-DSERVER.INSTANCE.ID=01",
                "-Dproject-dir=/Volumes/data/projects/001_microserver",
                "-Dlogging.config=file:/Volumes/data/projects/001_microserver/local-resource/config/logback/logback-config.xml",
                "-Dbase-dir=/Volumes/data/0001_dev/localDevMicroServer",
                "-Djasypt.encryptor.password=qwer1234"
            ],
            "env": {
                "SPRING_PROFILES_ACTIVE": "local"
            }
        }
    ]
}
```

### 주요 설정 항목 설명
| 항목 | 설명 | 예시 |
|------|------|------|
| name | 실행 구성의 이름 | "Microserver Admin Local" |
| type | 실행할 프로그램 유형 | "java" |
| request | 실행 모드 | "launch" 또는 "attach" |
| mainClass | 메인 클래스 경로 | "${workspaceFolder}/src/main/java/com/example/Application.java" |
| projectName | 프로젝트 이름 | "microserver-admin" |
| vmArgs | JVM 실행 인자 배열 | ["-Dspring.profiles.active=local", ...] |
| env | 환경 변수 설정 | {"SPRING_PROFILES_ACTIVE": "local"} |

## 프로젝트 실행 방법

### VSCode UI를 통한 실행
1. VSCode 좌측의 실행 및 디버그 아이콘 클릭 (`Shift + Command + D`)
2. 상단 드롭다운에서 원하는 실행 구성 선택
3. 실행 버튼(녹색 삼각형) 클릭 또는 `F5` 키 입력

### 명령 팔레트를 통한 실행
1. `Command + Shift + P` (Mac) 또는 `Ctrl + Shift + P` (Windows)로 명령 팔레트 실행
2. "Debug: Start Debugging" 입력 후 선택
3. 원하는 실행 구성 선택

## 환경별 설정 관리

여러 환경에 대한 설정을 하나의 launch.json 파일에서 관리할 수 있습니다:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "java",
            "name": "Local Environment",
            "vmArgs": [
                "-Dspring.profiles.active=local",
                // ... 로컬 환경 설정
            ]
        },
        {
            "type": "java",
            "name": "Development Environment",
            "vmArgs": [
                "-Dspring.profiles.active=dev",
                // ... 개발 환경 설정
            ]
        },
        {
            "type": "java",
            "name": "Production Environment",
            "vmArgs": [
                "-Dspring.profiles.active=prod",
                // ... 운영 환경 설정
            ]
        }
    ]
}
```

## 문제 해결 가이드

### 일반적인 문제 해결
1. mainClass를 찾지 못하는 경우
   - 프로젝트가 정상적으로 빌드되었는지 확인
   - mainClass 경로가 정확한지 확인
   - Java Project Explorer에서 프로젝트 우클릭 후 "Update Project Configuration" 실행

2. VM 인자 관련 오류
   - 경로에 공백이 포함된 경우 따옴표로 감싸기
   - 경로 구분자가 운영체제에 맞는지 확인
   - 환경 변수가 올바르게 설정되었는지 확인

3. 클래스패스 문제
   - 프로젝트의 의존성이 올바르게 해결되었는지 확인
   - Maven/Gradle 프로젝트의 경우 빌드 도구 새로고침 실행

## 디버깅 가이드

### 기본 디버깅 기능
| 기능 | 단축키 | 설명 |
|------|--------|------|
| 중단점 설정/해제 | F9 | 코드 라인 번호 왼쪽 클릭 |
| 다음 단계 실행 | F10 | 현재 라인 실행 후 다음 라인으로 이동 |
| 함수 내부 진입 | F11 | 함수 내부로 진입하여 디버깅 |
| 디버깅 계속 | F5 | 다음 중단점까지 실행 계속 |
| 디버깅 중지 | Shift + F5 | 디버깅 세션 종료 |

### 디버깅 뷰 활용
- 변수 조사: 디버그 모드에서 변수에 마우스 오버
- 워치 추가: 디버그 뷰에서 변수 우클릭 후 "Add to Watch" 선택
- 조건부 중단점: 중단점 우클릭 후 조건 설정

## 참고 자료
- [VSCode Java Debugging 공식 문서](https://code.visualstudio.com/docs/java/java-debugging)
- [Spring Boot in VSCode 공식 문서](https://code.visualstudio.com/docs/java/java-spring-boot)

---
이 문서는 지속적으로 업데이트됩니다. 문의사항이나 개선사항이 있으시면 이슈를 등록해 주세요.