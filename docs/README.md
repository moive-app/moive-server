# MOIVE (모이브) Server

> 모임원들의 일정과 출발지를 모아 만날 지역과 장소를 추천하고, 투표로 확정하는 모임 장소 추천 앱

<a href="https://play.google.com/store/apps/details?id=com.moive.app">
  <img src="https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white"/>
</a>

<br><br>

## 🎥 시연 영상

https://github.com/user-attachments/assets/3f205911-76e6-4ee9-96d1-ee07c37417cf

<br>

## ✨ 주요 기능

<p align="center">
  <img src="https://github.com/user-attachments/assets/7b969c07-ec17-49ce-8e25-5099cc47384e" width="19%"/>
  <img src="https://github.com/user-attachments/assets/502f0a53-414d-48a5-a937-8f5c470c939a" width="19%"/>
  <img src="https://github.com/user-attachments/assets/c083f167-c0f3-46e9-883e-b60200922d8d" width="19%"/>
  <img src="https://github.com/user-attachments/assets/e07cbc42-d79a-402f-9c56-b8cccf90aefc" width="19%"/>
  <img src="https://github.com/user-attachments/assets/c3881bb5-c9d4-48dd-a4f1-f86661aecbb6" width="19%"/>
</p>

- **조건 입력**: 참여자마다 가능한 일정, 출발지, 이동 가능 시간, 취향(놀거리 · 먹을거리)을 직접 입력해요
- **지역 · 장소 추천**: 추천 지역 3곳과 지역별 장소 3곳을 평균 · 최장 이동시간, 취향 일치율과 함께 보여줘요
- **날짜 자동 확정 · 장소 투표**: 가장 많이 겹치는 날짜로 자동 확정하고, 장소는 투표로 골라 전원이 투표하면 모임이 확정돼요
- **멤버별 이동시간**: 확정된 모임에서 누가 얼마나 걸리는지, 환승은 몇 번인지 한눈에 확인해요
- **홈 · 알림**: 다가오는 모임과 D-day를 홈에서 보고, 추천 완료나 투표 요청은 알림으로 받아요
- **초대 링크**: 링크로 바로 모임방에 들어올 수 있어요

<br>

## 🏗 시스템 아키텍처

<p align="center">
  <img src="docs/architecture.png" width="100%"/>
</p>

- Android 앱의 요청은 NGINX를 거쳐 EC2의 Docker 컨테이너에서 실행 중인 Spring Boot 서버로 전달돼요
- 서비스 데이터는 Amazon RDS for PostgreSQL에, 프로필 이미지는 S3에 저장하고 CloudFront로 제공해요
- main 브랜치에 머지되면 GitHub Actions가 테스트와 이미지 빌드를 진행하고, ECR · S3 · CodeDeploy를 거쳐 EC2에 자동 배포돼요

<br>

## 🛠 Tech Stack

| 분류 | 기술 |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot, Spring Data JPA, Spring Security |
| Auth | JWT, Kakao Login |
| Database | PostgreSQL (Amazon RDS) |
| Infra | AWS EC2, S3, CloudFront, NGINX, Docker |
| CI/CD | GitHub Actions, Amazon ECR, AWS CodeDeploy |
| Notification | Firebase Cloud Messaging |
| External API | VWorld API, Google Maps Platform, Kakao Maps API |
| Docs | Swagger (springdoc-openapi) |

<br>

## 👥 Backend Team

| <img src="https://github.com/Jun3671.png" width="100"/> | <img src="https://github.com/worudgks98.png" width="100"/> | <img src="https://github.com/eujjong18.png" width="100"/> |
| :---: | :---: | :---: |
| [최준혁](https://github.com/Jun3671) | [한재경](https://github.com/worudgks98) | [이유종](https://github.com/eujjong18) |
| 모임 생성 · 초대<br>조건 입력 · 홈 화면 API<br>FCM 알림 · CI/CD | 카카오 로그인 · 회원가입<br>JWT 인증<br>추천 지역 · 장소 | 투표 · 모임 확정<br>모임 상세 · 생명주기<br>대중교통 경로 안내 |

<br>

## 📚 개발 문서

기능별 구현 원리와 API 명세는 `docs/`에 정리했어요.

| 분야 | 문서 |
| --- | --- |
| 인증 | [카카오 로그인 · 회원가입](docs/kakao-auth-signup.md) · [JWT 인증](docs/jwt-authentication.md) |
| 모임 | [모임 생성 · 초대](docs/모임생성-초대-개발.md) · [메인 홈 API](docs/메인홈-API-개발.md) · [모임 상세](docs/meeting-details.md) · [모임 생명주기 수정](docs/meeting-lifecycle-fix.md) |
| 추천 | [추천 지역](docs/recommended-area.md) · [추천 장소](docs/recommended-place.md) · [대중교통 경로](docs/kakao-transit-route.md) |
| 투표 | [투표](docs/vote.md) · [투표 확정 · 완료 흐름](docs/vote-confirmed-completed-flow.md) |
| 알림 | [알림 기능 구현](docs/알림-기능-구현.md) · [알림 API 명세](docs/알림-API-명세.md) |
| 배포 | [CI/CD 구성](docs/cicd-study.md) |
