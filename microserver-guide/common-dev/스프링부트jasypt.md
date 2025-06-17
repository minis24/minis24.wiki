# 🔐 Spring Boot에서 Jasypt를 사용한 설정 파일 보안 가이드

---

## 📌 Jasypt란?

Jasypt(Java Simplified Encryption)는 Java 애플리케이션에서 민감한 정보를 안전하게 저장하고 사용할 수 있도록 해주는 **암호화 라이브러리**입니다.

Spring Boot에서는 `application.yml` 또는 `application.properties`에 포함된 **DB 비밀번호**, **API 키**, **인증정보** 등의 민감한 정보를 평문으로 저장하지 않고, 암호화된 상태로 관리할 수 있도록 지원합니다.

---

## ✅ 주요 특징

- 간편한 암호화/복호화 지원
- 다양한 암호화 알고리즘 지원 (기본: PBEWithMD5AndDES)
- Spring Boot와 통합 용이
- `ENC(...)` 형식으로 암호화 문자열 관리
- 속성 파일, 환경 변수, 명령줄 인자 등 다양한 방법으로 암호화 키 제공 가능

---

## 🔧 사용 방법 (Spring Boot 기준)

### 1. 의존성 추가

**Maven**
```xml
<dependency>
    <groupId>com.github.ulisesbocchio</groupId>
    <artifactId>jasypt-spring-boot-starter</artifactId>
    <version>3.0.5</version> <!-- 최신 버전 확인 -->
</dependency>
```

**Gradle**
```groovy
implementation 'com.github.ulisesbocchio:jasypt-spring-boot-starter:3.0.5'
```

---

### 2. Jasypt 설정 구성

Spring Boot 프로젝트에 Jasypt를 설정하기 위해 Configuration 클래스를 생성합니다.

아래는 우리 프로젝트에서 사용 중인 `JasyptConfig` 클래스입니다:

```java
@Configuration
public class JasyptConfig {
    
    /**
     * VM 환경변수로 설정함
     */
    @Value("${jasypt.encryptor.password}")
    private String KEY;
    
    @Bean(name = "jasyptStringEncryptor")
    StringEncryptor stringEncryptor() {
        PooledPBEStringEncryptor encryptor = new PooledPBEStringEncryptor();
        
        SimpleStringPBEConfig config = new SimpleStringPBEConfig();
        config.setPassword(KEY);
        config.setPoolSize("1");
        config.setAlgorithm("PBEWithMD5AndDES");
        config.setStringOutputType("base64");
        config.setKeyObtentionIterations("1000");
        config.setSaltGeneratorClassName("org.jasypt.salt.RandomSaltGenerator");
        encryptor.setConfig(config);
        
        return encryptor;
    }
}
```

---

### 3. application.yml 또는 application.properties 설정

우리 프로젝트에서는 `application-local.yml`에 다음과 같이 Jasypt를 설정하고 있습니다:

```yaml
jasypt:
  encryptor:
    # bean 이름은 java config 파일에서 설정한 이름과 같아야 한다.
    bean: jasyptStringEncryptor
    # 아래 비밀번호는 VM환경변수로 설정함.
    # password: your_password
```

실제 설정 파일에서 암호화된 값 사용 예:

```yaml
spring:
  datasource:
    username: ENC(qfteYBbifA/CcSB2Jb8gLQ==)
    password: ENC(da7poHbvSZln+ytP3H3RLEvaQvIbHGBh)
    jdbc-url: ENC(J6D3YbcIEveOHhAyaDmjtsUhDoQOQctmxswe6VUYxV428MBjyPQd05bX+vAuwg4e...)
```

---

### 4. 암호화 키 지정 방법

암호화 키는 보안을 위해 애플리케이션 외부에서 제공하는 것이 좋습니다. 다음 방법 중 하나를 선택할 수 있습니다:

**환경 변수 사용**
```bash
export JASYPT_ENCRYPTOR_PASSWORD=your-secret-key
```

**JVM 시스템 속성으로 전달**
```bash
java -Djasypt.encryptor.password=your-secret-key -jar your-app.jar
```

