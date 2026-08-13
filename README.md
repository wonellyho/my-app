직원채용완료

# 금융권 개발자 준비 로드맵

금융권 개발자를 준비하는 학생을 위한 **기술 스택·도메인 지식·프로젝트·학습 순서**를 정리한 웹페이지입니다.

단순히 금융 서비스를 흉내 내는 프로젝트보다, 실제 금융 시스템에서 중요하게 다뤄지는 **트랜잭션, 데이터 정합성, 동시성, 장애 처리, 보안, 대용량 데이터 처리** 등의 역량을 어떻게 준비하면 좋은지 정리했습니다.

🔗 **Live Page**
https://wonellyho.github.io/my-app/

---

## 📌 주요 내용

### 1. 금융권 개발자 핵심 기술

금융권 백엔드 개발을 기준으로 우선적으로 준비하면 좋은 기술을 정리했습니다.

- Java
- Spring Boot
- SQL / RDBMS
- Computer Science
  - 자료구조 / 알고리즘
  - 운영체제
  - 네트워크
  - 데이터베이스

- Linux / Git
- Testing
- Authentication / Authorization
- Docker / CI/CD
- Redis / Kafka

특히 금융 서비스에서는 단순 CRUD 구현보다 **Transaction과 데이터 정합성**에 대한 이해가 중요합니다.

---

## 🏦 금융 도메인

개발자가 기본적으로 이해하면 좋은 금융 서비스의 구조를 정리했습니다.

| 영역        | 주요 개념              | 개발 관점                        |
| ----------- | ---------------------- | -------------------------------- |
| 계좌 / 원장 | 잔액, 입출금, 거래내역 | Transaction, Lock, 데이터 정합성 |
| 지급결제    | 이체, 결제, 승인, 취소 | API 연동, Retry, Idempotency     |
| 대출        | 원금, 이자, 상환, 연체 | 계산 로직, Batch                 |
| 예금 / 적금 | 금리, 만기, 이자       | 비즈니스 로직, 날짜 처리         |
| 증권        | 주문, 체결, 잔고       | 실시간 처리, 순서 보장           |
| 인증 / 보안 | 본인인증, 접근권한     | OAuth2, JWT, 권한 관리           |
| 회계 / 정산 | 거래 기록, 결산        | 대량 SQL, Batch, 데이터 검증     |

---

## 💻 추천 프로젝트

금융권 개발자를 준비하면서 단계적으로 만들어볼 만한 프로젝트를 정리했습니다.

### LEVEL 1 — 인터넷뱅킹 API

간단한 계좌 시스템을 구현합니다.

- 회원 관리
- 계좌 생성
- 입금 / 출금
- 계좌이체
- 거래내역 조회
- Spring Boot
- MySQL / PostgreSQL
- Transaction

---

### LEVEL 2 — 동시성을 고려한 계좌이체 시스템

동일한 계좌에 여러 요청이 동시에 들어오는 상황을 처리합니다.

주요 학습 내용:

- DB Lock
- Isolation Level
- Optimistic Lock
- Pessimistic Lock
- 중복 요청 방지
- Concurrency Test

---

### LEVEL 3 — 결제 승인 / 취소 / 정산 시스템

실제 결제 시스템에서 발생할 수 있는 실패 상황을 고려합니다.

주요 학습 내용:

- Idempotency Key
- Retry
- Timeout
- 결제 상태 관리
- 실패 거래 처리
- Spring Batch

---

### LEVEL 4 — 대용량 거래 데이터 처리

대량의 거래 데이터를 생성하고 성능을 개선해봅니다.

주요 학습 내용:

- Index
- Query Tuning
- Pagination
- Spring Batch
- 부하 테스트
- 성능 측정

---

### LEVEL 5 — 이벤트 기반 금융 시스템

거래 이후 발생하는 작업을 비동기로 처리합니다.

예:

```text
계좌이체 완료
      ↓
Transaction Event
      ↓
Kafka
 ├─ 알림 서비스
 ├─ 거래 분석
 └─ 포인트 시스템
```

주요 학습 내용:

- Kafka
- Event-driven Architecture
- Consumer
- Event 중복 처리
- 장애 복구

---

## 🔐 금융 시스템에서 특히 중요한 것

금융 서비스에서는 기능 구현뿐 아니라 다음 문제를 함께 고민해야 합니다.

### 데이터 정합성

```text
송금 요청
↓
출금
↓
입금
```

출금은 성공했지만 입금이 실패하는 상황이 발생하면 안 됩니다.

