# 안녕하세요, 임지현입니다 👋

백엔드와 클라우드를 공부하는 가천대학교 클라우드공학과 학생입니다.<br>
카카오엔터프라이즈 현장실습에서 Java 로그 ETL과 Kubernetes 배치를 구현했고, 팀 프로젝트에서 가상 피팅 백엔드 모듈과 추천 속도 개선을 맡았습니다.

[![Email](https://img.shields.io/badge/Email-03C75A?logo=naver&logoColor=white)](mailto:imj557@naver.com)
[![Velog](https://img.shields.io/badge/Velog-20C997?logo=velog&logoColor=white)](https://velog.io/@ji-hyeon-im/posts)

## 💼 Experience

**카카오엔터프라이즈 PaaS실 데이터플랫폼개발팀 현장실습** · 2026.03 – 2026.06
- 개인 프로젝트로 CloudTrail 로그 ETL 파이프라인을 구현하고 멘토의 PR 리뷰를 반영
- KakaoCloud Kubernetes 가이드를 실습하며 찾은 오류와 모호한 설명을 팀에 공유해 문서 수정에 기여
- 개발자·기획자와 함께한 팀 Claude Code 스터디에서 MCP 종류와 에이전트 팀 구성 방식을 발표
- PaaS실 실습 동기들과 5주간 Docker·Kubernetes를 실습하고, 매주 돌아가며 멘토 앞에서 발표

## 🚀 Featured Projects

### [CloudTrail 로그 ETL 파이프라인](https://github.com/ji-hyeon-im/cloudtrail-etl-pipeline)

현장실습 개인 프로젝트 · 2026.05 – 2026.06 · 소스 비공개, 설계 문서 공개

- Object Storage의 Gzip 로그를 스트리밍으로 파싱해 MySQL에 적재하고, 호출 빈도 · DAU 등 5개 지표를 JDBC와 SQL로 집계
- 날짜별 데이터를 한 트랜잭션으로 교체해, 재실행해도 중복되지 않고 실패하면 롤백
- Kubernetes CronJob과 백필 Job으로 배치를 실행하고, 로그 약 470만 건의 Superset 대시보드에서 생긴 조회 타임아웃에 인덱스 추가로 대응

`Java` `MySQL` `Docker` `Kubernetes` `Superset`

### [FitMe: 옷장 기반 코디 추천 · AI 가상 피팅](https://github.com/CloudAndEngineer/p-project)

3인 팀 프로젝트 · 2026.11 – 2026.12 · [서비스](https://p-project-iota.vercel.app) · [내 PR](https://github.com/CloudAndEngineer/p-project/pulls?q=is%3Apr+author%3Aji-hyeon-im)

- **담당:** 기획 · 문서 주 담당, 가상 피팅 백엔드 모듈과 추천 속도 개선 구현
- 옷이 많으면 자리별 후보를 먼저 추려, 115벌 기준 추천을 10초에서 0.11초로 단축 ([PR #87](https://github.com/CloudAndEngineer/p-project/pull/87), 로컬 측정)
- 최대 49초 걸린 AI 아바타 생성을 요청이 기다리지 않도록, 작업 상태를 PostgreSQL에 저장하고 나중에 결과를 확인
- 문서 작성과 구현에 Claude Code 활용

`Java` `Spring Boot` `PostgreSQL` `Testcontainers`

## 🛠 Skills

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)

## 🎓 Education & Certificates

- 가천대학교 클라우드공학과 재학 (2024.03 – 현재)
- IT 창업 동아리 Leets 8기 백엔드 파트 (2026.09 – 현재)
- AWS Certified Solutions Architect – Associate (2026.08)
- Practitioner KakaoCloud Essentials (2026.04)
- AWS Certified Cloud Practitioner (2025.08)