우리 프로젝트에서는 JVM 시스템 속성 방식을 사용하여 암호화 키를 제공합니다.

---

### 5. 암호화 방법

우리 프로젝트에서는 `JasyptTest` 클래스를 통해 평문을 암호화하고 복호화하는 기능을 제공합니다:

```java
public class JasyptTest {
    
    static String encryptKey = "your-secret-key";
    
    public static void main(String[] args) {
        String plainText = "평문...";
        
        String encrypted = jasyptEncrypt(plainText);
        String decrypted = jasyptDecryt(encrypted);
        
        System.out.println("암호화: " + encrypted);
        System.out.println("복호화: " + decrypted);
    }
    
    private static String jasyptEncrypt(String input) {
        StandardPBEStringEncryptor encryptor = new StandardPBEStringEncryptor();
        encryptor.setAlgorithm("PBEWithMD5AndDES");
        encryptor.setPassword(encryptKey);
        return encryptor.encrypt(input);
    }
    
    private static String jasyptDecryt(String input) {
        StandardPBEStringEncryptor encryptor = new StandardPBEStringEncryptor();
        encryptor.setAlgorithm("PBEWithMD5AndDES");
        encryptor.setPassword(encryptKey);
        return encryptor.decrypt(input);
    }
}
```

실행 후 출력된 암호화 값을 `ENC(암호화된_값)` 형식으로 설정 파일에 적용할 수 있습니다.

---

## 🔍 프로젝트 사용 사례

우리 프로젝트에서는 Jasypt를 활용하여 다음과 같은 민감 정보를 암호화하고 있습니다:

1. **데이터베이스 연결 정보**
   - JDBC URL, 사용자 이름, 비밀번호

2. **SSL 인증서 비밀번호**
   - 키스토어 비밀번호
   - 트러스트스토어 비밀번호

3. **OAuth2 클라이언트 정보**
   - 클라이언트 ID
   - 클라이언트 시크릿

암호화된 정보는 `ENC(...)` 형식으로, 여러 설정 파일(`application-datasource.yml`, `application-ssl.yml`, `application-security.yml` 등)에 분산되어 있습니다.

---

## ✨ 고급 설정 옵션

Jasypt는 다양한 설정 옵션을 제공합니다. 우리 프로젝트의 `JasyptConfig` 클래스에서 사용 중인 주요 설정:

- **알고리즘**: `PBEWithMD5AndDES` (기본값)
- **암호화 출력 타입**: `base64`
- **키 획득 반복 횟수**: `1000`
- **솔트 생성기**: `RandomSaltGenerator`
- **풀 크기**: `1`

더 강력한 암호화를 위해서는 다음과 같은 알고리즘 사용을 고려할 수 있습니다:
- `PBEWITHHMACSHA512ANDAES_256`
- `PBEWITHHMACSHA384ANDAES_256`

```java
config.setAlgorithm("PBEWITHHMACSHA512ANDAES_256");
```

---

## 🛡️ 보안 팁

- **암호화 키 관리**: 암호화 키는 절대 소스 코드나 Git에 포함하지 말고, 환경 변수 또는 별도 보안 저장소에 보관해야 합니다.
- **강력한 알고리즘 사용**: 가능한 경우 더 강력한 알고리즘을 사용하세요.
- **암호화 키 정기 변경**: 정기적으로 암호화 키를 변경하고, 그에 따라 암호화된 값도 업데이트하세요.
- **접근 제어**: 암호화 키와 암호화/복호화 테스트 코드에 대한 접근을 제한하세요.
- **대안 솔루션 고려**: 대규모 또는 고보안 환경에서는 HashiCorp Vault, AWS Secrets Manager, Azure Key Vault 등의 솔루션도 고려할 수 있습니다.

---

## 📚 참고자료

- [Jasypt 공식 문서](http://www.jasypt.org/)
- [Jasypt Spring Boot GitHub](https://github.com/ulisesbocchio/jasypt-spring-boot)
- [Spring Boot Jasypt 통합 가이드](https://www.baeldung.com/spring-boot-jasypt)