# Git/GitHub 팀 운영 정책

## 1. 목적과 적용 범위

이 문서는 사람과 AI Agent가 함께 개발하는 팀의 표준 업무 흐름을 정의합니다. 모든 기능, 버그, 리팩터링, 문서, 인프라 변경에 적용하며, 특히 **완료된 기존 시스템 위에 Add-on을 개발할 때 기존 운영 안정성과 호환성을 우선**합니다.

GitHub의 각 요소는 다음 역할을 가집니다.

| 요소 | 역할 |
| --- | --- |
| Issue | 해야 할 일, 범위, 완료 조건, 의사결정의 기준 |
| Project | 일정과 현재 상태의 단일 현황판 |
| Branch | 격리된 개발 공간 |
| Commit | 어떻게 변경했는지 보여 주는 의미 단위 기록 |
| Pull Request | 왜 변경하는지 설명하고 검증·리뷰하는 공간 |
| CI | 반복 가능한 자동 품질 검사 |
| `main` | 언제든 배포 가능한 공식 코드 |
| Release/Tag | 실제 배포 버전의 추적점 |

## 2. 역할과 책임

### 작업 담당자

- Issue의 범위와 완료 조건을 확인하고 Branch와 Draft PR을 연결합니다.
- 진행 상황, 결정, Blocker, 검증 결과를 PR에 최신 상태로 남깁니다.
- 의미 단위 Commit과 안전한 Push를 수행합니다.
- Ready for Review 전에 Definition of Done과 AI Self Review를 완료합니다.
- 리뷰 의견을 처리하고 배포·Rollback 정보가 필요한 변경에 이를 기록합니다.

### Peer Reviewer

- 요구사항 충족, 코드 정확성, 테스트, 유지보수성, 보안, 회귀 위험을 검토합니다.
- 사람과 AI가 만든 코드를 같은 기준으로 검토합니다.
- 단순 선호는 제안으로, 오류·위험·정책 위반은 필수 수정으로 구분합니다.

### PL(Project Lead)

- 우선순위, 범위, 아키텍처 원칙, 운영 위험, 팀 간 의존성을 관리합니다.
- 모든 PR의 상세 코드 리뷰어가 아니라 **시스템 변경의 Gatekeeper** 역할을 합니다.
- Blocker와 의사결정 요청을 해결하고 예외 승인 근거를 기록합니다.
- 아래 PL 승인 대상의 Merge 가능 여부를 최종 판단합니다.

### 배포 책임자

- 승인된 버전, 배포 환경, Migration 순서, 관찰 항목, Rollback 절차를 확인합니다.
- 배포 결과와 장애·Rollback 여부를 Release 또는 연결된 Issue/PR에 기록합니다.

## 3. 표준 작업 흐름

### 3.1 Issue 생성

코드 변경 전에 Issue를 만들고 다음을 명확히 합니다.

- 배경과 해결할 문제
- 포함 범위와 제외 범위
- 검증 가능한 완료 조건(Acceptance Criteria)
- 담당자, 우선순위, 목표 일정, 의존성
- Add-on이 기존 시스템에 미치는 영향과 위험
- 예상 테스트, 배포, Migration, Rollback 방식

요구사항이 불명확하거나 영향 범위를 판단할 수 없으면 구현부터 시작하지 말고 `Blocked` 또는 추가 분석 작업으로 전환합니다. 긴급 장애 수정은 Issue를 즉시 만들 수 없는 경우 대응 후 당일 안에 기록을 보완합니다.

### 3.2 Project 상태

| 상태 | 진입 조건 | 종료 조건 |
| --- | --- | --- |
| `Backlog` | 후보 업무가 등록됨 | 우선순위와 범위를 합의함 |
| `Ready` | 완료 조건, 의존성, 담당 가능 여부가 확인됨 | 담당자가 작업을 시작함 |
| `In Progress` | Branch를 만들고 구현을 시작함 | 리뷰 요청 또는 Block 발생 |
| `Review` | PR을 Ready for Review로 전환함 | Merge, 수정 요청 또는 Block 발생 |
| `Blocked` | 결정·권한·외부 의존성 때문에 진행할 수 없음 | Blocker가 해소되어 이전 진행 상태로 복귀함 |
| `Done` | Merge되고 필요한 배포/후속 기록이 완료됨 | 종료 상태 |

- 상태는 실제 작업 상태와 같은 날 안에 맞춥니다.
- Draft PR은 보통 `In Progress`, Ready for Review는 `Review`에 대응합니다.
- 배포를 별도 관리해야 하는 팀은 `Ready to Deploy`, `Deployed`를 추가할 수 있으나 `Done`의 의미를 팀 전체에서 하나로 통일합니다.

