# 안녕하세요, 임지현입니다 👋

Java 기반 백엔드와 클라우드 네이티브 환경을 공부하며, 데이터가 서비스에서 수집·처리·활용되는 흐름을 구현하고 있습니다.

가천대학교 IT 창업 동아리 **Leets 8기 백엔드 파트**에서 활동하고 있습니다. *(2026.09 – 현재)*

[![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)](https://www.java.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/ji-hyeon-im)

## 🚀 주요 프로젝트

### [Java & Kubernetes 기반 CloudTrail 로그 ETL 파이프라인](https://github.com/ji-hyeon-im/cloudtrail-etl-pipeline)

**2026.05 – 2026.06 · 7주 · 개인 프로젝트**

카카오클라우드 Object Storage의 CloudTrail 로그를 집계해 MySQL 데이터 마트에 적재하고, Kubernetes 배치와 Superset 대시보드로 운영 흐름을 구성했습니다.

| 흐름 | 구성 |
|---|---|
| 데이터 처리 | Object Storage → Java ETL (CronJob / Job) → MySQL → Apache Superset |
| 실행 로그 보존 | 배치 로그 → Object Storage 별도 적재 |

- Gzip 로그를 디스크에 저장하지 않고 스트리밍으로 파싱한 뒤, 집계 결과를 MySQL에 Bulk Insert
- 날짜별 데이터를 단일 트랜잭션으로 교체해 재실행 멱등성과 실패 시 롤백을 고려
- 공통 MetricTask 인터페이스로 호출 빈도, 트래픽, DAU 등 5개 지표를 확장 가능하게 구현
- CronJob과 백필용 Job을 구성하고 ConfigMap·Secret으로 설정과 인증 정보를 분리
- 약 470만 건 로그로 Overview·Monthly·Daily 대시보드를 구성하고, 조회 조건에 맞는 인덱스를 추가해 타임아웃에 대응

**기술:** Java 25 · Gradle 9.3 · JUnit 5 · MySQL (JDBC) · Docker · Kubernetes · Apache Superset

## 🧭 현장실습

### 카카오엔터프라이즈 클라우드부문 PaaS개발실 데이터플랫폼개발팀
**2026.03.03 – 2026.06.30**

- Docker·Kubernetes 스터디에서 클라우드 네이티브 구조와 컨테이너화 학습
- 미니 뱅크 프로젝트에서 Git Branch·Pull Request·Issue 기반 협업 실습
- 팀 내 Claude Code 스터디에서 매주 활용법을 학습하고 발표
- DDD·디자인 패턴·테스트 기술 세미나 참여 및 Java 자료구조 구현 과제 수행
- KakaoCloud Engine for Kubernetes(KEP) 기반 관리형 서비스 가이드와 인프라 운영 실습

## 🎓 자격증

- AWS Certified Cloud Practitioner
- AWS Certified Solutions Architect – Associate
- Practitioner KakaoCloud Essentials

## 🤝 활동

### 가천대학교 IT 창업 동아리 Leets 8기 백엔드 파트
**2026.09 – 현재**

백엔드 파트 활동 중입니다. 프로젝트와 담당 역할은 구체화되는 대로 업데이트하겠습니다.

---

[GitHub 프로필](https://github.com/ji-hyeon-im) · [CloudTrail ETL 저장소](https://github.com/ji-hyeon-im/cloudtrail-etl-pipeline)
