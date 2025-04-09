# VS Code에서 Maven Settings.xml 파일 설정하기

## 개요
Maven의 `settings.xml` 파일은 Maven 빌드 설정을 관리하는 중요한 파일입니다. 일반적으로 Maven은 기본적으로 `~/.m2/settings.xml` 또는 `${maven.home}/conf/settings.xml`을 사용하지만, 이 프로젝트에서는 **`local-resource/config/maven/settings_microserver.xml`** 파일을 사용하고 있습니다.

## 프로젝트별 설정 파일

이 프로젝트는 표준 Maven 설정 대신 프로젝트 전용 설정 파일을 사용합니다:
- **파일 경로**: `/Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml`
- **목적**: 프로젝트 전용 리포지토리, 프로필, 빌드 경로 등 커스텀 설정 제공
- **특징**: 로컬, 개발, 운영 환경에 따른 프로필을 포함

## VS Code에서 Maven 설정하기

1. **VS Code에서 settings.json 파일 열기**:
   - `Cmd+Shift+P`(Mac) 또는 `Ctrl+Shift+P`(Windows)를 눌러 명령 팔레트 열기
   - `Preferences: Open User Settings (JSON)` 입력하고 선택

2. **Maven 설정 추가**:
   ```json
   {
     "maven.executable.path": "/path/to/maven/bin/mvn",
     "maven.settingsFile": "/Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml",
     "java.configuration.maven.userSettings": "/Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml"
   }
   ```

## 명령줄에서 설정 적용하기

Maven을 명령줄에서 실행할 때 프로젝트의 커스텀 설정 파일을 지정하려면:

```bash
mvn -s /Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml [command]
```

## 주의사항

* 이 프로젝트에서는 표준 위치의 `settings.xml` 대신 프로젝트 전용 `settings_microserver.xml`을 사용합니다.
* 모든 팀원이 동일한 설정 파일을 사용하도록 해야 합니다.
* POM 파일에서 `${project.resourcepath}`와 같은 변수는 이 settings 파일에서 정의됩니다.

## 관련 명령어

```bash
# 현재 사용 중인 Maven 설정 확인
mvn help:effective-settings

# 특정 설정 파일로 Maven 실행
mvn -s /Volumes/data/projects/001_microserver/local-resource/config/maven/settings_microserver.xml clean install
```
```