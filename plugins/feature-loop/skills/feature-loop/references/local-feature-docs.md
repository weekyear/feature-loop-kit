# 로컬 피처 문서 규칙 (Local Feature Docs Convention)

기능 개발의 PRD·슬라이스 이슈·진행 상태를 **GitHub 이슈 대신 레포 로컬 markdown**으로 관리하는 정본 규칙.
`feature-loop`, `to-spec`, `to-tickets`가 이 한 문서를 공유한다. 외부 버그 리포트 트리아지(`triage`)는
별개 표면이며 이 규칙의 대상이 아니다.

## 왜 로컬인가

- 이슈 본문·상태·코멘트가 코드와 같은 레포에 살면 worker(격리 서브에이전트)가 파일로 직접 읽을 수
  있고, 변경 이력이 git에 남으며, 오프라인/사설 환경 제약이 없다.
- PRD→이슈→구현 산출물이 한 디렉토리 계보로 남아 기능 단위 아카이브가 된다.

## 워크스페이스 레이아웃

```
docs/ai-dev/<feature-slug>/
├── prd.md                    # PRD 정본 (full 트랙, 구 gh parent 이슈의 대체)
├── lite-plan.md              # lite 트랙의 계획 문서 (prd.md 대신, 루프 작업물)
├── design.md                 # 선택 — 설계 문서
├── issues/
│   ├── README.md             # 이슈 인덱스(대시보드)
│   └── NNN-<kebab-title>.md  # 슬라이스 이슈, 001부터
├── loop-state.md             # feature-loop 배선/설정 캐시
├── handoff.md                # 상류→하류 부트스트랩 프롬프트
└── *.md                      # 루프가 만드는 보조 노트
```

- `<feature-slug>`: kebab-case. 도메인 하위로 중첩 가능 (예: `cluster-global/background-palette`).
- ADR은 `docs/adr/`, 글로서리는 `GLOSSARY.md` — 각자의 정본 위치에 두고 여기 중복 저장하지 않는다.

## 커밋 분류 — 영속 문서 vs 루프 작업물

기능이 만드는 문서는 둘로 나뉘고, 커밋 여부는 이 분류 하나로 정한다.

| 분류 | 문서 | 커밋 |
|---|---|---|
| **영속 문서** | `docs/adr/*`, `GLOSSARY.md`, `prd.md`, `design.md` | 커밋한다 — 기능이 끝난 뒤에도 코드의 결정·계약 근거로 남는다 |
| **루프 작업물** | `issues/`, `loop-state.md`, `handoff.md`, `lite-plan.md`, 보조 노트 | 로컬에만 둔다 — 루프의 기억이고 루프가 끝나면 소진된다 |

- **커밋 시점**: 세 지점이 차례로 받친다. 커밋은 모두 사람 승인 뒤에만 한다(worker 의 체크포인트 커밋은 코드만 담고 출하 게이트에서 풀리므로 이 분류와 무관하다).
  1. **핸드오프**(상류 은퇴): 슬라이스 승인 때 함께 승인받아 상류(그릴링·PRD) 산출물을 피처 브랜치에 docs 커밋으로 올린다. 브랜치를 오가는 동안 미커밋 문서가 다른 작업에 섞이거나 유실되는 것을 막는다.
  2. **슬라이스 출하 게이트**: 아직 커밋되지 않은 영속 문서 — REPLAN·리뷰 판정이 고친 ADR·글로서리·PRD, 핸드오프에서 거절된 상류 산출물 — 를 슬라이스 출하 커밋과 **별도의 docs 커밋**으로 올린다.
  3. **DONE**: 통합 브랜치 머지 게이트 보고의 "워크스페이스 잔여"에서 놓친 영속 문서를 다시 확인한다.
- **루프 작업물 예외**: 남는 코드·테스트·ADR·스킬·scripts 가 **경로로** 참조하거나 미결 항목이 남은 문서만 DONE 에서 커밋 후보가 된다. 코드 주석의 이슈 id(예: `FEAT-001`) 언급은 경로 참조가 아니다.
- 커밋하지 않은 루프 작업물은 지우지 않고 로컬에 남긴다(정리는 사람 몫).

## 이슈 파일 스키마

파일명 `NNN-<kebab-title>.md`, 001부터. frontmatter가 **상태의 정본**이다.

```yaml
---
id: <PREFIX>-NNN        # PREFIX는 인덱스 README에서 선언 (예: FEAT). 짧은 대문자
status: ready           # 아래 상태 어휘 7종 중 하나
target: backend         # 선택 — 인덱스의 target 매핑 키. 단일 레포 기능이면 생략
blocked_by:             # 선행 이슈 id 목록. 없으면 생략
  - <PREFIX>-001
roundtrips: 0           # feature-loop 왕복 카운트. 생략 시 0
---
```

본문 섹션 (순서 고정):

```markdown
# <제목>

## Parent
[<기능명> PRD](../prd.md)

## What to build
end-to-end 동작 설명. 파일 경로·코드 스니펫 금지(프로토타입 산출 결정 스니펫만 예외).

## Acceptance criteria
- [ ] 체크박스 목록 — 검증 가능한 기준만

## Blocked by
- [<id>](./NNN-<slug>.md) 링크 목록, 없으면 "None - can start immediately"

## User stories covered            # 선택 — PRD에 user story가 있을 때
<번호 범위>

## Progress log
- <YYYY-MM-DD HH:MM:SS TZ> — 한 줄 사실 기록. append-only

## Comments                        # 선택 — 구조화 코멘트가 생기면 추가
(PLAN-DEFECT, 리뷰 findings 등 gh 이슈 코멘트의 대체. append-only)
```

