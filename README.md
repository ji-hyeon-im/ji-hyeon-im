# 안녕하세요, 임지현입니다 👋

카카오엔터프라이즈 현장실습에서 Java 기반 CloudTrail 로그 ETL 파이프라인을 구현하고 Kubernetes 배치 처리 흐름을 구성했습니다. 
<br>백엔드 애플리케이션 개발부터 클라우드 환경의 배치 실행까지 경험을 넓혀가고 있습니다.

## 👩‍💻 Profile

- 가천대학교 클라우드공학과 재학 (2024.03 – 현재)
- 카카오엔터프라이즈 PaaS실 데이터플랫폼개발팀 현장실습 (2026.03 – 2026.06)
- 가천대학교 IT 창업 동아리 Leets 8기 백엔드 파트 (2026.09 – 현재)

## 🤔 My Activity

### 1. 카카오엔터프라이즈 현장실습 PaaS실 데이터플랫폼개발팀 (2026.03 – 2026.06)

- **주요 기여 및 프로젝트**
  - **팀 기여:** KakaoCloud Engine for Kubernetes(KEP) 가이드의 오류와 모호한 설명을 찾아 팀에 공유하고 개선에 기여
  - **개인 프로젝트:** [CloudTrail 로그 ETL 파이프라인](https://github.com/ji-hyeon-im/cloudtrail-etl-pipeline) 구현

- **협업 및 학습**
  - **애자일 협업:** 주차별 티켓에 따라 실습을 진행하고, 매주 실습 과정과 4Ls·KPT 회고를 공유. Jira 칸반 티켓을 확인하는 팀 데일리·위클리 스크럼에 참여해 진행 상황을 공유
  - **자료구조 멘토링:** Java를 깊이 이해하기 위해 스택·큐·연결 리스트를 의사 코드로 정리하고 직접 구현. 관련 알고리즘 문제를 풀고 멘토에게 설명하며 이해를 점검
  - **PaaS실 Docker·Kubernetes 스터디:** 실습 동기 및 멘토와 가이드에 따라 학습·실습하고, 매주 발표 후 피드백을 받음
  - **데이터플랫폼개발팀 Claude Code 스터디:** 팀 내 개발자·기획자와 매주 활용법을 학습하고 내용을 발표

### 2. 가천대학교 IT 창업 동아리 Leets 8기 백엔드 파트 (2026.09 – 현재)

## 🚀 Featured Projects

### [Java·Kubernetes 기반 CloudTrail 로그 ETL 파이프라인](https://github.com/ji-hyeon-im/cloudtrail-etl-pipeline)

**2026.05 – 2026.06 · 카카오엔터프라이즈 현장실습 개인 프로젝트**

카카오클라우드 Object Storage의 CloudTrail 로그를 집계해 MySQL 데이터 마트에 적재하고, Kubernetes 배치와 Superset 대시보드로 이어지는 처리 흐름을 구현했습니다.

- Gzip 로그를 디스크에 저장하지 않고 스트리밍으로 파싱해 집계 결과를 MySQL에 일괄 적재
- 날짜별 데이터를 트랜잭션으로 교체해 재실행을 고려하고, 실패 시 롤백하도록 구성
- `MetricTask` 인터페이스로 호출 빈도·트래픽·DAU 등 5개 지표를 확장 가능한 구조로 구현
- CronJob과 백필 Job을 구성하고 ConfigMap·Secret으로 설정과 인증 정보를 분리
- 약 470만 건의 로그를 바탕으로 대시보드를 구성하고, 조회 타임아웃에 대응해 인덱스 추가
- 개발 변경 사항을 Pull Request로 공유하고 멘토 리뷰와 피드백을 반영

**기술:** Java 25 · Gradle 9.3 · JUnit 5 · MySQL JDBC · Docker · Kubernetes · Apache Superset

### [FitMe: 옷장 기반 코디 추천 · AI 가상 피팅 서비스](https://github.com/CloudAndEngineer/p-project)

**2026.11 – 2026.12 · 가천대학교 P-실무프로젝트 (3인 팀)** · [서비스](https://p-project-iota.vercel.app) · [내 PR](https://github.com/CloudAndEngineer/p-project/pulls?q=is%3Apr+author%3Aji-hyeon-im)

가진 옷으로 코디를 추천하고 아바타에 입혀 보는 모바일 웹입니다. 기획 · 문서 주 담당으로 참여하면서, 가상 피팅 백엔드 모듈과 추천 속도 개선을 구현했습니다.

- 추천 엔진의 계산 후보와 반복 계산을 줄여, 옷 115벌 기준 추천 시간을 10초에서 0.11초로 단축 ([PR #87](https://github.com/CloudAndEngineer/p-project/pull/87), 로컬 측정)
- 실측 최대 49초 걸린 외부 AI 호출을 PostgreSQL 작업 테이블로 비동기 처리하고, 조건부 `UPDATE`로 상태 조회가 겹치지 않게 구성
- 같은 코디는 저장된 결과를 재사용하고, 사용자별 하루 생성 횟수를 제한
- 사진 기반 체격 추정을 공개 데이터 2,502명으로 시험해, 정확도가 낮고 같은 사람도 사진에 따라 결과가 바뀌는 것을 확인한 뒤 직접 선택 방식으로 전환
- PRD와 팀 협업 규칙을 작성하고 스크럼을 진행. 문서 작성과 구현에 Claude Code를 활용

**기술:** Java 21 · Spring Boot 4.1 · PostgreSQL · Flyway · JUnit · Testcontainers

## 🔎 Main Tools

**Backend**  

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?logo=spring&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?logo=junit5&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

**Cloud & Infrastructure**  

![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white)
![KakaoCloud](https://img.shields.io/badge/KakaoCloud-FFCD00?logo=kakao&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Minikube](https://img.shields.io/badge/Minikube-326CE5?logo=kubernetes&logoColor=white)
![kubectl](https://img.shields.io/badge/kubectl-326CE5?logo=kubernetes&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)


**Data Visualization**  

![Apache Superset](https://img.shields.io/badge/Apache_Superset-20A6C9?logo=apachesuperset&logoColor=white)

**Development**

![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?logo=intellijidea&logoColor=white)

**Collaboration**  

![Jira](https://img.shields.io/badge/Jira-0052CC?logo=jira&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white)


## 🏅 Certificates

- AWS Certified Solutions Architect – Associate · AWS · 2026.08.21
- Practitioner KakaoCloud Essentials · 카카오엔터프라이즈 · 2026.04.24
- AWS Certified Cloud Practitioner - Foundational · AWS · 2025.08.16

## 📫 Contact

- Email: [imj557@naver.com](mailto:imj557@naver.com)
- GitHub: [github.com/ji-hyeon-im](https://github.com/ji-hyeon-im)
- Blog: [Velog](https://velog.io/@ji-hyeon-im/posts)
