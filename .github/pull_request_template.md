## 목적

<!-- 왜 이 변경이 필요한지 2~5문장으로 설명하세요. -->

- Closes #

## 변경 내용

-

## 변경 유형

- [ ] 기능
- [ ] 버그 수정
- [ ] 리팩터링
- [ ] 테스트/문서
- [ ] DB/API Contract
- [ ] 인프라/CI/CD
- [ ] 긴급 수정

## Add-on 영향 및 위험

<!-- 각 항목에 없음/낮음/중간/높음과 근거를 적으세요. -->

| 영역 | 영향도 | 근거 및 호환성 대책 |
| --- | --- | --- |
| 기존 사용자 흐름/핵심 기능 |  |  |
| API/Event/외부 연동 |  |  |
| DB/데이터/개인정보 |  |  |
| 인증/인가/보안 |  |  |
| 성능/용량/비용 |  |  |
| 배포/설정/Rollback |  |  |
| 다른 모듈·팀 |  |  |

- 운영 기준 Branch/Tag/버전:
- Feature Flag 또는 단계적 배포:
- 알려진 위험과 가정:

## 검증 증거

<!-- 실행한 명령, CI 링크, 테스트 시나리오와 결과를 적으세요. -->

- [ ] Build/Type Check
- [ ] Unit/Integration/E2E Test
- [ ] Lint/Format
- [ ] Security/Secret/Dependency Check
- [ ] Migration/API 호환성 확인

```text
실행한 검증:
결과:
실행하지 못한 검증과 이유:
```

## AI Self Review

- [ ] 기존 Architecture와 코드 패턴을 따름
- [ ] 관련 없는 변경과 중복 구현이 없음
- [ ] 예외·권한·경계 조건을 확인함
- [ ] 보안·개인정보·Secret 노출을 확인함
- [ ] 테스트를 추가/수정하고 실행함
- [ ] Debug/미사용/임시 코드를 제거함
- [ ] 문서, Migration, 관찰 가능성을 확인함

## Definition of Done

- [ ] Issue Acceptance Criteria 충족
- [ ] PR이 하나의 목적이며 검토 가능한 크기임
- [ ] 필수 CI 통과
- [ ] 문서/API/DB/ADR 최신화 또는 `N/A` 근거 작성
- [ ] 배포 및 Rollback 방법 확인
- [ ] Blocker와 미해결 결정 없음

## PL/Lead Gate

<!-- 해당하면 체크하고 PL 또는 담당 Lead를 Reviewer로 지정하세요. -->

- [ ] 해당 없음
- [ ] Architecture/서비스 경계
- [ ] DB Schema/Migration/데이터 정책
- [ ] API/Event Contract
- [ ] 인증/인가/보안/개인정보
- [ ] 공통 Library/다중 모듈 영향
- [ ] Infrastructure/CI/CD/운영 설정
- [ ] 새 기술/중요 의존성
- [ ] 대규모 리팩터링/고위험 Add-on 변경
- [ ] 정책 예외/검사 우회

## 배포 및 Rollback

- 배포 순서/환경:
- 배포 후 확인 항목:
- Rollback 또는 비활성화 방법:

## Reviewer 참고사항

<!-- 집중해서 봐야 할 파일, 결정, 생성 코드/대형 Diff를 안내하세요. -->