이슈는 **자체 완결**이어야 한다: worker는 상류 대화를 못 본다. 스펙+수용기준+핵심 ADR 제약이
본문에 인라인돼 있어야 한다.

실측 슬라이스(로컬 E2E·DB 상태 확인)의 What to build에는 결과 문서에 남길 데이터 범위를 적는다.
개인은 가명으로 표시하고 식별자와 측정값은 검증 근거에 필요한 최소 범위만 기록한다.

## 상태 어휘 (7종)

| status | 의미 | 구 gh 라벨 대응 |
|---|---|---|
| `blocked` | 선행 이슈 또는 사람 게이트 미해소 | (Blocked-by) |
| `ready` | 모든 blocker 해소, 시작 가능 | `ready-for-agent` |
| `in_progress` | worker가 구현·전체 테스트·변경 범위 확정·두 축 리뷰 실행 중 | — |
| `in_review` | 의도 파일 체크포인트 커밋 + worker 의 두 축 리뷰 보고 수신, 브레인 판정·재검증·출하 게이트 대기 | `ready-for-human` |
| `needs-info` | PLAN-DEFECT 발생, 상류 재계획 필요 | `needs-info` |
| `done` | 수용기준·검증·Progress log까지 완료 | closed |
| `cancelled` | 사용자 결정으로 수행하지 않음 | `wontfix` |

전이 규칙:

- `blocked → ready`: blocker 전부 `done` (사람 게이트가 조건이면 사람 확인까지)
- `ready → in_progress`: worker dispatch 시점
- `in_progress → in_review`: 구현·전체 테스트·체크포인트 커밋·두 축 리뷰 보고 완료
- `in_progress → ready`: worker 유실 후 recovery가 미완료로 판정. 기존 변경 보존, roundtrips 유지
- `in_review → done`: 두 축 리뷰 판정 통과 + 전체 재검증 + 출하 게이트(사람 승인 또는 autoSliceCommit) 통과 후 출하 커밋
- `in_review → ready`: 코드 결함 반려 (findings를 Comments에 append, roundtrips +1)
- `done → ready`: DONE 피처 딥 패스에서 심각한 코드 결함 발견 (findings를 Comments에 append, roundtrips +1)
- `done → needs-info`: DONE 피처 딥 패스에서 계획 결함 발견 (PLAN-DEFECT를 Comments에 append, roundtrips +1)
- `임의 → needs-info`: PLAN-DEFECT (Comments에 append, roundtrips +1) / REPLAN 후 `ready` 복귀
- `임의 → cancelled`: 사람 결정만

`done`은 코드 작성만 끝난 상태가 아니다 — acceptance criteria 체크, 검증 증거, Progress log가
모두 채워져야 한다.

## 정본 우선순위

**이슈 frontmatter > README 인덱스 > loop-state.md.**
상태 변경 시 frontmatter와 인덱스를 함께 갱신하되, 불일치를 발견하면 frontmatter를 믿고
인덱스를 고친다.

## 인덱스 README.md 스키마

```markdown
# <기능명> — 로컬 이슈 인덱스

> Parent PRD: [prd.md](../prd.md)
> GitHub issue 게시를 대신하는 로컬 진행 추적 문서다.
> 이슈 ID PREFIX: <PREFIX>

## 상태 규칙
(위 상태 어휘 7종 표 — 그대로 복사)

## target 매핑            # 멀티레포/멀티영역 기능일 때만
| target | repo 경로 | 검증 명령 |
|---|---|---|
| backend | /abs/path/backend | scripts/quick-build.sh |
| frontend | /abs/path/frontend | npm run build |

## 진행 현황
| ID | 상태 | 제목 | Blocked by | 대상 |
|---|---|---|---|---|
| [<PREFIX>-001](./001-....md) | `done` | ... | 없음 | backend |

## 진행 원칙
- 가장 작은 번호의 `ready` 이슈부터 진행한다.
- blocker가 `done`이 아니면 하위 이슈를 시작하지 않는다.
- 기존 사용자 변경을 보존하고 관련 없는 파일은 수정하지 않는다.
- 출하 커밋·push는 사용자가 명시적으로 승인할 때만 수행한다(worker의 체크포인트 커밋과 정리는 `feature-loop` 호출로 승인된 것으로 보며 push 하지 않는다).
- 배포 등 외부 부수효과 이슈는 실행 직전 사용자의 명시적 승인을 다시 확인한다.
```

## 멀티레포 기능

- 이슈 frontmatter의 `target` 키를 인덱스(또는 loop-state.md)의 target 매핑 표로 해석해
  작업 repo 절대경로와 검증 명령을 얻는다.
- 이 문서 규칙(트래커)은 언제나 **기능의 홈 레포**(PRD가 있는 레포)에 산다. 다른 레포에서
  작업하더라도 상태 전이·Progress log·Comments는 홈 레포의 이슈 파일에 기록한다.
- 홈이 아닌 레포의 규칙 확인·승인·리뷰·출하 절차는 `multi-repo-target.md` 를 따른다.

## gh 이슈에서의 이관 (참고)

기존 gh 기반 기능을 이 규칙으로 옮길 때: 이슈 본문 → `NNN-*.md`, 라벨 → 상태 어휘 표의 대응
status, 이슈 코멘트 → `## Comments` append, parent 이슈 → `prd.md`. 이관하지 않는 기존 루프는
gh에서 그대로 완주해도 된다.
