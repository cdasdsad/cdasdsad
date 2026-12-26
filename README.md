# 안녕하세요, 최진혁입니다 👋
클라우드 인프라 자동화와 보안에 관심이 있는 응용소프트웨어공학 전공자입니다.

## 🦅 Albatross 팀 프로젝트 (2026.11 ~ 12)
**AWS 기반 클라우드 인프라 구축·운영 자동화를 통한 CCE 취약점 보완**

버튼 몇 번으로 AWS 인프라를 만들고, 장애가 나면 스스로 복구하고,
KISA 기준 보안 설정까지 자동으로 점검·조치하는 관리 콘솔을 만들었습니다.

| 저장소 | 내용 |
|---|---|
| [albatross-mgmt](https://github.com/cdasdsad/albatross-mgmt) | 관리 콘솔 · Terraform · Ansible |
| [CCE-UNIX](https://github.com/cdasdsad/CCE-UNIX) | UNIX 점검·조치 스크립트 |
| [CCE-WEB](https://github.com/cdasdsad/CCE-WEB) | WEB(Nginx) 점검·조치 스크립트 |
| [CCE-DBMS](https://github.com/cdasdsad/CCE-DBMS) | DB(PostgreSQL) 점검·조치 스크립트 |
| [example-fe](https://github.com/cdasdsad/example-fe) | 예시 서비스 프론트엔드 |
| [example-be](https://github.com/cdasdsad/example-be) | 예시 서비스 백엔드 |

### 내가 맡은 부분
- **Terraform으로 AWS 인프라 자동화** (멀티 AZ, ALB, HTTPS 자동 발급, S3 DB 백업)
- **Telegraf 모니터링** 및 CPU·메모리 65% 초과 시 텔레그램 알림
- **DB(PostgreSQL) 점검·조치 스크립트** (KISA 2026 기준)

### 주요 성과
- Terraform으로 AWS 자원 **137개를 약 4분 만에** 구성
- Primary DB 장애 시 **약 3초 만에** 새 리더 승격
- KISA 기준 **99개 항목** 자동 점검·조치·재점검

### 기술 스택
`AWS` `Terraform` `Ansible` `Docker` `PostgreSQL` `Patroni` `Prometheus` `Grafana` `Loki` `Telegraf` `FastAPI` `GitHub Actions`