따라서 Transaction을 통해 여러 작업을 하나의 작업처럼 처리해야 합니다.

---

### 동시성

동일한 계좌에 동시에 여러 출금 요청이 들어오는 상황을 고려해야 합니다.

```text
현재 잔액: 10,000원

요청 A → 8,000원 출금
요청 B → 8,000원 출금
```

잘못 구현하면 잔액 이상의 금액이 출금될 수도 있습니다.

이를 해결하기 위해 다음 개념을 사용할 수 있습니다.

- DB Lock
- Optimistic Lock
- Pessimistic Lock
- Isolation Level

---

### Idempotency

사용자가 송금 버튼을 여러 번 누르거나 네트워크 문제로 동일 요청이 반복되더라도 거래가 한 번만 수행되어야 합니다.

```text
POST /transfer

Request
↓
Network Timeout
↓
Client Retry
↓
같은 거래가 다시 실행되면?
```

금융 시스템에서는 이러한 **중복 거래 방지**가 중요합니다.

---

### 장애 처리

외부 기관이나 다른 서버와 통신하는 과정에서는 언제든 실패가 발생할 수 있습니다.

따라서 다음과 같은 상황을 고려해야 합니다.

- Timeout
- Retry
- Circuit Breaker
- Dead Letter Queue
- Transaction Rollback
- 실패 거래 재처리

---

## 🗺️ 학습 로드맵

```text
STEP 1
Java + CS 기본기
        ↓
STEP 2
Spring Boot + SQL
        ↓
STEP 3
금융 도메인 프로젝트
        ↓
STEP 4
Transaction / Concurrency
        ↓
STEP 5
배포 / 로그 / 모니터링
        ↓
STEP 6
Redis / Kafka / Batch
        ↓
STEP 7
대용량 금융 시스템
```

### STEP 1. Java + CS

- Java
- 객체지향
- 자료구조 / 알고리즘
- 운영체제
- 네트워크
- 데이터베이스

### STEP 2. Spring Boot + SQL

- REST API
- Spring MVC
- JPA
- SQL
- Transaction
- Validation
- Exception Handling

### STEP 3. 금융 프로젝트

계좌이체나 결제처럼 **돈의 흐름이 존재하는 서비스**를 직접 구현합니다.

### STEP 4. 안정성

프로젝트에 다음 문제를 추가합니다.

- 동시 요청
- 중복 요청
- 서버 오류
- DB 오류
- 외부 API 오류

### STEP 5. 운영 경험

서비스를 직접 배포하고 운영해봅니다.

- Docker
- Cloud
- CI/CD
- Logging
- Monitoring
- Load Test

### STEP 6. 분산 시스템

필요에 따라 다음 기술을 학습합니다.

- Redis
- Kafka
- Spring Batch
- Kubernetes

---

## 🎯 금융권 개발자를 준비하며 쌓으면 좋은 경험

기술 스택의 개수보다 **문제를 해결한 경험**을 만드는 것이 중요합니다.

좋은 경험의 예:

```text
❌ Spring Boot로 계좌이체 기능을 구현했다.

⭕ 동시에 여러 송금 요청이 발생했을 때
   잔액 정합성 문제가 발생하는 것을 확인했다.

   DB Lock을 적용하여 해결했고,
   동시성 테스트를 통해 정상적으로 동작하는 것을 검증했다.
```

또는:

```text
❌ MySQL을 사용했다.

⭕ 거래 데이터가 증가하면서 조회 속도가 느려졌다.

   실행계획을 분석하고 Index를 적용해
   조회 성능을 개선했다.
```

이처럼 **문제 → 원인 분석 → 해결 → 검증** 과정이 드러나는 경험을 만드는 것이 목표입니다.

---

## 🧩 최종적으로 갖추고 싶은 역량

```text
Java
Spring Boot
SQL / RDBMS
Transaction
Concurrency
Testing
Security
Linux
Docker
CI/CD
Redis
Kafka
Spring Batch
Monitoring
Financial Domain
```

단순히 Java/Spring을 사용할 줄 아는 개발자가 아니라,

> **금융 거래가 안전하고 정확하게 처리되도록 설계할 수 있는 개발자**

를 목표로 합니다.

---

## 🌐 배포

이 프로젝트는 **GitHub Pages**를 이용해 배포했습니다.

🔗 https://wonellyho.github.io/my-app/

---

## 📂 Repository

```text
my-app/
│
├── index.html
└── README.md
```

`index.html`에 금융권 개발자 준비 로드맵 웹페이지가 구현되어 있습니다.
