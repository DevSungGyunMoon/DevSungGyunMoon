# 안녕하세요, 문성균입니다

Java와 Spring Boot로 백엔드를 공부하고 있는 신입 개발자입니다.

최근에는 공연 예매 서비스를 만들면서 비관적 락, 낙관적 락, Redis 분산 락을 직접 구현해 같은 조건에서 비교해 봤습니다. 영화 리뷰 API는 AWS EC2에 올려 두었고, push하면 테스트부터 배포까지 자동으로 돌아갑니다.

백엔드와 별개로 물리 정보 신경망(PINN) 연구를 했고, KIIS 학술대회에서 두 번 발표했습니다.

프로젝트를 하면서 막혔던 부분과 해결한 과정은 각 저장소 README에 적어 두었습니다.

<br/>

## 🛠 Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java_21-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![JPA](https://img.shields.io/badge/Spring_Data_JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

**Data**

![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_7-DC382D?style=flat-square&logo=redis&logoColor=white)

**Infra · Test**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)
![JUnit5](https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white)

**Research**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

<br/>

## 📌 Projects

### 🎟 [ticketing](https://github.com/QDCore/ticketing) — 공연 예매 백엔드

> 한정된 좌석에 요청이 몰릴 때 어떻게 정합성을 지킬 것인가

- **비관적 락 · 낙관적 락 · Redis 분산 락** 세 가지를 직접 구현하고 같은 조건에서 측정·비교
- 문제 발견 → 원인 분석 → 해결 과정을 단계별 커밋으로 기록
- `Java 21` `Spring Boot` `MySQL` `Redis` `Docker Compose` `GitHub Actions`

### 🎬 [movie-review-api](https://github.com/QDCore/movie-review-api) — 영화 리뷰 커뮤니티 API

> push 한 번으로 테스트 → 이미지 빌드 → AWS EC2 배포까지

- TMDB 외부 API 연동과 Redis 캐싱 · 조회수 랭킹
- 테스트 100개, 라인 커버리지 94%
- GitHub Actions CI/CD로 1GB 메모리 EC2에 Docker Compose 배포·운영
- `Java 21` `Spring Boot` `MySQL` `Redis` `Docker` `AWS EC2`

### 📚 [booklog](https://github.com/QDCore/booklog) — 독서 기록 커뮤니티 백엔드

> REST API 설계 · JPA · 인증/권한 · 예외 처리 기본기

- JWT 기반 Stateless 인증, 작성자 본인만 수정·삭제 가능한 권한 처리
- 입력값 검증과 상황별 HTTP 상태코드로 일관된 예외 응답
- `Java 21` `Spring Boot` `Spring Security` `JPA`

<br/>

## 🔬 Research

### 🔥 [pinn-fire-surrogate](https://github.com/QDCore/pinn-fire-surrogate) — 화재 노출 구조물의 열-기계 연성 거동 예측

- 물리 정보 신경망(PINN) 기반 surrogate 모델 연구
- **KIIS 2025 추계학술대회** 발표 — 외력에 의한 변형·응력 예측
- **KIIS 2026 춘계학술대회** 발표 — ISO 834 표준화재 열-기계 연성 해석 (검증 NMAE 0.0915%)
- 후속 연구: 4종 표준 화재 곡선을 단일 파라메트릭 PINN으로 처리

<br/>

## 📫 Contact

- GitHub: [@QDCore](https://github.com/QDCore)
<!-- 이메일·블로그·이력서 링크를 공개하려면 아래 주석을 풀고 채워주세요 -->
<!-- - Email: your@email.com -->
<!-- - Blog: https://... -->
