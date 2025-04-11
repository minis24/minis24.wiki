
# Maven 컴파일러 플러그인 설정 가이드: Lombok 통합 및 Java 17 지원

## 1. 기본 설정 구조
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

## 2. 주요 설정 항목 설명

### 2.1 컴파일러 버전 설정
- **source**: 소스 코드의 Java 버전 (예: 17)
- **target**: 생성된 클래스 파일의 Java 버전 (예: 17)
- **release**: source와 target을 동시에 설정하는 단축 옵션

### 2.2 어노테이션 프로세서 설정
- **annotationProcessorPaths**: 어노테이션 프로세서 의존성 설정
  - Lombok, MapStruct 등 어노테이션 기반 코드 생성 도구 통합
  - 각 프로세서의 버전 관리 및 호환성 보장

### 2.3 추가 설정 옵션
```xml
<configuration>
    <!-- 기본 설정 -->
    <source>17</source>
    <target>17</target>
    
    <!-- 어노테이션 프로세서 설정 -->
    <annotationProcessorPaths>
        <path>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.18.30</version>
        </path>
    </annotationProcessorPaths>
    
    <!-- 컴파일러 옵션 -->
    <compilerArgs>
        <arg>-parameters</arg>  <!-- 메서드 파라미터 이름 보존 -->
        <arg>-Xlint:all</arg>   <!-- 모든 경고 메시지 표시 -->
    </compilerArgs>
    
    <!-- 인코딩 설정 -->
    <encoding>UTF-8</encoding>
    
    <!-- 디버그 정보 생성 -->
    <debug>true</debug>
    <debuglevel>lines,vars,source</debuglevel>
</configuration>
```

## 3. 고급 설정 옵션

### 3.1 멀티 모듈 프로젝트 설정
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
            <!-- 추가 어노테이션 프로세서 -->
            <path>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct-processor</artifactId>
                <version>1.5.5.Final</version>
            </path>
        </annotationProcessorPaths>
        <!-- 모듈 경로 설정 -->
        <compilerArgs>
            <arg>--module-path</arg>
            <arg>${project.build.directory}/modules</arg>
        </compilerArgs>
    </configuration>
</plugin>
```

### 3.2 성능 최적화 설정
```xml
<configuration>
    <!-- 병렬 컴파일 활성화 -->
    <useIncrementalCompilation>true</useIncrementalCompilation>
    <fork>true</fork>
    <meminitial>128m</meminitial>
    <maxmem>512m</maxmem>
    
    <!-- 캐시 설정 -->
    <compilerReuseStrategy>reuseCreated</compilerReuseStrategy>
    <showWarnings>true</showWarnings>
</configuration>
```

## 4. 문제 해결 및 디버깅

### 4.1 일반적인 문제 해결
- **버전 불일치**: Lombok 버전과 Java 버전의 호환성 확인
- **의존성 충돌**: 다른 어노테이션 프로세서와의 충돌 해결
- **메모리 문제**: 컴파일러 메모리 설정 조정

### 4.2 디버깅 설정
```xml
<configuration>
    <verbose>true</verbose>
    <showWarnings>true</showWarnings>
    <compilerArgs>
        <arg>-Xlint:all</arg>
        <arg>-XprintRounds</arg>
        <arg>-XprintProcessorInfo</arg>
    </compilerArgs>
</configuration>
```
```