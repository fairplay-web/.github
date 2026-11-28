# Fairplay

**팀 프로젝트에서 누가 무엇을 했는지, 그 기여가 어떻게 평가됐는지 확인하는 협업 플랫폼입니다.**

Fairplay는 대학 내 팀 프로젝트의 무임승차 문제에서 출발했습니다. 프로젝트 공간(스페이스)에서 팀과 평가 일정을 함께 관리합니다. 팀원은 작업을 나누고 수행 설명과 결과물을 남깁니다. 관리자는 작업 기록과 동료 평가를 함께 살펴 프로젝트 진행 상황과 개인별 기여도를 확인합니다.

[서비스 미리보기](https://fairplay-fe.vercel.app/preview) · [사용자 가이드](https://fairplay-fe.vercel.app/preview/exhibition) · [프론트엔드](https://github.com/fairplay-web/fairplay-fe) · [백엔드](https://github.com/fairplay-web/fairplay-be)

![작업 보드에서 상태별 작업과 담당자, 마감일을 확인하는 화면](https://raw.githubusercontent.com/fairplay-web/fairplay-fe/main/docs/images/task-board.webp)

## 주요 기능

| 기능 | 할 수 있는 일 |
| --- | --- |
| 스페이스와 팀 | 수업·동아리 등의 프로젝트 공간을 만들고 팀을 구성합니다. 관리자는 팀 구성과 평가 일정을 관리합니다. |
| 작업과 결과물 | 예상 시간과 담당 비율을 정하고, 수행 설명과 결과물을 기록합니다. 보드·목록·타임라인에서 진행 상황을 확인합니다. |
| 협업 기록 | 팀 자료, 회의록, 일정과 공지로 프로젝트에 필요한 정보를 공유합니다. |
| 동료 평가와 리포트 | 중간·최종 동료 평가와 완료 작업량을 반영한 개인 종합점수, 계산 근거와 팀 작업량 분포를 확인합니다. |
| 완료 전 AI 피드백 | 작업 설명과 결과물을 바탕으로 문제·선택적인 개선 제안·확인하지 못한 내용와 연결된 근거를 확인합니다. |
| 팀 자료 검색 | 등록한 자료에 자연어로 질문하고 답변과 인용 원문의 위치를 함께 확인합니다. |

### 기여도는 어떻게 확인하나요?

작업의 예상 투입시간과 담당 비율로 완료 작업량을 계산합니다. 실제로 측정한 근무 시간을 뜻하지 않습니다. 리포트는 완료 작업량에 따른 작업 점수와 중간·최종 동료 평가를 관리자가 정한 공통 비율로 합산합니다.

관리자가 리포트를 공개하면 일반 팀원은 본인의 100점 만점 종합점수·산정 근거와 팀 전체 작업량 분포를 확인합니다. 관리자는 스페이스 내 전체 팀원의 점수와 산정 근거를 확인할 수 있습니다. 다른 팀원의 점수와 동료 평가 상세는 일반 팀원에게 공개하지 않습니다.

AI 피드백은 결과물 보완을 위한 선택 기능이며, 작업 완료의 필수 조건이나 기여 점수 산정 항목으로 사용하지 않습니다.

![개인 종합점수와 평가 비중, 항목별 반영 점수를 확인하는 기여도 리포트](https://raw.githubusercontent.com/fairplay-web/fairplay-fe/main/docs/images/contribution-report.webp)

<details>
<summary>AI 피드백과 팀 자료 검색 화면</summary>

![AI 피드백과 제안에 연결된 팀 자료를 확인하는 화면](https://raw.githubusercontent.com/fairplay-web/fairplay-fe/main/docs/images/ai-review.webp)

![팀 자료 검색의 답변과 인용 원문을 함께 확인하는 화면](https://raw.githubusercontent.com/fairplay-web/fairplay-fe/main/docs/images/materials-search.webp)

</details>

위 화면과 서비스 미리보기는 예시 데이터를 사용합니다. 계정 없이 팀원·리더·관리자 역할을 체험할 수 있으며 실제 서버의 업무 데이터는 변경하지 않습니다.

## 사용 흐름

1. **공간 준비** — 관리자가 스페이스를 만든 뒤 팀 생성 기간과 평가 일정을 설정합니다.
2. **팀 구성** — 참여 코드로 스페이스에 들어와 팀을 만들거나 가입을 신청합니다.
3. **작업 수행** — 팀원이 작업을 나누고 결과물과 수행 설명을 기록한 뒤 완료합니다. 필요하면 AI 피드백과 자료 검색을 활용합니다.
4. **동료 평가** — 중간·최종 평가에서 팀원별 점수와 사유를 작성하고 최종 제출합니다.
5. **리포트 확인** — 평가 마감과 제출 조건을 충족하면 관리자가 전체 팀 리포트를 생성·검토·공개하고, 팀원은 본인의 결과와 계산 근거를 확인합니다.

## 시스템 아키텍처

```mermaid
flowchart TD
    subgraph Backend["Spring Boot 애플리케이션"]
        API["REST API"]
        Workers["AI 검토 · 자료 색인 워커"]
    end
    Web["React 웹 앱"] -->|"세션 쿠키 · CSRF"| API
    Web -->|"로그인 팝업"| Google["Google OAuth"]
    API -->|"인증 코드 교환 · 검증"| Google
    API --> DB[("PostgreSQL · pgvector")]
    API --> Files["비공개 파일 저장소"]
    API -->|"질문 · 검색 · 답변"| Model["OpenAI API"]
    Workers <-->|"요청 · 결과"| DB
    Workers -->|"원본 읽기"| Files
    Workers -->|"검토 · 임베딩"| Model
```

로그인과 업무 권한은 백엔드에서 확인합니다. AI 검토와 자료 색인은 DB에 요청을 접수한 뒤 워커가 처리하고, 자료 검색은 준비된 자료에서 근거를 찾아 답변과 인용 위치를 반환합니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| 프론트엔드 | React 19, React Router 7, Vite 6, CSS, react-markdown |
| 백엔드 | Java 21, Spring Boot 4.1, Spring Security, Spring Session JDBC, Spring Data JPA, Flyway |
| 데이터와 검색 | PostgreSQL, pgvector, Lucene Nori |
| AI와 문서 처리 | Spring AI, OpenAI API, PDFBox, Apache POI |
| 검증 | JUnit, Spring Boot Test, Node.js 테스트 러너, Playwright |
| 배포 | Vercel, AWS EC2·EBS, systemd, GitHub Actions |

## 저장소와 개발 안내

서비스 목적·주요 기능·화면·사용 흐름은 이 조직 페이지에서 공통으로 소개합니다. 각 저장소 README는 해당 구현의 구조, API 연동, 로컬 실행·테스트·배포와 상세 개발 문서를 안내합니다.

| 저장소 | 담당 범위와 문서 |
| --- | --- |
| [fairplay-fe](https://github.com/fairplay-web/fairplay-fe) | 웹 화면, 미리보기와 사용자 가이드. 실행·테스트·배포 및 화면별 연동 안내 |
| [fairplay-be](https://github.com/fairplay-web/fairplay-be) | REST API, 인증·권한, 작업·평가·리포트와 AI 처리. 실행·테스트·운영 및 API·도메인 계약 |
| [.github](https://github.com/fairplay-web/.github) | 프로젝트 공통 소개. 이 페이지는 `profile/README.md`에서 관리합니다. |

서비스의 기술적 문제 해결 과정과 개인별 담당 경험은 별도 포트폴리오에서 다룹니다.

## 팀

| 이름 | GitHub |
| --- | --- |
| isjuny0 | [@isjuny0](https://github.com/isjuny0) |
| 김영진 | [@dudwls0918](https://github.com/dudwls0918) |
| 박선우 | [@sgismine](https://github.com/sgismine) |
