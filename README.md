# Portfolio Web API

개인 포트폴리오 사이트의 백엔드 API 서버입니다. **Spring Boot 3.4.2 / Java 17** 기반으로, Spring Security와 JWT를 사용한 로그인·로그아웃을 중심으로 구성했습니다.

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 언어 · 프레임워크 | Java 17, Spring Boot 3.4.2 |
| 보안 | Spring Security, JJWT 0.11.5 (Access / Refresh Token) |
| 데이터 접근 | Spring Data JPA, MyBatis 3.0.3, MariaDB(`mariadb-java-client`), H2 |
| API 문서 | springdoc-openapi 2.8.0 (Swagger UI) |
| 빌드 · 배포 | Gradle, Docker, GitHub Actions, Jenkins |
| 기타 | Lombok, Logback, MessageSource(한국어 메시지) |

## 구현된 기능

- **로그인** `POST /api/login`
  - 아이디로 사용자를 조회하고, 입력한 비밀번호에 DB에 저장된 salt를 붙여 SHA-256으로 비교합니다.
  - 성공 시 Access Token(12시간)과 Refresh Token(24시간)을 발급합니다.
  - 로그인 요청 IP를 기록합니다.
- **로그아웃** `POST /api/logout`
- **공통 응답** — `CommonResponse` 형식과 응답 코드 enum으로 API 응답을 통일
- **예외 처리** — 전역 예외 처리(`ApiExceptionHandler`), 인증 실패(`JwtAuthenticationEntryPoint`)·접근 거부(`CustomAccessDeniedHandler`) 핸들러
- **JWT 필터** — 요청마다 토큰을 검사하는 `JwtRequestFilter`
- **MyBatis + JPA 병행 구성** — `DataBaseConfig`에서 DataSource·SqlSessionFactory·EntityManagerFactory를 함께 등록하고, SQL은 `src/main/resources/mapper/**/*.xml`에서 관리
- **API 문서** — Swagger UI `/api-docs`, OpenAPI JSON `/api-docs/json`
- **다국어 메시지** — `messages_ko.properties`로 응답 메시지 분리

회원(User) 컨트롤러는 확장을 위해 클래스만 만들어 둔 상태이며, 현재 구현된 API는 로그인·로그아웃입니다.

## 프로젝트 구조

```
src/main/java/com/_2je7/pofol
├── Common/          # 공통 응답 예제, 응답 유틸, SHA-256
├── Config/          # 보안·JWT·DB·Swagger·로케일 설정
│   ├── JWT/         # WebSecurityConfig, JwtTokenUtil, JwtRequestFilter 등
│   ├── DB/          # DataSource / MyBatis / JPA 설정
│   └── Swagger/     # OpenAPI 설정
├── Controller/      # Login, User
├── Service/         # Auth, Login
├── Dao/             # MyBatis 매퍼 인터페이스
├── Repository/      # Spring Data JPA 리포지토리
├── Entity/          # JPA 엔티티
├── Dto/             # 요청·응답 DTO
└── Enum/            # 응답 코드

src/main/resources
├── application.properties
├── mapper/          # MyBatis SQL XML
├── messages/        # 메시지 리소스
└── logback/         # 로깅 설정
```

## 실행 방법

`application.properties`가 `prod` 프로파일을 사용하므로, 저장소에 포함되지 않는 `src/main/resources/application-prod.properties`에 접속 정보를 두고 실행합니다.

```properties
# application-prod.properties (Git에 커밋하지 않습니다)
spring.db.datasource.jdbc-url=jdbc:mariadb://localhost:3306/pofol
spring.db.datasource.username=<DB 계정>
spring.db.datasource.password=<DB 비밀번호>
spring.db.datasource.driver-class-name=org.mariadb.jdbc.Driver
spring.jpa.hibernate.ddl-auto=none
spring.jpa.generate-ddl=false
spring.jpa.show-sql=false
api.access.token.secretkey=<충분히 긴 임의 문자열>
```

```bash
./gradlew bootRun
# 기본 포트 8080, Swagger UI: http://localhost:8080/api-docs
```

## 배포

- `Dockerfile`: JDK 17 이미지 위에 빌드된 jar를 올려 실행
- `.github/workflows/gradle-publish.yml`: `main` 브랜치 push 또는 릴리스 생성 시 Gradle 빌드 → Docker Hub 이미지 push → Jenkins 배포 트리거
- DB 접속 정보·JWT 서명 키·Docker Hub·Jenkins 자격 증명은 모두 GitHub Actions Secrets로 주입하며, 저장소에는 값을 두지 않습니다.
