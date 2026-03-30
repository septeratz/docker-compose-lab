# 🚀 SpringBoot & MySQL Docker Orchestration

이 프로젝트는 사전 빌드된 Spring Boot 애플리케이션(JAR)과 MySQL 데이터베이스를 `docker-compose`를 활용하여 안정적으로 배포하고 관리하기 위해 구성된 프로젝트다.


## 🎯 핵심 아키텍처 및 고찰

이 구성의 핵심은 단순히 컨테이너를 동시에 띄우는 것이 아니라, **컨테이너 간의 실행 순서와 의존성을 제어**하는 데 있다.

1. **DB 생존 검증 (Health check):** MySQL 컨테이너 내부에서 `mysqladmin ping` 명령어를 통해 DB가 쿼리를 받을 준비가 완전히 끝났는지 지속적으로 확인한다.
2. **실행 순서 보장** (`depends_on`): App 컨테이너는 DB 컨테이너가 `healthy` 상태를 보고할 때까지 실행을 대기한다.
3. **경량화 배포:** 무거운 빌드 과정 없이, JRE Alpine 베이스 이미지와 전달받은 `jar` 파일만 결합하여 컨테이너 생성 속도와 리소스 효율을 극대화하였다.

## 📂 디렉토리 구조
```text
.
├── docker-compose.yml   # 컨테이너 오케스트레이션 및 Health Check 설정
├── Dockerfile           # Spring Boot 앱 실행용 초경량 JRE 이미지 정의
└── app.jar              # 빌드된 Spring Boot 애플리케이션 (실행 파일)
```

## 🛠️ 실행 방법 (How to Run)

1. 빌드된 Spring Boot의 `.jar` 파일을 `app.jar`로 이름을 변경하여 프로젝트 루트 경로에 위치시킨다.\
해당 jar 파일의 이름이 변경된 경우 docker-compose.yml에서 파일명을 변경하여야 한다.
2. 아래 명령어를 통해 컨테이너를 백그라운드에서 띄운다.
   ```bash
   docker-compose up -d
   ```
3. 컨테이너가 순차적으로 실행되는 과정을 실시간으로 모니터링한다.
   ```bash
   watch -n 1 docker ps
   ```
4. 서비스 종료 및 리소스 정리 시 아래 명령어를 사용한다.
   ```bash
   docker-compose down
   ```

## 🔬 Questions

**Q. MySQL이 죽었을 경우(또는 접속 실패 시) App 컨테이너 생성 여부와 소요 시간은?**

**결과:** App 컨테이너는 **실행되지 않음.** 정확히는 `Created` 상태에 머물고, `Running` 상태로 넘어가지 않는다.
* **소요 시간 및 원리:** `docker-compose.yml`에 설정된 시간에 따라 수학적으로 결정됨.(예: `start_period(30s)` + `interval(10s) * retries(3)`).\
최대 약 60초 동안 DB가 응답하지 않으면 DB 컨테이너는 `unhealthy` 상태로 전환되며, App 컨테이너는 의존성 에러와 함께 구동이 취소된다다. 
* 이를 통해 DB가 없는 상태에서 App만 켜져서 발생하는 불필요한 연쇄 에러와 무의미한 리소스 낭비를 인프라 단에서 **원천 차단**할 수 있다.