### 3.3 Branch 생성

기준 Branch는 저장소가 정한 통합 Branch입니다. 기본은 `main`이며, 팀이 `develop`을 사용한다면 기능 Branch의 기준과 병합 대상을 저장소 설정에 명시합니다.

```text
<type>/<issue-number>-<short-description>
```

예시:

```text
feature/142-student-consultation
fix/219-payment-validation
refactor/305-user-service
docs/88-deployment-guide
hotfix/417-login-outage
```

- 분야별 장기 Branch(`frontend`, `backend`, `ai`)는 만들지 않습니다.
- 한 Branch는 하나의 Issue 또는 하나의 명확한 목적을 가집니다.
- `main`/`develop` 직접 Push, 공유 Branch Force Push, 승인 없는 History Rewrite를 금지합니다.

### 3.4 Draft PR 생성과 개발

구현을 시작한 직후 첫 Push를 하고 Draft PR을 만듭니다. PR은 완성 결과만 제출하는 문서가 아니라 진행 중인 변경, 판단, 검증을 공유하는 작업 공간입니다.

- Issue 하나에는 원칙적으로 PR 하나를 유지합니다.
- PR 본문에 `Closes #<issue>` 또는 조직 표준 연결 문구를 사용합니다.
- 진행 중인 항목, 남은 작업, 알려진 실패, 필요한 결정을 수시로 갱신합니다.
- Commit과 Push를 반복하면 같은 Draft PR이 자동으로 업데이트됩니다. 매번 새 PR을 만들지 않습니다.

#### 퇴근 전 Push

- 작업일 종료 전 로컬 변경을 정리해 작업 Branch로 Push합니다.
- 완료되지 않은 기능은 Draft 상태를 유지하고, 동작하지 않는 부분이나 미실행 검사를 PR에 기록합니다.
- Secret, 토큰, 개인정보, 운영 데이터, 대용량 Build 산출물은 Push하지 않습니다.
- Push 자체가 위험하거나 부분 변경이 다른 사람을 오도할 수 있으면 안전한 중간 Commit을 만들고 PR에 상태를 명시합니다.
- 미완성 코드를 공식 Branch에 Merge하지 않습니다.

### 3.5 Ready for Review

다음 조건을 모두 만족할 때만 Draft를 Ready for Review로 바꿉니다.

- Issue의 완료 조건을 충족했습니다.
- PR 본문과 영향도 정보가 최신입니다.
- 자체 검토와 관련 테스트를 수행했습니다.
- 필수 CI가 통과했거나, 실행 불가 사유와 대체 검증이 승인되었습니다.
- 문서, Migration, 설정, 관찰 가능성, Rollback 정보가 필요한 만큼 반영되었습니다.
- 알려진 Blocker가 없습니다.

### 3.6 CI 및 AI 검증

변경 범위에 맞는 검사를 자동화합니다.

- Build 및 정적 타입 검사
- Unit/Integration/E2E Test
- Lint 및 Format 검사
- 의존성·Secret·취약점 등 Security 검사
- Migration 및 API Contract 호환성 검사
- AI 기반 Diff Review: 아키텍처 위반, 중복 구현, 예외 처리, 보안, 누락 테스트, 미사용 코드 탐색

AI Review의 결과는 근거 있는 수정 제안 또는 위험 신호로 취급합니다. 오탐 여부는 담당자와 Reviewer가 확인하며, **AI의 통과 표시는 CI와 사람의 승인을 대신하지 않습니다.**

### 3.7 사람 리뷰와 PL Gate

모든 PR은 최소 1명의 Peer Review를 받습니다. 작성자는 자신의 PR을 최종 승인할 수 없습니다.

다음 변경은 Peer Review에 더해 PL 또는 지정 Lead의 승인이 필요합니다.

- 시스템 아키텍처 또는 서비스 경계 변경
- DB Schema, 데이터 Migration, 보존·삭제 정책 변경
- 공개/내부 API Contract 또는 이벤트 Schema의 호환성 변경
- 인증, 인가, 개인정보, 암호화, Secret, 보안 정책 변경
- 공통 Library, 공통 UI, 공유 Contract 등 다수 모듈에 영향을 주는 변경
- CI/CD, Infrastructure, 운영 설정, 배포·Rollback 방식 변경
- 새로운 언어·Framework·외부 서비스·중요 의존성 도입
- 대규모 리팩터링, 성능 특성 변경, 운영 위험이 높은 수정
- Add-on이 기존 핵심 기능 또는 외부 연동을 변경하는 경우
- 정책 예외 또는 필수 검사 우회

