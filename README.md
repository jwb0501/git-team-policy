# Git/GitHub 팀 운영 정책

AI를 활용하는 개발팀이 GitHub를 단순 코드 저장소가 아니라 **업무·진척·리뷰·품질·배포의 단일 기준점**으로 사용하기 위한 정책 모음입니다.

## 표준 흐름

```text
Issue 생성
  → 담당자 지정 및 Ready
  → 기능 Branch 생성
  → 개발 시작과 함께 Draft PR 생성
  → 의미 단위 Commit / 반복 Push
  → Ready for Review
  → CI 및 AI Self Review
  → Peer Review / 필요한 경우 PL Review
  → Merge
  → Deploy / 검증 / Rollback 판단
```

핵심은 작업 중 PR을 매번 새로 만드는 것이 아니라, **Issue 하나에 Draft PR 하나를 열고 개발하는 동안 계속 업데이트**하는 것입니다. 미완성 코드는 병합하지 않지만, 진행 상황 공유와 백업을 위해 퇴근 전에는 원격 작업 브랜치로 Push합니다.

## 문서 구성

| 문서 | 용도 |
| --- | --- |
| [Git 팀 정책](docs/GIT_POLICY.md) | Issue, Branch, Commit, PR, Review, Merge, Deploy 전체 운영 기준 |
| [AI Agent 정책](docs/GIT_AGENT_POLICY.md) | AI가 개발·검증·Git 작업을 수행할 때 지켜야 할 규칙 |
| [PR 템플릿](.github/pull_request_template.md) | 영향도, 검증 결과, DoD, 배포·롤백 확인 |
| [기능 Issue 템플릿](.github/ISSUE_TEMPLATE/feature.md) | 기능의 목적, 범위, 완료 조건, Add-on 영향도 정의 |
| [버그 Issue 템플릿](.github/ISSUE_TEMPLATE/bug.md) | 재현 절차, 심각도, 회귀 테스트, 배포 위험 정의 |
| [CODEOWNERS](.github/CODEOWNERS) | 기본 리뷰 책임자와 팀별 소유자 설정 안내 |

## 팀 적용 순서

1. `CODEOWNERS`의 임시 소유자를 실제 GitHub 사용자 또는 Team으로 교체합니다.
2. GitHub Projects에 `Backlog`, `Ready`, `In Progress`, `Review`, `Blocked`, `Done` 상태를 만듭니다.
3. `main`을 보호 브랜치로 설정하고 직접 Push와 Force Push를 금지합니다.
4. 병합 전에 PR, 최소 1명 승인, 대화 해결, 필수 CI 통과를 요구합니다.
5. 아키텍처·DB·API 계약·인증/보안·인프라 등 고위험 경로에는 PL 또는 담당 Lead의 CODEOWNERS 승인을 요구합니다.
6. 저장소의 실제 빌드·테스트·Lint·보안 검사 명령을 CI 필수 상태 검사로 등록합니다.

> 이 저장소의 수치 기준은 팀의 시작점입니다. 예외를 조용히 무시하지 말고 PR에 이유와 위험 완화 방안을 기록한 뒤 승인받아 조정합니다.

## 최소 운영 원칙

- Issue 없는 작업은 긴급 장애 대응을 제외하고 시작하지 않습니다.
- Branch는 분야가 아니라 Issue/기능 단위로 만듭니다.
- 하나의 PR은 하나의 목적만 다룹니다.
- 작업 시작 초기에 Draft PR을 만들고 상태를 최신으로 유지합니다.
- Commit은 되돌릴 수 있는 의미 단위로 작성하고 Conventional Commits 형식을 사용합니다.
- 퇴근 전에는 작업 브랜치를 Push하되 Secret, 개인정보, 대용량 산출물은 올리지 않습니다.
- 모든 필수 검증과 리뷰가 끝나기 전에는 Ready/Merge로 처리하지 않습니다.
- AI 검증은 사람의 책임과 승인을 대체하지 않습니다.
- 운영 기준 코드, 영향 범위, Rollback 방법을 모르는 Add-on 변경은 먼저 조사하고 기록합니다.
