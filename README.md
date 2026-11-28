# 안녕하세요, 임지현입니다 👋

Java와 Spring Boot 기반 백엔드 개발을 공부하고 있습니다. 카카오엔터프라이즈 현장실습에서 Kubernetes 배치로 CloudTrail 로그 ETL 파이프라인을 구현했고, 현재 가천대학교 IT 창업 동아리 Leets 8기 백엔드 파트에서 활동하고 있습니다.

## 🔎 Main tools

**Backend**  
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white) ![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?logo=junit5&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

**Cloud & Data**  
![KakaoCloud](https://img.shields.io/badge/KakaoCloud-FFCD00?logo=kakao&logoColor=black) ![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Apache Superset](https://img.shields.io/badge/Apache_Superset-20A6C9?logo=apachesuperset&logoColor=white) ![Minikube](https://img.shields.io/badge/Minikube-326CE5?logo=kubernetes&logoColor=white) ![kubectl](https://img.shields.io/badge/kubectl-326CE5?logo=kubernetes&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

**Tools**  
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white) ![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?logo=intellijidea&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0052CC?logo=jira&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white)

## ✏️ I'm currently learning..

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

## 🚀 주요 프로젝트

### [Java & Kubernetes 기반 CloudTrail 로그 ETL 파이프라인](https://github.com/ji-hyeon-im/cloudtrail-etl-pipeline)

**2026.05 – 2026.06 · 7주 · 개인 프로젝트**

카카오클라우드 Object Storage의 CloudTrail 로그를 집계해 MySQL 데이터 마트에 적재하고, Kubernetes 배치와 Superset 대시보드로 운영 흐름을 구성했습니다.

- Gzip 로그를 디스크에 저장하지 않고 스트리밍 파싱하고, 집계 결과를 MySQL에 Bulk Insert
- 날짜별 데이터를 트랜잭션으로 교체해 재실행 멱등성과 실패 시 롤백 고려
- MetricTask 인터페이스로 호출 빈도, 트래픽, DAU 등 5개 지표 확장 가능하게 구현
- CronJob과 백필용 Job, ConfigMap·Secret을 구성해 배치 실행 및 설정·인증 정보 분리
- 약 470만 건 로그로 Overview·Monthly·Daily 대시보드 구성, 인덱스 추가로 조회 타임아웃 대응

**기술:** Java 25 · Gradle 9.3 · JUnit 5 · MySQL (JDBC) · Docker · Kubernetes · Apache Superset

## 🤝 활동 및 경험

### 카카오엔터프라이즈 현장실습 · 클라우드부문 PaaS개발실 데이터플랫폼개발팀
**2026.03.03 – 2026.06.30**

- Docker·Kubernetes 스터디를 통한 클라우드 네이티브 구조와 컨테이너화 학습
- 미니 뱅크 프로젝트에서 Git Branch·Pull Request·Issue 기반 협업 실습
- 팀 내 Claude Code 스터디에서 매주 활용법 학습 및 발표
- DDD·디자인 패턴·테스트 기술 세미나 참여, Java 자료구조 구현 과제 수행
- KakaoCloud Engine for Kubernetes(KEP) 관리형 서비스 가이드 및 인프라 운영 실습

### 가천대학교 IT 창업 동아리 Leets 8기 백엔드 파트
**2026.09 – 현재**

백엔드 파트 활동 중입니다. 프로젝트와 담당 역할은 구체화되는 대로 업데이트하겠습니다.

## 🎓 자격증

- AWS Certified Cloud Practitioner
- AWS Certified Solutions Architect – Associate
- Practitioner KakaoCloud Essentials

---

[GitHub 프로필](https://github.com/ji-hyeon-im) · [CloudTrail ETL 저장소](https://github.com/ji-hyeon-im/cloudtrail-etl-pipeline)