일반 CRUD, 제한된 UI 수정, 단순 버그, 테스트·문서 보강처럼 영향이 국소적인 변경은 CODEOWNERS 기준 Peer Review로 처리할 수 있습니다.

### 3.8 Merge

- 필수 CI 성공, 필수 승인, 미해결 대화 0건, 최신 기준 Branch 반영을 확인합니다.
- 저장소의 기본 전략은 `Squash and merge`를 권장하며, Squash 제목도 Conventional Commits 형식을 따릅니다.
- 독립적 의미와 History 보존이 필요한 Commit 묶음은 팀 합의하에 Rebase/Merge 전략을 사용합니다.
- Merge 후 연결된 Issue와 Project 상태가 자동 또는 수동으로 정확히 갱신되었는지 확인합니다.
- 사용이 끝난 기능 Branch는 삭제합니다.

### 3.9 Deploy와 운영 확인

- 배포 대상 Commit/Tag와 승인된 PR을 연결합니다.
- 환경별 설정, Secret, DB Migration 순서, 하위 호환성, Feature Flag, Rollback 절차를 확인합니다.
- 배포 후 Smoke Test, 핵심 지표, 로그, 오류율을 확인합니다.
- 문제가 발생하면 사전에 정한 기준에 따라 Rollback 또는 Feature Flag 비활성화를 수행하고 Incident/Bug Issue를 남깁니다.
- Merge 완료와 운영 배포 완료를 혼동하지 않습니다. 수동 배포라면 Project 또는 Release에서 배포 대기 상태를 추적합니다.

## 4. Commit 정책

Commit은 작고 되돌릴 수 있는 의미 단위로 만들며, Build가 가능한 상태를 지향합니다.

```text
<type>(optional-scope): <summary>
```

주요 Type:

| Type | 용도 |
| --- | --- |
| `feat` | 사용자에게 보이는 기능 추가 |
| `fix` | 결함 수정 |
| `refactor` | 동작 변경 없는 구조 개선 |
| `test` | 테스트 추가·수정 |
| `docs` | 문서 변경 |
| `perf` | 성능 개선 |
| `build` | Build 또는 의존성 변경 |
| `ci` | CI/CD 설정 변경 |
| `chore` | 그 밖의 유지보수 |
| `revert` | 이전 변경 되돌리기 |

예시:

```text
feat(consultation): add paginated history API
test(consultation): cover unauthorized access
fix(auth): reject expired refresh tokens
docs: document production rollback steps
```

- 제목은 명령형으로 간결하게 작성하고 마침표를 생략합니다.
- 관련 없는 변경을 한 Commit에 섞지 않습니다.
- `WIP`, `수정`, `테스트`처럼 의도를 알 수 없는 제목을 최종 History에 남기지 않습니다.
- 호환성을 깨는 변경은 `!` 또는 본문의 `BREAKING CHANGE:`로 표시하고 PL 승인을 받습니다.
- Issue 번호는 필요하면 본문 또는 Footer에 기록합니다.

## 5. 작은 PR 정책

검토 가능한 크기를 품질 기준으로 사용합니다.

- 하나의 PR은 하나의 목적과 하나의 주된 Issue만 다룹니다.
- 권장 크기는 **변경 파일 20개 이하, 수작업 변경 500줄 이하**입니다.
- 1,000줄 이상 변경은 원칙적으로 설계, Contract, 기능, 테스트, Migration 등의 순서로 분리합니다.
- 생성 코드, Lockfile, Snapshot, Migration 데이터 때문에 커진 경우 해당 영역을 구분하고 Reviewer가 볼 핵심 부분을 설명합니다.
- Architecture 변경과 대규모 기능 구현은 가능한 한 별도 PR로 나눕니다.
- 분리할 수 없는 예외는 PR에 이유, 리뷰 방법, Rollback 전략을 적고 PL 또는 Lead 승인을 받습니다.

라인 수는 목표가 아니라 경고 신호입니다. 무리한 분할로 원자성이 깨지거나 배포 불가능한 상태가 생기면 더 안전한 단위를 선택합니다.

## 6. Definition of Done

다음 항목이 필요한 범위에서 충족되어야 `Done`입니다.

