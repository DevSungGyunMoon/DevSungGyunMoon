# 문성균

Java와 Spring Boot로 백엔드를 만드는 신입 개발자입니다. 만든 서비스에 직접 부하를 걸고 장애를 내 보면서 고치고, 그때 측정한 수치와 틀렸던 부분을 각 저장소 README에 적어 둡니다.

## 프로젝트

### 1. [ticketing](https://github.com/DevSungGyunMoon/ticketing) — 공연 예매 백엔드

Java 21 · Spring Boot 3.5 · JPA · MySQL 8 · Redis 7 · Docker Compose · GitHub Actions

- 한정된 좌석에 요청이 몰릴 때 정합성이 깨지는 상황을 락 없는 코드로 먼저 재현. 좌석 10석에 동시 요청 100건을 보내면 예매 8건에 잔여 3석으로 합이 맞지 않고, 92건이 데드락으로 실패
- 비관적 락, 낙관적 락(`@Version` + 재시도), Redis 분산 락을 각각 구현해 같은 조건에서 측정
- HTTP 부하 측정(좌석 100석, 동시 사용자 300명): 비관적 락 276–340 TPS, 낙관적 락 59–65 TPS, 분산 락 60–61 TPS. 세 방식 모두 초과 예매 0건
- 한 행을 두고 다투는 예매 구조에서는 낙관적 락의 재시도가 490회까지 늘어 비관적 락이 약 5배 빠름. 로컬 Docker 환경에서 잰 값이라 절대값이 아닌 상대 비교로 해석
- 단계별 커밋과 트러블슈팅 기록(테스트 멈춤, `@Version`을 붙여도 남던 데드락, 실행되지 않던 재시도)을 README에 정리

### 2. [movie-review-api](https://github.com/DevSungGyunMoon/movie-review-api) — 영화 리뷰 커뮤니티 API

Java 21 · Spring Boot 3.5 · JPA · MySQL 8 · Redis 7 · Flyway · Docker Compose · GitHub Actions · AWS EC2

- TMDB 영화 정보를 받아와 캐싱하고 회원이 리뷰와 평점을 남기는 REST API. AWS EC2 t3.micro(1GB) 한 대에 앱·MySQL·Redis를 Docker Compose로 올려 운영
- push하면 GitHub Actions가 테스트, 이미지 빌드, EC2 배포까지 진행. 테스트 100개, 라인 커버리지 94%
- 리뷰 목록 조회의 N+1을 `@EntityGraph`로 쿼리 2개로 축소. 영화 상세 조회는 Redis 캐싱으로 1.309초 → 0.0098초 (배포 서버 실측)
- Redis를 직접 내려 장애를 재현. 캐시 예외로 조회가 멈추던 것을 1초 뒤 DB로 우회하도록 수정
- 운영 중인 DB에 Flyway를 baseline 방식으로 도입해 데이터를 그대로 둔 채 전환. 도커 이미지 560MB → 423MB

### 3. [booklog](https://github.com/DevSungGyunMoon/booklog) — 독서 기록 커뮤니티 백엔드

Java 21 · Spring Boot 3.5 · Spring Security · JPA · H2

- REST API 설계, JPA, 인증/권한, 예외 처리의 기본기를 익히려고 만든 프로젝트
- JWT 기반 Stateless 인증. 조회는 누구나, 작성·수정·삭제는 로그인 필수, 본인 글과 댓글만 수정·삭제 가능
- 입력값 검증과 상황별 상태코드(400·401·403·404·409)로 예외 응답을 통일

## 연구

| 저장소 | 내용 | 소속 · 결과 |
|---|---|---|
| [pinn-fire-surrogate](https://github.com/DevSungGyunMoon/pinn-fire-surrogate) | 화재에 노출된 구조물의 열-기계 연성 거동을 예측하는 PINN surrogate. 동적 손실 가중치와 중요도 샘플링으로 학습을 안정화 (검증 NMAE 0.0915%) | 동서대학교 · 한국지능시스템학회(KIIS) 2026 춘계학술대회 발표 |
| 위 저장소의 선행 연구 | 외력에 따른 물체의 응력 분포와 변형을 PINN으로 예측하고 물리 엔진으로 시각화 | 동서대학교 일반대학원 · 한국지능시스템학회(KIIS) 2025 추계학술대회 발표 |

발표 논문

- 학습 안정성 향상을 위한 동적 손실 가중치 및 중요도 샘플링 기반 PINN 열-기계 연성 해석 모델 (KIIS Spring Conference 2026, Vol. 36, No. 1)
- PINN 알고리즘 기반 물체의 응력 및 변형 예측 시뮬레이션 (한국지능시스템학회 2025년도 추계학술대회 논문집)

후속으로 표준 화재 곡선 4종(ISO 834 · ASTM E119 · HC · RWS)을 하나의 파라메트릭 PINN으로 다루는 연구를 준비하고 있습니다.

## 기술

- 언어 — Java · Python · SQL(MySQL)
- 백엔드 — Spring Boot · Spring Security · Spring Data JPA · JWT
- 인프라 — Docker · GitHub Actions · AWS EC2 · Redis
- 테스트 — JUnit 5 · AssertJ
