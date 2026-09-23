> 1팀 서비스 방향을 반영한 구성안입니다. 패키지와 API의 세부 설계는 회의 후 확정합니다.

# 서버 아키텍처 및 프로젝트 구성

이 문서는 **후속 설계를 위한 구성안**입니다. 아래 전체 구조 구현은 Sprint 1 필수 과제가 아닙니다. 확정 기술은 Java 21·Spring Boot 4.1.1·개인 로컬 MySQL이며 원본 서비스의 버전을 그대로 복사하지 않습니다.

## 참고 구조

[Peakle 백엔드](https://github.com/Peakle-Shuttle/Peakle-Shuttle-Web-Back/tree/main/src/main/java/com/peakle/shuttle)의 도메인 중심 구성과 공통 설정 분리 방식을 참고합니다. 결제·외부 알림·운영 인프라 등은 현재 프로젝트 범위에 포함하지 않습니다.

```text
com.redbeanz.backend
├── BackendApplication
├── core          # 공통 설정·예외 처리 등
├── global        # 여러 도메인이 공유하는 타입 등
└── 도메인 패키지  # 내부에 controller/service/repository/entity/dto 등
```

회원·학습·스터디·참여·스터디 소통이 설계 대상 영역입니다. 실제 패키지명, 관계, Entity 구조는 ERD 회의 후 확정합니다.

## 계층별 책임

| 계층·타입 | 책임 |
|---|---|
| Controller | HTTP 요청 입력과 응답 전달 |
| Service | 업무 규칙, 필요한 트랜잭션 범위 |
| Repository | DB 접근 |
| Entity | 저장 데이터와 관계 표현 |
| DTO | 요청·응답 데이터 표현 |

기능 구현 시 기본 흐름은 Controller → Service → Repository이며, 응답은 DTO로 표현하는 방향을 사용합니다. Sprint 1 연결 확인을 위해 불필요한 Entity·도메인 API를 만들지 않습니다.

## 변경 조율과 향후 역할

| 담당 | 역할 |
|---|---|
| 박인찬 | 프론트 기본 프로젝트·핵심 사용자 흐름 화면 |
| 유다현 | Spring 공통 프로젝트·MySQL·.env 설정, 백엔드 연결 지원 |
| 유관우 | Spring Security 인증·인가 초기 설정, 개인 MySQL 연결 확인 |
| 멘토 | 요구사항·범위 조율, 이슈 배정, 코드 리뷰·승인 |

유다현님이 빌드·공통 DB 설정·실행 문서를, 유관우님이 Security 초기 설정을 맡습니다. CRUD 도메인 분담과 인프라 담당은 추후 결정합니다. 박인찬님의 프론트 작업과 필요한 API 계약은 함께 조율합니다.

공통 설정 변경은 이슈·PR에 다른 담당자에게 미치는 영향을 적습니다. 회원 Entity, Security 설정, 공통 예외 구조를 각자 중복 구현하지 않고 담당자를 먼저 정합니다.

## 후속 합의 항목

- [ ] 도메인별 패키지·담당자와 공통 코드 위치
- [ ] API 경로·메서드·요청/응답 형식
- [ ] ID 타입·날짜/시간 표현·오류 형식
- [ ] 인증 방식·역할·API별 접근 권한
- [ ] 인증 사용자 정보를 CRUD에서 전달받는 방법
- [ ] 테스트 구성 및 스키마 변경 방식

현재 JWT·세션·소셜 로그인 방식이나 API 계약을 확정하지 않았습니다. 기존 참고 코드의 선택을 자동 채택하지 않습니다.

[ERD·RDS 회의 준비](https://github.com/DKU-RedBeanz/Web-1-Back/wiki/ERD-and-RDS) · [TO-DO](https://github.com/DKU-RedBeanz/Web-1-Back/wiki/TODO)

---

[Home — 시작하기](https://github.com/DKU-RedBeanz/Web-1-Back/wiki/Home)

## 외부 AI API 연동 구성안

프론트 → 백엔드 학습 기능 → 외부 AI API 흐름을 제안합니다. 제공사 호출은 별도 클라이언트 영역으로 분리하고, 비밀키는 프론트에 포함하지 않습니다. 제공사·모델·비용 한도·오류/대기 처리와 학습 기록 저장 여부는 추후 결정합니다. 이번 스프린트에는 실제 연동을 구현하지 않습니다.
