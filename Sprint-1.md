# Sprint 1 — 프로젝트 기반 구성 및 스터디 화면 흐름

## Assignments

### 박인찬 — 프론트

- [ ] 프론트 기본 프로젝트 및 스터디 탐색 화면 흐름 구성 [(Front #1)](https://github.com/DKU-RedBeanz/Web-1-Front/issues/1)
- [ ] (선택) 요구사항 기반 데이터·ERD 의견 공유

### 유다현 — 백엔드

- [ ] Spring 공통 프로젝트·MySQL·.env 설정 및 연결 검증 [(Back #1)](https://github.com/DKU-RedBeanz/Web-1-Back/issues/1)
- [ ] 백엔드 팀원 연결 안내·지원 및 결과 확인 [(Back #2)](https://github.com/DKU-RedBeanz/Web-1-Back/issues/2)
- [ ] (선택) 요구사항 기반 ERD 설계 및 의도 공유

### 유관우 — 백엔드

- [ ] 공통 코드로 개인 MySQL 연결 확인 [(Back #2)](https://github.com/DKU-RedBeanz/Web-1-Back/issues/2)
- [ ] Spring Security 인증·인가 초기 설정 [(Back #3)](https://github.com/DKU-RedBeanz/Web-1-Back/issues/3)
- [ ] (선택) 요구사항 기반 ERD 설계 및 의도 공유

## 이번 스프린트

- 마감: **2026-09-24(목)**
- [백엔드 마일스톤](https://github.com/DKU-RedBeanz/Web-1-Back/milestone/1) · [프론트 마일스톤](https://github.com/DKU-RedBeanz/Web-1-Front/milestone/1)
- 상세 작업 방법·제출물·완료 기준은 각 이슈에서 확인합니다.
- 담당자는 확정했으며 실제 GitHub Assignee는 계정 확인 후 지정합니다.

## 작업 배경

- **공통 프로젝트·DB:** 유다현님이 같은 출발점과 `.env` 로딩을 구성하고 본인 DB에서 먼저 검증합니다. 이후 유관우님이 같은 코드로 연결합니다. 로컬 개발·테스트 DB는 개인 로컬 MySQL이며 박인찬님의 DB 연결은 필수가 아닙니다.
- **Security:** 유관우님이 인증·인가 개념을 확인하고 최소 설정과 접근 제어 테스트를 단계별로 진행합니다. 실제 회원가입·DB 로그인·JWT 구현은 후속 범위입니다.
- **프론트:** 박인찬님이 기술을 제안·확정한 뒤 실행 기반과 `조건 입력 → 추천 목록 → 스터디 상세` 흐름을 샘플 데이터로 구성합니다. 실제 추천·AI·백엔드 연동은 하지 않습니다.

Back #1 병합 후 Back #2 연결 재현과 Back #3 구현을 진행합니다. 프론트 샘플 화면과 Security 개념 학습은 먼저 시작할 수 있습니다. 공통 빌드·DB 설정 변경은 유다현님 및 멘토와 조율합니다.

## 전원 선택 — ERD 설계

[요구사항 정의서](https://github.com/DKU-RedBeanz/Web-1-Back/wiki/Requirements)

ERD는 선택 과제입니다. 멘토도 설계안을 준비하며 팀원의 제안을 함께 검토합니다. ERD 설계 후 다음 스프린트에서 CRUD 범위를 확정합니다.

## 진행 방법

모르면 언제든 멘토에게 질문하고 AI로 설명·오류 해결 도움을 받아도 됩니다. 직접 실행한 결과와 주요 설정의 이유를 PR에 남기고 함께 리뷰합니다. 코드 변경 없는 연결 결과는 Back #2에 남기며, 막히거나 지체되면 미리 공유합니다.

[작업 및 리뷰](https://github.com/DKU-RedBeanz/Web-1-Back/wiki/Work-and-Review) · [Process](https://github.com/DKU-RedBeanz/Web-1-Back/wiki/Assignments)