- [ ] Issue의 Acceptance Criteria 충족
- [ ] Build, Test, Lint, Security 등 필수 CI 통과
- [ ] 정상·오류·권한·경계 조건 테스트 반영
- [ ] AI Self Review 수행 및 유효한 지적 처리
- [ ] Peer Review 완료, 해당 시 PL/Lead 승인 완료
- [ ] API, DB, 사용자/운영 문서와 ADR 최신화
- [ ] DB 변경은 Migration과 복구/전진 전략 준비
- [ ] 로그, Metric, Trace 등 운영 관찰 수단 확인
- [ ] 보안, 성능, 개인정보, 하위 호환성 영향 검토
- [ ] 배포와 Rollback 방법 확인
- [ ] Merge 후 Issue/Project/Release 상태 갱신
- [ ] 필요한 환경에 배포하고 Smoke Test 완료

해당하지 않는 항목은 단순 체크하지 말고 `N/A`와 짧은 이유를 PR에 남깁니다.

## 7. Blocked 및 Escalation 정책

다음 중 하나면 작업을 숨긴 채 우회하지 말고 `Blocked`로 표시합니다.

- 요구사항 또는 Acceptance Criteria가 충돌함
- 아키텍처·데이터·API·보안 결정이 필요함
- 권한, 환경, 외부 시스템, 다른 팀의 작업이 필요함
- 운영 기준 코드나 영향 범위를 신뢰할 수 있게 확인할 수 없음
- 예상 일정에 영향을 주거나 같은 문제로 2시간 이상 의미 있는 진전이 없음

Issue/PR에 다음을 기록합니다.

```text
Blocker:
Impact:
What was tried:
Decision or help needed:
Owner / requested reviewer:
Needed by:
```

- 담당자는 즉시 상태를 `Blocked`로 바꾸고 관련자와 PL을 태그합니다.
- PL은 담당자·결정 시한·우회 가능성을 정하고 우선순위를 조정합니다.
- 운영 장애, 데이터 손상 가능성, Secret 노출, 인증 우회 등 중대한 위험은 시간 기준 없이 즉시 중단·보고합니다.
- Blocker가 해소되면 해결 근거와 결정을 남기고 이전 상태로 되돌립니다.

## 8. Add-on 프로젝트 영향 및 위험 정책

완료된 기존 시스템 위에 기능을 추가할 때는 구현보다 먼저 **현재 운영 기준점**을 확정합니다.

### 필수 사전 확인

- 운영 Repository, Branch, Tag와 실제 배포 버전이 일치하는가
- 열린 PR, 미병합 Branch, Known Issue, 수정 금지 또는 고위험 영역이 있는가
- 현재 Architecture와 문서가 실제 코드와 일치하는가
- Add-on이 사용하는 DB, API, 인증/인가, 공통 Library, 외부 시스템은 무엇인가
- CI/CD, 환경별 설정, Migration, 배포, Rollback 방식은 무엇인가
- 기존 시스템 담당자와 운영·DB·인프라 의사결정자는 누구인가

### PR 영향도 분류

각 PR은 다음을 `없음`, `낮음`, `중간`, `높음`으로 평가하고 근거를 적습니다.

- 기존 사용자 흐름과 핵심 기능
- API/Event Contract 및 외부 연동
- DB Schema, 데이터 정합성, 개인정보
- 인증/인가와 보안 경계
- 성능, 용량, 동시성, 비용
- 배포 순서, 환경 설정, Rollback
- Frontend/Backend/AI/Data/Infra 등 다른 구성요소

### 변경 원칙

- 기존 API와 데이터는 기본적으로 하위 호환성을 유지합니다.
- 기존 핵심 코드를 직접 수정하기 전에 확장점, Adapter, Feature Flag, 별도 Schema/모듈을 검토합니다.
- DB 변경은 백업, Migration, 기존 버전과의 동시 운영, Rollback 가능성을 검토합니다.
- 운영 위험이 높은 영역은 작은 선행 PR, Contract Test, 단계적 배포로 위험을 낮춥니다.
- 확인되지 않은 가정을 코드로 고정하지 말고 Issue, ADR, Impact Map, Risk Map에 결정 근거를 남깁니다.

## 9. 권장 GitHub 저장소 설정

`main` 보호 규칙에 다음을 권장합니다.

- Pull Request를 통한 변경만 허용
- 최소 1명 승인과 CODEOWNERS 승인 요구
- 새 Commit이 Push되면 오래된 승인 무효화
- 필수 CI 상태 검사 성공 요구
- 모든 리뷰 대화 해결 요구
- Branch 최신 상태 요구(팀의 Merge Queue 사용 방식에 맞춤)
- Force Push와 Branch 삭제 금지
- 관리자 우회도 긴급 절차 외에는 제한

긴급 우회가 필요하면 사유, 승인자, 변경 내용, 사후 검증을 Issue에 남기고 정상 PR 절차로 후속 정리합니다.
