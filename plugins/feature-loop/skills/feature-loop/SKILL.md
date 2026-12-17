---
name: feature-loop
description: 개발 구현의 단일 진입점. 규모를 스스로 판정해 lite(계획 문서 하나 + 승인 1회) 또는 full(grill→prd→issues) 트랙으로 기능을 구현→독립 두 축 리뷰→출하까지 수렴시킨다. 상태는 레포 로컬 문서에 둔다. 인자 <feature-slug>. 명시 호출 전용.
disable-model-invocation: true
---

# Feature Loop Orchestrator

**하나의 기능을 완료까지 굴리는 두뇌(brain) 스킬.** 스킬 자체가 루프인 게 아니라, **상태 머신의 전이 함수**다 — 루프의 기억은 레포 로컬 이슈 문서에 있고, 이 스킬은 매 호출마다 그 위에서 한 스텝을 밟는다. 세션이 죽어도 같은 slug로 다시 호출하면 상태를 재구성해 이어간다.

**인자**: `<feature-slug>` (없으면 작업 내용으로 kebab-case slug 를 지어 알리고 진행한다). 트랙(lite·full)은 §-1 이 정한다 — 규모가 작아도 이 스킬 하나로 들어온다.

이 스킬은 **자체 완결이며 전역(any repo)에서 동작**한다. PRD·이슈·상태는 GitHub 이슈가 아니라 **레포 로컬 markdown**으로 관리한다 — 레이아웃·이슈 스키마·상태 어휘·전이 규칙의 정본은 `references/local-feature-docs.md`(로컬 피처 문서 규칙)이며, 이 스킬을 실행하면 반드시 먼저 읽는다. 레포 특화 값(빌드/테스트 명령·ADR 경로·피처 브랜치·target 매핑)은 하드코딩하지 않고 **런타임에 발견**해 `loop-state.md`에 캐싱한다.

> **플러그인 루트 = `${CLAUDE_PLUGIN_ROOT}`.** 이 문서와 references 의 `<plugin-root>` 는 이 경로다. 하위 스킬은 `<plugin-root>/skills/<name>/SKILL.md` 에 있다. worker·서브에이전트·하위 스킬에 경로를 넘길 때는 `<plugin-root>` 를 이 실제 경로로 풀어 쓴다(플러그인 업데이트 때 바뀌므로 `loop-state.md` 에는 `<plugin-root>` 그대로 둔다).

---

## 불변식 (이 스킬의 계약 — 어길 수 없음)

1. **가치 = A(길 안 잃기) + B(규율 강제). C(자율)는 비목표.** 사람 결정을 없애는 게 목표가 아니다. 없애는 건 "결정 사이의 오버헤드"와 "규율을 대충 넘기려는 유혹"이다. → **모든 게이트는 진짜 판단만, 게이트 사이는 사람 손이 거의 0.**
2. **루프의 기억 = 레포 로컬 이슈 문서, 세션 아님.** 정본은 이슈 파일 frontmatter(`status`) + ADR. 인덱스 README는 대시보드, `loop-state.md`는 사람이 읽는 캐시 — 불일치 시 frontmatter를 믿는다(정본 우선순위: frontmatter > 인덱스 > loop-state).
3. **두뇌는 둘로 쪼갠다.**
   - **상류 세션**(grill→prd→issues, full 트랙): 한 세션·한 모델. lite 트랙은 상류가 계획 문서 하나라 같은 세션에서 하류까지 잇는다(§LITE). 그릴링 대화가 세션 안에 살아있어야 `to-spec`가 종합할 수 있다. PRD+슬라이스가 발행되면 이 세션은 **은퇴**하고 하류 부트스트랩 프롬프트를 남긴다.
   - **하류 루프**(슬라이스별 implement→review): 매 호출이 **거의 무상태**. 연속성은 이슈 파일 + `loop-state.md`에서 온다. 새 세션이어도 무방.
   - **모델은 버전이 아니라 별칭·티어로 지정한다.** 이 스킬도, 이 스킬이 발행하는 문서(`handoff.md`·`loop-state.md`·이슈)도 특정 버전 문자열(`Opus 4.8`·`Codex 5.6`·`claude-fable-5` 류)을 **적지 않는다** — 적는 순간 낡고, 몇 달 뒤 세션이 이미 폐기된 모델을 권장하게 된다. 권장은 언제나 **역할·티어**로 쓴다(예: "브레인 = 최상위 추론 티어의 최신 모델"). 실제 지정이 필요하면 `claude --model <alias>` 의 별칭(`opus`·`fable`·`sonnet`)을 쓴다 — 별칭은 정의상 그 계열의 **최신본**으로 해석되므로 스킬을 고치지 않아도 모델 업데이트를 자동으로 따라간다. worker CLI(`claude`/`codex`)도 버전 고정 없이 각자의 기본 최신 모델로 띄운다. 사람이 특정 모델을 지목했을 때만 그 선택을 `loop-state.md` 의 '마지막 액션'에 사실로 기록하고, 스킬 본문·템플릿에는 옮기지 않는다.
4. **무거운 읽기는 서브에이전트로 밀어 요약만 받는다.** 두뇌는 raw diff / 이슈 전문 / 코드래빗 출력 / **워커 pane 의 터미널 출력**을 **직접 삼키지 않는다**(§STATE, §IMPLEMENT, §REVIEW).
   - **리뷰어는 구현자와 다른 격리 컨텍스트다.** 슬라이스 리뷰는 worker 가 구현 직후 Matt `code-review` 절차로 띄우는 **Standards·Spec 두 fresh 서브에이전트**가 수행한다(worker 와 같은 엔진·모델 티어 — `implementer: claude`면 opus, `codex`면 같은 Codex 모델). worker 자신은 리뷰어가 아니고, 두 보고를 편집·선별하지 않고 원문 그대로 반환할 뿐이며, **판정은 브레인이 한다**. 격리의 근거는 크로스모델이 아니라 **크로스컨텍스트**이며, 동일 에이전트의 self-review는 금지한다(§IMPLEMENT, §REVIEW).
5. **기본 순차·공유 worktree.** 한 번에 슬라이스 1개 = 작업 단위 1개. worker는 부모 세션의 자식 세션으로만 열고 부모와 같은 cwd·피처 브랜치를 사용한다. 같은 worktree에 동시에 쓰는 worker는 둘 수 없다. 병렬 팬아웃과 별도 worktree는 드문 명시적 옵트인이다.
6. **역류는 `PLAN-DEFECT → needs-info` 로만.** 구현/리뷰가 계획 결함을 발견해도 임의 우회 금지(§REPLAN).
7. **이슈는 자체 완결.** worker(pane 세션이든 서브에이전트든, Claude든 Codex든)는 상류 대화를 못 본다. 대신 이슈 **파일**은 레포에 있으니 직접 읽을 수 있다 — 슬라이스 이슈 본문에 스펙+수용기준+핵심 제약(ADR 인라인)이 다 있어야 한다.
8. **증거 > 추측.** 수용기준·리뷰 판정은 실제 빌드/테스트 출력으로.
9. **리뷰는 체크포인트 커밋을 보고, 피처 브랜치에 남는 출하 커밋은 출하 게이트 뒤에만 만든다.** 슬라이스 순서는 `구현 → 전체 테스트 → 의도한 파일만 체크포인트 커밋 → worker 의 두 축 리뷰(리뷰 base..HEAD) → 브레인 판정 → 결함 수정 체크포인트 커밋·수정분 재리뷰 → (코드가 바뀌었으면) 전체 재검증 → 출하 게이트(reset --soft 로 슬라이스를 작업 트리에 되돌려 사람 확인, 또는 autoSliceCommit) → 출하 커밋 1개·tree 해시 대조 → 완료`다. 체크포인트 커밋은 push 하지 않는 로컬 커밋이고 출하 게이트에서 풀린다(§REVIEW 출하 절차). 슬라이스 단위로는 push·PR 을 만들지 않는다 — PR 은 피처 단위로 dev 머지 때 한 번이다.

---

## -1. 트랙 판정 (새 slug 첫 호출에서 1회, §0 앞)

워크스페이스 `docs/ai-dev/<slug>/`에 `loop-state.md` 가 있으면(재진입) 거기 적힌 `track` 을 따른다(`track` 이 없는 구 루프는 full). 새 slug 면 아래 기준으로 **트랙을 스스로 고르고 한 줄로 알린 뒤 바로 진행한다** — 묻지 않는다. 사람은 언제든 "full 로"·"lite 로" 한마디로 바꿀 수 있다.

| 트랙 | 고르는 조건 | 흐름 |
|---|---|---|
| **lite** | 아래 넷을 모두 충족: 비즈니스 규칙·계약 결정이 이미 확정됐다(grill 노트·ADR·인계 프롬프트 등 출처가 있거나, 질문 몇 개로 끝난다) · 예상 슬라이스 1~2개 · live DB·배포·외부 시스템 쓰기가 없다 · 단일 레포 | §LITE — 상류를 계획 문서 하나 + 승인 1회로 줄이고, 하류(worker·두 축 리뷰·출하 게이트)는 full 과 같다 |
| **full** | lite 조건 중 하나라도 어긋남(슬라이스 3개 이상, live 쓰기, 멀티레포, 결정이 많음) | §0 → GRILL → PRD → ISSUES → HANDOFF → 하류 → DONE |
| **grill 선행** | 미결 결정이 질문 몇 개로 끝나지 않는다 | GRILL 을 먼저 하고, `grill: done` 뒤 다시 이 표로 판정한다 |

- **알림 형식**: "lite 트랙으로 진행합니다 — 슬라이스 1개 예상, 결정 출처 <문서>, 외부 부수효과 없음." 판정 즉시 워크스페이스를 만들고 `loop-state.md` 에 `track` 과 근거 한 줄('마지막 액션')을 적는다 — 세션이 끊겨도 재진입이 같은 트랙을 탄다.
- **Plan Mode 를 쓰지 않는다.** 계획은 어느 트랙이든 auto mode 그대로 읽기 전용 탐색으로 세우고, 승인은 AskUserQuestion 게이트로 받는다(§LITE 2). 근거: code mode(REPL) 환경에서 Plan Mode 는 탐색 스크립트마다 권한을 물어 흐름을 끊는다(2026-12-16 사용자 보고, 원인 추정).
- **lite 에서도 독립 리뷰는 그대로다** — 작은 슬라이스에서도 두 축 리뷰가 P2 결함을 잡은 전례가 있다. 줄이는 것은 상류 문서·세션 분리·딥 패스뿐이다.
- **세션 하나로 그릴링을 끝낼 수 없는 규모**(결정이 여러 세션에 걸쳐 쌓이는 그린필드·초대형 기능)면 루프를 시작하지 않는다. `/wayfinder` 로 결정 티켓 지도(GitHub)를 먼저 해소하라고 한 줄로 안내하고 워크스페이스를 만들지 않고 종료한다. 지도가 정리되면 같은 slug 로 다시 호출하고, 정리된 결정 지도를 사람이 확인하는 시점에 `grill: done (출처: wayfinder 지도 <링크>)` 를 기록하고 PRD 단계부터 잇는다.

### 트랙 승급 (lite → full)

lite 진행 중 다음 중 하나가 드러나면 그 시점에 full 로 승급하고 한 줄로 알린다: 슬라이스가 3개 이상 필요하다 · live 쓰기·배포 등 외부 부수효과가 필요하다 · 계획 문서로 정해지지 않은 비즈니스 결정이 나온다(→ GRILL). 승급 = `loop-state.md` 의 `track: full` + `lite-plan.md` 를 입력으로 `to-spec` 을 돌려 `prd.md` 를 만들고 DECIDE 표를 따른다. 이미 발행된 이슈·커밋은 그대로 잇는다. PLAN-DEFECT 1건은 승급 사유가 아니다 — §REPLAN 이 처리한다.
---

## LITE — 계획 문서 하나 + 승인 1회 (track: lite)

상류(grill·PRD·to-tickets quiz·HANDOFF)를 아래 세 단계로 대신하고, 같은 세션에서 하류로 바로 잇는다. 하류(§IMPLEMENT·§REVIEW·§REPLAN)는 full 과 한 글자도 다르지 않다 — 이슈 파일 스키마도 같다.

1. **탐색 (읽기 전용)**: 결정 출처(grill 노트·ADR·인계 프롬프트)와 바뀔 코드를 끝까지 읽는다. 무거운 탐색은 서브에이전트(Explore)로 밀고 요약만 받는다. 코드로 확인되는 사실은 묻지 않는다. 출처로 정해지지 않은 결정이 몇 개 있으면 AskUserQuestion 으로 하나씩 묻는다(전역 Grilling 절차의 형식). 완료 기준: 슬라이스마다 바뀔 파일·테스트 seam·수용기준을 적을 수 있다.
2. **계획 문서 + 승인 게이트**: `references/lite-plan-template.md` 로 `docs/ai-dev/<slug>/lite-plan.md` 를 쓴다(문제·결정 출처·슬라이스별 What to build·수용기준·테스트 seam·지킬 것). 그 뒤 **AskUserQuestion 한 번**으로 계획 승인을 받는다. 같은 질문 묶음에 `autoSliceCommit`(§0-B 의 질문)을 함께 묻는다. 계획 본문은 질문 전에 텍스트로 요약해 보여 주고, 질문 문구만 읽어도 판단할 수 있게 슬라이스·seam 을 한 줄씩 넣는다. 승인 = `loop-state.md` 에 `plan: approved (<날짜>)`. 답이 없으면 진행하지 않는다.
3. **발행 + 하류 진입**: 승인된 슬라이스를 `issues/NNN-*.md` 와 인덱스 README 로 발행한다(스키마는 `references/local-feature-docs.md`, 이슈 본문은 lite-plan 의 해당 슬라이스 절을 자체 완결로 옮긴다). `loop-state.md` 에 `track: lite` + §0-A·§0-B 배선(빌드·테스트·피처 브랜치·implementer=claude·dispatch=subagent·autoSliceCommit)을 한 번에 적는다. 피처 브랜치가 없으면 통합 base 에서 만든다(작업 트리에 남의 tracked 변경이 있으면 멈춰 알린다). HANDOFF 는 하지 않고 같은 세션에서 IMPLEMENT 로 간다.

lite 의 DONE: 모든 슬라이스가 done 이면 딥 패스(§DONE 1~2)를 건너뛰고 §DONE 3(dev 머지 게이트)부터 한다 — 슬라이스마다 두 축 리뷰를 이미 받았다. 리포트에 "딥 패스를 원하면 요청" 한 줄을 둔다.

---

## 0. 레포 배선 발견 — 상류(§0-A)와 하류(§0-B)로 나눠 필요한 시점에 1회씩

배선은 **쓰이는 시점에** 정한다. 상류(그릴링·PRD·티켓)만 먼저 하고 구현은 몇 주 뒤에 하는 경우, 구현 배선을 미리 정해 두면 그 사이 브랜치·상황이 바뀌어 낡는다. `loop-state.md`에 해당 단계의 배선이 이미 있으면 읽고 건너뛴다.

### 0-A. 상류 배선 (상류 첫 호출에서 1회)

- **로컬 문서 규칙**: `references/local-feature-docs.md`를 읽는다. 워크스페이스는 항상 **`<홈 레포>/docs/ai-dev/<feature-slug>/`** — 없으면 이 스킬이 **생성**한다(`docs/ai-dev/`까지 lazily `mkdir -p`). PRD·이슈·상태·loop-state·handoff가 전부 여기 산다.
- **ADR/글로서리**: `docs/adr/`, `GLOSSARY.md` (없으면 `grill-with-docs` 가 부르는 `domain-modeling` 이 lazily 생성). 정본 위치 그대로 — 워크스페이스에 중복 저장 금지. **레거시 `CONTEXT.md` 만 있고 `GLOSSARY.md` 가 없는 레포면 GRILL 전에 멈추고** 이름 전환(`git mv CONTEXT.md GLOSSARY.md` + 참조 갱신)을 사람에게 확인받는다 — 그대로 진행하면 `domain-modeling` 이 두 번째 글로서리를 새로 만들어 용어 정본이 둘로 갈라진다.
- **target 매핑** (멀티레포/멀티영역 기능일 때만): 이슈 frontmatter의 `target` 키 → {repo 절대경로, 작업 브랜치, 검증 명령}. 트래커는 언제나 홈 레포에 산다 — 다른 레포에서 작업해도 상태·로그는 홈 레포 이슈 파일에 기록.

### 0-B. 하류 배선 (하류 첫 진입에서 1회 — `phase=IMPLEMENT-ready` 인데 `loop-state.md` 에 하류 배선이 없을 때, 첫 IMPLEMENT 전에)

- **빌드/테스트 명령**: 레포 CLAUDE.md/AGENTS.md 또는 관례에서 발견(예: `scripts/quick-build.sh`, `dotnet test`, `npm test`). 못 찾으면 사람에게 한 번 묻고 기록.
- **피처 브랜치**: 이 기능의 통합 브랜치명(예: `feature/<slug>`). §HANDOFF 가 docs 커밋과 함께 만들었으면 `loop-state.md` 에서 읽고 확인만 한다. 없으면(핸드오프에서 docs 커밋을 거절했거나 이 규칙 이전의 루프) 생성 제안.
- **구현 엔진** (`implementer`): `claude`(**기본** — worker = 격리된 Claude: pane 세션이면 별도 `claude` CLI 프로세스, 서브에이전트면 fresh 컨텍스트) 또는 `codex`(**옵트인** — worker = Codex). 루프 전체에 적용되는 전역 배선. **미지정이면 `claude`** — 사람이 명시적으로 `codex`를 고르지 않는 한 묻지 않고 claude로 간다. 이 값은 §IMPLEMENT의 엔진과 §REVIEW의 reviewer 엔진을 함께 결정한다. reviewer는 해당 슬라이스 worker와 동일한 엔진·모델 티어를 사용하되 fresh 격리 컨텍스트에서 실행한다. 한 번 정해 여기 기록하고, 슬라이스마다 다시 묻지 않는다.
  - **`implementer: claude` 의 worker 모델은 `opus` 로 고정한다.** 채널 불문 — pane 이면 `claude --model opus`, 서브에이전트면 Agent 툴 `model: "opus"`. 다른 티어(`sonnet`·`haiku`·`fable`)로 워커를 띄우지 않는다: 워커는 이 루프에서 유일하게 코드를 쓰는 주체라 슬라이스 품질이 곧 왕복 횟수이고, 저티어로 아낀 비용은 재구현 왕복으로 되돌아온다. `opus` 는 **별칭**이라 최신 Opus 세대를 자동으로 따라간다(불변식 3의 버전 고정 금지와 충돌하지 않는다 — 고정하는 건 티어이지 버전이 아니다).
  - 사람이 특정 슬라이스에 한해 다른 티어를 지시하면 따르되, 그 예외는 `loop-state.md` '마지막 액션'에 기록하고 다음 슬라이스에서 `opus` 로 되돌린다.
- **전달·감독 채널** (`dispatch`): `subagent`(**기본** — Agent 툴) 또는 `pane`(옵트인 — Orca 터미널 + orchestration task/`worker_done`). **`implementer`와 직교한다** — 누가 구현하나(엔진)와 어떻게 전달·감독하나(채널)는 별개 축이다. 가르는 기준은 엔진도 슬라이스 길이도 아니라 **감독 필요성**과 **명세 모호성** 두 축이다:
  - **기본은 `subagent`.** worker = 격리된 서브에이전트, 완료 보고 = 반환값. ack·Run 바인딩·handle 재해석 같은 전송 프로토콜이 통째로 없어 실패 표면이 작다. 곧 §IMPLEMENT.
  - **`pane`으로 올리는 경우는 둘뿐이다.** (a) 사람이 진행을 지켜보며 왕복을 태우기 전에 방향을 틀어야 하는 슬라이스, (b) **명세 모호성이 높아 `ask`/`reply`로 왕복을 아낄 수 있는 슬라이스** — PLAN-DEFECT는 왕복 +1이고 한도가 3이라(§REVIEW·§REPLAN), 워커가 물어보면 30초에 풀릴 모호함을 REPLAN으로 돌리면 예산이 빨리 마른다. 코드 변경 0건으로 왕복 하나가 날아간 전례가 있다.
  - **"장시간이니까 `pane`"은 근거가 아니다.** pane 워커가 브레인 세션보다 오래 사는 성질은 워커 pane을 브레인과 함께 닫는 운용에서는 쓰이지 않는다 — 인계된 pane이 다음 세션에 이미 사라져 워커 유실로 처리된 실측이 있다. 슬라이스가 길다는 이유만으로 `pane`을 고르지 마라.
  - **읽기 위주·짧음·압축 요약만 반환 → 격리 reviewer/subagent.** §STATE·§DONE은 언제나 Claude 서브에이전트다. 슬라이스 리뷰어는 worker 가 자기 안에서 띄우므로(§IMPLEMENT 4) `dispatch` 값과 무관하다.
  - `pane`을 고른 경우의 전제: Orca 런타임 실행 + Settings > Experimental 의 orchestration 활성화. `orca orchestration task-list --json`이 `ok:true`면 사용 가능, 아니면 `subagent`로 되돌리고 그 사실을 `loop-state.md`에 기록한다.
- **슬라이스 출하 토글** (`autoSliceCommit`): **기본값으로 흘려보내지 말고 여기서 사람에게 한 번 묻는다**(lite 는 §LITE 2 의 승인 게이트에서 함께 묻는다). 리뷰·재검증을 통과한 슬라이스를 사람 게이트 없이 출하 커밋하고 완료 처리할지를 정한다. 출하 커밋과 완료 확인은 하나의 출하 게이트로 묶여 있다(§REVIEW 출하 절차) — 게이트에서 슬라이스가 작업 트리로 돌아와 검증 표면이 되고, 출하 커밋은 push 되지 않은 로컬 피처 브랜치 커밋이라 커밋한 뒤 따로 확인할 머지 단계가 없다. worker 의 체크포인트 커밋은 이 토글과 무관하다. 켜면 하류의 사람 게이트는 테스트로 확인되지 않는 수용기준·PLAN-DEFECT 재계획·왕복 한도 하드스톱·dev 머지(+배포/외부 부수효과 실행 승인)만 남는다. **이전 루프의 선택을 기본값·권장 근거로 끌어오지 않는다.** 답이 없으면 `false` 로 기록한다(무응답 ≠ 승인). 구 `loop-state.md` 의 `allowSliceCommitAndPr` 는 같은 뜻으로 읽고, `autoSliceMerge`·`sliceBranchModel` 은 무시한다.
- **`dispatch` 확정**: 기본값에 흘려보내지 말고 여기서 한 번 명시적으로 정한다. §0-B 의 두 축(감독 필요성·명세 모호성)으로 슬라이스 목록을 훑어, `pane`이 필요한 슬라이스가 있으면 **그 사실과 대상 슬라이스 id를 함께** 기록한다. 없으면 `subagent`로 적는다. 기본값은 타이브레이커일 뿐이며, 명세가 모호한 슬라이스를 기본값에 떠밀면 왕복 예산으로 되돌아온다.

---

## 매 호출 절차: STATE → DECIDE → ACT → PERSIST → REPORT

### STATE (상태 재구성) — **서브에이전트에 위임**

하류에서는 이슈 전문을 두뇌 컨텍스트에 넣지 않는다. 서브에이전트(general-purpose)를 띄워:

> "`docs/ai-dev/<slug>/`에서 `prd.md` 존재 여부, `issues/README.md` 인덱스, 각 이슈 파일의 frontmatter(id·status·target·blocked_by·roundtrips)와 최근 Progress log/Comments(특히 `PLAN-DEFECT`)를 수집하고, `docs/adr/`·`GLOSSARY.md`에서 이 기능 관련 결정을 확인하고, `loop-state.md`를 읽어라. frontmatter와 인덱스가 어긋나면 frontmatter 기준으로 보고하라. **압축된 상태 요약만** 반환하라: {현재 배선, PRD 유무, 이슈별 (id·제목·status·target·roundtrips), 미해결 PLAN-DEFECT, autoSliceCommit}."

두뇌는 이 요약만 소비한다. 상류(아직 이슈 없음)에서는 STATE가 가볍다 — 직접 확인해도 됨.

`dispatch: pane` 배선이면 요약을 받은 뒤 두뇌가 직접 `orca orchestration task-list --run <run> --json` 을 **한 번** 돌린다(가볍고 raw 가 아니다). **이 task 레코드가 완료 판정의 정본이고 메시지 큐는 아니다** — `worker_done` 은 task 의 `status: completed` + `result`(`{provenance:"worker_report", outcome, subject, body, filesModified, completedAt}`) 로 **내구적으로** 남지만, 메시지 배치는 ack 누락 한 번으로 영영 안 나올 수 있다(§IMPLEMENT 의 `--ack` 규칙). 그러니 **메시지가 안 왔다는 이유로 "아직 작업 중"이라고 판단하지 마라 — 항상 `task-list` 로 대조한다.** `in_progress` 슬라이스의 task 가 `completed`면 `worker_done` 을 놓친 것 — 그 task 의 `result` 를 완료 보고로 그대로 소비해 Progress log 에 PERSIST 하고 `in_review` 로 전이한 뒤 DECIDE 로 간다. `failed`거나 task 가 사라졌으면 워커 유실로 보고 해당 슬라이스를 `ready` 로 되돌린다(왕복 카운트는 올리지 않는다 — 계획·코드 결함이 아니다).

### DECIDE (페이즈 판정)

위→아래 우선순위. 순차(불변식 5)라 보통 활성 슬라이스는 하나다. tie-break: **REPLAN > REVIEW > IMPLEMENT** (에스컬레이션 먼저 → 진행 중 리뷰 마무리 → 새 작업 착수).

| 조건 | 페이즈 | 행동 |
|------|--------|------|
| `track: lite` & `plan: approved` 없음 | **LITE-PLAN** | §LITE 1~3 (탐색 → `lite-plan.md` → 승인 게이트 → 발행). 아래 GRILL·PRD·ISSUES 행은 full 전용 |
| `prd.md` 없음 & `loop-state.md` 에 `grill: done` 없음 | **GRILL** | `grill-with-docs` (Read+인라인; 사람 인터뷰) |
| `prd.md` 없음 & `grill: done` 있음 | **PRD** | `to-spec` (Read+인라인; 자동 발행; **별도 승인 게이트 없음**) → 곧장 ISSUES로 |
| `prd.md` 있음 & `issues/`에 슬라이스 없음 | **ISSUES** | `to-tickets` (Read+인라인; 개수는 창발적, **사람 승인 게이트 내장**) → 승인 후 상류 은퇴 + 핸드오프 |
| `needs-info` 슬라이스 존재 | **REPLAN** | 해당 `PLAN-DEFECT` 소비 → ADR/이슈 수정 → `ready` 복귀 |
| `ready` 슬라이스 존재 (blocked_by 전부 done) | **IMPLEMENT** | (하류 배선이 없으면 §0-B 먼저) worker dispatch (§IMPLEMENT). 순차 1건 |
| `in_review` 슬라이스 존재 | **REVIEW** | worker 가 반환한 두 축 리뷰 보고 판정 → 게이트 (§REVIEW) |
| 모든 슬라이스 done/cancelled | **DONE** | §DONE — 피처 전체 diff에 내장 `code-review` 딥 패스 1회(lite 는 건너뜀) → dev 머지 게이트(사람) → 인덱스에 완료 기록 → 종료 리포트 |

### ACT (페이즈별 행동)

> **하위 스킬 호출 규약 (중요).** 이 스킬이 인라인 실행하는 `grill-with-docs`·`to-spec`·`to-tickets` 는 모두 `disable-model-invocation: true` 라 **`Skill` 도구로 호출할 수 없다**(호출 시 `cannot be used with Skill tool due to disable-model-invocation` 에러). 대신 해당 `<plugin-root>/skills/<name>/SKILL.md` 를 **`Read` 로 전문을 읽고 그 절차를 이 세션에서 항목별로 빠짐없이 수행**한다 — 각 단계 = todo 1개, 요약·생략·건너뛰기 금지. 이들은 스크립트·`allowed-tools`·서브에이전트가 없는 **순수 지시문 스킬**이고 **현재 세션 대화 맥락을 재료로 종합**하는 스킬이라(그릴링 대화가 세션에 살아 있어야 함), Read+인라인 실행이 정식 동작이자 **필수**다(서브에이전트로 밀면 대화 맥락을 잃어 오히려 깨진다). 예외: 하위 스킬 본문이 스크립트 실행이나 파일 Read 를 지시하면 그 지시도 그대로 따른다. (§HANDOFF 은 `handoff` 스킬이 아니라 `references/handoff-prompt-template.md` 를 직접 쓰므로 이 규약과 무관.)

- **GRILL**: `grill-with-docs` (Read+인라인 — 위 규약). 상류 세션·한 모델 고정. **그릴링 종료 = 사람이 공유된 이해 도달을 확인한 시점**(`grilling` 원문의 종료 조건)이고, 그 즉시 `loop-state.md` 에 `grill: done (<날짜>, ADR <번호 목록 | 없음>, 글로서리 <갱신 | 무변경>)` 을 기록한다. 판정은 레포의 ADR·글로서리 존재 여부로 하지 않는다 — 둘은 레포 공유 정본이라 기존 레포에선 늘 있으므로 새 slug 의 그릴링을 건너뛰게 만든다. 세션이 그릴링 도중 끊기면 이 기록이 없으므로 다음 호출이 GRILL 로 재진입하고, 이미 파일로 남은 ADR·글로서리에서 이어간다.
- **PRD**: `to-spec` (Read+인라인 — 위 규약) — `docs/ai-dev/<slug>/prd.md`로 발행. 이 스킬은 별도 PRD 승인 게이트를 두지 않는다(다음 ISSUES 게이트에서 어차피 PRD를 다시 읽는다). 발행 전에 `to-spec` 2단계에서 사용자와 합의한 **테스트 seam 이 PRD 의 Testing Decisions 에 적혔는지** 확인한다 — 하류 worker 의 `tdd` 는 이 기록만 근거로 테스트 위치를 정한다.
- **ISSUES**: `to-tickets` (Read+인라인 — 위 규약) — `issues/NNN-*.md` + 인덱스 README 발행. 슬라이스 개수·경계는 그 스킬의 quiz-and-approve로 창발적으로 결정. **사람 승인 = 유일한 상류 게이트.** 이 승인 질문에 **영속 문서 docs 커밋 승인**(§HANDOFF 2)을 한 항목으로 함께 묻는다 — `to-tickets` 파일은 고치지 않고, 인라인 실행 중인 그 quiz 에 이 항목을 덧붙인다. 슬라이스가 테이블에 컬럼을 추가하거나 새 컬럼으로 조회를 거르면, 발행 전에 테스트 코드에서 그 테이블을 손으로 정의하는 픽스처(`CREATE TABLE <테이블>` 등)를 검색해 이슈 본문에 "기계적 변경 예정 파일"로 적고 같은 승인 질문에서 함께 승인받는다 — 빠뜨리면 worker 가 기존 테스트 실패로 PLAN-DEFECT 를 내고 왕복이 하나 는다. 승인·발행 후 → 상류 세션 **은퇴**: `loop-state.md` 시드 + **핸드오프 프롬프트 발행**(§HANDOFF).
- **IMPLEMENT**: §IMPLEMENT.
- **REVIEW**: §REVIEW.
- **REPLAN**: 미해결 `PLAN-DEFECT`(이슈 파일 `## Comments`)를 소비 → ADR/`GLOSSARY.md`/PRD/영향 슬라이스 이슈를 수정 → 해당 슬라이스만 `needs-info → ready`. 결정은 새 ADR로 기록. 왕복 카운트 +1.

### PERSIST

- 상태 전이: 이슈 frontmatter `status` + 인덱스 README 진행 현황을 **함께** 갱신 (정본은 frontmatter).
- 이슈 `## Progress log`에 절대 시각 + 한 줄 사실 append.
- ADR/이슈 갱신.
- `loop-state.md` 갱신(현재 페이즈, 슬라이스 상태, 왕복 카운트, 마지막 액션, `autoSliceCommit`). 템플릿: `references/loop-state-template.md`. '이전 액션'은 최근 3줄만 둔다 — 더 오래된 사실의 정본은 이슈 Progress log 이고, 이슈에 없는 사실(사람 결정·live 작업 등)은 줄을 지우기 전에 해당 이슈 Progress log 로 옮긴다.

### REPORT

이번에 한 일 · 지금 멈춘 게이트 · 다음 액션 후보를 사용자에게. **사람 게이트면 여기서 턴 종료하고 승인 대기.** 자동 진행 페이즈면 이어가거나 사용자 판단에 맡긴다. (무응답 ≠ 진행 승인.)

---

## IMPLEMENT — worker 위임 (순차)

1. `blocked_by` 해소된 `ready` 슬라이스 1개 선택. `target`이 있으면 매핑으로 작업 repo·검증 명령 해석.
2. 작업 위치 준비: worktree나 슬라이스 브랜치를 만들지 않는다. 부모 세션의 현재 cwd·피처/통합 브랜치를 자식 worker가 그대로 사용한다. **dispatch 직전 HEAD SHA를 이슈 Progress log에 기록**한다. 이 슬라이스의 첫 dispatch(DONE 에서 되돌린 슬라이스면 되돌린 뒤 첫 dispatch) 직전 SHA 가 **슬라이스 base** 로, 출하 게이트의 reset 지점이 된다. **리뷰 base** 는 직전에 두 축 리뷰를 받은 체크포인트 커밋이고, 없으면 슬라이스 base 다 — 수정 왕복은 수정분만, 유실 뒤 재구현은 슬라이스 전체를 리뷰하게 된다.
3. **worker = 엔진(`implementer`) × 채널(`dispatch`)** — 둘 다 §0-B 배선. 어느 조합이든 넘기는 컨텍스트는 **이슈 파일 경로 + 본문 그 자체**(불변식 7)와 아래 4항 컨트랙트뿐이다 — worker 는 상류 대화를 못 본다. worker 는 부모의 자식 세션으로 dispatch하며 cwd를 바꾸지 않는다. 부모는 worker가 끝날 때까지 다른 쓰기 작업이나 다음 worker를 시작하지 않는다. 핵심 ADR 제약은 이슈 본문에 인라인돼 있어야 한다.

   **`dispatch: pane`** (옵트인 — §0-B 의 두 축에 걸릴 때만. 엔진 무관 — `--command`만 `claude --model opus`(기본)/`codex`(옵트인)로 갈린다):
   ```bash
   orca terminal create --worktree active --title <PREFIX>-NNN-worker --command "claude --model opus" --json
   orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 60000 --json
   orca orchestration task-create --spec "<이슈 본문 + 4항 컨트랙트 + 하드금지>" --json
   orca orchestration dispatch --task <task_id> --to <handle> --inject --json
   ```
   - **엔진 플래그는 경로마다 이름이 다르다.** 위 4단계는 `terminal create --command` 로 엔진을 고르지만, 감독형 원샷 경로 `orca orchestration worker-start --task <id> --worktree current --agent <claude|codex>` 는 **`--agent`** 로 고른다(terminal 생성 + dispatch 를 한 번에; Run 바인딩 필요). 어느 쪽을 쓰든 값은 `implementer` 를 그대로 따른다 — 기본은 `claude`.
   - **`--agent` 에는 모델 셀렉터가 없다.** 그래서 `implementer: claude` 에서 opus 고정(§0)을 지키려면 원샷 `--agent claude` 대신 **`terminal create --command "claude --model opus"` 로 pane 을 먼저 띄우고 `worker-start --task <id> --terminal <handle>`** 로 붙인다(`worker-start` 는 `--agent` 대신 `--terminal <handle>` 을 받는다). 감독 기능은 그대로 얻으면서 모델을 강제할 수 있다. `--agent claude` 로 그냥 띄우면 그 pane 은 사용자 기본 모델을 쓰므로 opus 보장이 깨진다.
   - `--inject` 가 넣는 건 orchestration 라이프사이클 프리앰블뿐이다. **4항 워커 컨트랙트와 하드금지는 `--spec` 본문에 직접 실어야 한다** — 프리앰블은 레포 규약을 모른다.
   - 완료 대기는 둘 중 하나. **(a) 비동기(권장 — 불변식 3 정합)**: dispatch 후 PERSIST→REPORT 하고 턴 종료. 다음 호출의 STATE 가 완료를 줍는다. **(b) 동기**: `orca orchestration check --wait --types worker_done,escalation,decision_gate --timeout-ms 900000 --json`. 타임아웃이나 `count:0`은 실패가 아니라 체크포인트 — 재대기한다. heartbeat·터미널 활동은 "살아있음"이지 완료가 아니므로 워커를 죽이지 않는다.
   - **`check` 는 반드시 직전 배치를 `--ack` 하면서 부른다** — 이걸 빠뜨리면 완료 신호를 영구히 못 받는다. 바인딩된 Run 의 `check` 는 "가장 오래된 **미확인(unacknowledged)** FIFO 배치"를 돌려주고, `--ack <deliveryId>` 하기 전까지 **같은 배치를 계속 재전송한다**. 그래서 heartbeat 배치 하나를 ack 없이 두면 그 뒤에 도착한 `worker_done` 이 머리에 막혀(head-of-line blocking) 아무리 다시 `check` 해도 heartbeat 만 나온다. 규칙:
     1. 매 `check` 는 **직전 응답의 `deliveryId` 를 `--ack` 로 넘긴다**: `orca orchestration check --run <run> --ack <직전 deliveryId> --json`. 첫 호출만 `--ack` 없이.
     2. 배치 안의 메시지를 **전부 처리한 뒤에** ack 한다(ack 는 다음 호출에서 일어나므로, 처리 못 한 배치를 남긴 채 다음 `check` 를 부르지 않는다).
     3. 응답의 `deliveryId` 를 다음 `check` 까지 들고 있어야 하므로 **`loop-state.md` 의 '마지막 액션'에 기록**한다 — 세션이 갈려도 이어서 ack 할 수 있다.
     4. heartbeat 로 배치가 낭비되는 걸 줄이려면 `--types worker_done,escalation,decision_gate` 를 함께 쓴다. 다만 타입 필터는 완화책일 뿐이고, **ack 누락은 필터로 못 막는다.**
   - 워커의 `ask`(블로킹 질문)엔 `orca orchestration reply --id <msg_id> --body <답> --json`. `escalation` 은 PLAN-DEFECT 신호로 읽고 §REPLAN 으로 간다.
   - **orchestration task 는 정본이 아니라 휘발성 전송 핸들이다.** `worker_done` 을 받으면 즉시 이슈 frontmatter + Progress log 에 PERSIST 한다(정본 순서는 불변식 2 그대로: frontmatter > 인덱스 > loop-state). orchestration 상태가 reset·재시작으로 날아가도 루프는 멀쩡해야 한다.
   - **브레인은 워커 pane 의 출력을 읽지 않는다**(불변식 4). 완료 판정의 유일한 입력은 `worker_done` 의 body/payload 다. 워커가 규약을 어겨 페이로드가 비면 `terminal read` 로 긁지 말고 **격리 서브에이전트를 띄워 diff 로부터 완료 보고를 재구성**시킨다 — 이때 리뷰 보고도 없으므로 그 서브에이전트가 §IMPLEMENT 4 의 리뷰 절차(Matt `code-review`)까지 실행해 두 축 보고를 함께 반환한다. 사람은 pane 을 봐도 되고 오히려 봐야 한다 — 두뇌만 안 본다.

   **`dispatch: subagent`** (**기본**): worker = 격리된 서브에이전트(general-purpose, fresh 컨텍스트, **`model: "opus"` 명시** — §0 의 워커 opus 고정은 이 채널에도 그대로 적용된다. 기본값 상속에 맡기지 말고 인자로 박는다). 두뇌 세션과 **별개 컨텍스트**로 띄운다(불변식 4 — self-review 방지). 기본 엔진 `claude`에서 이 채널은 그대로 성립한다 — 브레인과 같은 모델이어도 컨텍스트가 완전히 분리돼야 하고, **브레인 자신이 구현을 대신 하면 안 된다**(그러면 §REVIEW가 self-review로 무너진다). 완료 보고는 서브에이전트 반환값. dispatch 후에는 PERSIST→REPORT 하고 턴을 닫는다 — 대기 중에 브레인이 다른 작업을 하면 컨텍스트가 자라 압축을 부른다.
   - **브레인 세션이 끝나면 워커도 함께 죽는다.** 이건 이 채널의 확정된 성질이다. 반면 **컨텍스트 압축이 진행 중인 백그라운드 서브에이전트를 죽이는지는 아직 실측되지 않았다** — 슬라이스 도중 압축이 일어나면 그 사실과 완료 알림 수신 여부를 `loop-state.md` '마지막 액션'에 반드시 기록한다. 이 관측이 쌓이기 전까지 "압축은 안전하다"고 가정하지 마라. 워커가 죽었으면 §STATE 의 유실 처리(슬라이스를 `ready`로 되돌리고 왕복 카운트는 올리지 않음)를 그대로 적용한다.
   - 옵트인 `implementer: codex` 의 기본 경로는 `pane` 이다(별도 Codex 위임 서브에이전트를 쓸 거면 그 경로를 `loop-state.md`에 적어둔다).
4. worker 구현 컨트랙트 (**엔진 무관 공통**):
   - **절차 골격 = `implement` 스킬.** worker 는 `<plugin-root>/skills/implement/SKILL.md` 를 Read 로 읽고 그 절차(`tdd` → 테스트 → 커밋 → 리뷰)를 따른다(수동 전용 스킬이라 Skill 도구로는 못 부른다). 아래 항목이 원문을 덮어쓰는 지점이고, 원문의 순서·번호가 바뀌어도 이 뜻대로 적용한다: 원문의 커밋은 아래 **체크포인트 커밋** 규칙으로, 원문의 리뷰는 아래 **구현 직후 리뷰** 규칙으로 수행한다. worker 는 리뷰 보고를 반환하는 것으로 끝낸다 — 리뷰 지적의 수정과 수정 커밋(원문의 'commit any fixes on top')은 브레인 판정 뒤 fresh worker 몫이다(§REVIEW). 티켓은 넘겨받은 이슈 파일이 정본이다.
   - 세로 슬라이스 end-to-end(schema→API→(UI)→test). 테스트는 **`tdd` 스킬을 Skill 도구로 호출**해 red→green 으로 쓰되, **PRD 에 기록된 합의 seam 에서만** 쓴다 — `tdd` 의 "seam 을 사용자와 확인" 단계는 `to-spec` 2단계의 합의 기록으로 갈음한다(worker 는 사용자에게 물을 수 없다). 필요한 seam 이 PRD 에 없으면 새로 정하지 말고 `PLAN-DEFECT`. **새 테스트 추가는 허용, 기존 테스트 파일 수정은 금지**(아래 하드 금지).
   - 컴파일/테스트는 발견된 명령(§0)으로.
   - **하드 금지**(레포 CLAUDE.md/AGENTS.md 준수): 테스트 파일 수정·마이그레이션 변경·API 계약 변경·scaffold 엔티티 직접 수정·비밀 커밋·비즈니스 로직 추측(모르면 `PLAN-DEFECT`).
   - 구현 중에는 레포에서 발견한 빠른 빌드·집중 테스트를 수시로 돌리고, **구현을 마치면 전체 테스트를 1회** 실행한다(`implement` 절차 ②). 실패하면 고치거나 `PLAN-DEFECT`로 되돌리고, 실패 상태를 리뷰로 넘기지 않는다. 통과한 상태 그대로 체크포인트 커밋하고, 완료 보고에 전체 테스트의 명령·exit code·실패 목록과 **그 체크포인트 커밋 SHA** 를 남긴다 — 출하 절차가 재검증 생략 여부를 이 커밋으로 판정한다.
   - **체크포인트 커밋(`implement` 의 커밋)**: `git status`와 리뷰 base 대비 변경을 확인해 **이슈에 필요한 파일만 stage**하고, `git diff --cached --name-only` 가 그 파일만 담았는지 확인한 뒤 현재 피처 브랜치에 커밋한다. 메시지는 `checkpoint(<이슈 id>): <한 줄>` — 출하 게이트가 이 접두어로 체크포인트를 가려낸다. push 하지 않는다. untracked 구현 파일은 포함하고, 기존 사용자 변경·생성된 캐시·lockfile 등 범위 밖 파일과 영속 문서·루프 작업물(`references/local-feature-docs.md` §커밋 분류)은 작업 트리에 남긴다 — 문서 커밋은 브레인이 출하 절차에서 따로 한다. 체크포인트 커밋은 `autoSliceCommit` 값과 무관하게 한다(feature-loop 호출 자체가 이 커밋에 대한 opt-in 이다). 피처 브랜치에 남는 출하 커밋은 브레인이 출하 게이트 뒤에 만든다.
   - **구현 직후 리뷰(`implement` 의 리뷰)**: Matt 판 `<plugin-root>/skills/code-review/SKILL.md` 를 Read 로 읽고 그 절차를 수행한다. **Skill 도구로 `code-review` 를 부르지 않는다** — 그 이름은 Claude Code 내장 리뷰로 해석된다. 내장 `code-review` 는 여기서 쓰지 않는다(§DONE 전용). 체크포인트 커밋을 마친 뒤 실행하며, 원문 대비 덮어쓰는 입력은 넷이다: (1) 기준점 = **리뷰 base**(§IMPLEMENT 2)이고 diff 는 원문대로 `<리뷰 base>..HEAD` 에 `git status` 를 더한다 — 커밋에서 빠진 untracked 구현 파일·범위 밖 혼입도 지적 대상; (2) Spec 소스 = 이슈 파일 + `prd.md` 경로, 그리고 전체 테스트 기록(명령·exit code·실패 목록)을 함께 넘겨 **수용기준 체크박스를 diff·테스트 기록과 대조**시킨다; (3) Standards 소스 = 레포 CLAUDE.md/AGENTS.md(있으면 CODING_STANDARDS.md 포함) + 원문의 코드 스멜 기준선; (4) 두 리뷰어는 worker 와 같은 엔진·모델 티어로 띄운다(`implementer: claude` 면 `model: "opus"`). **worker 는 지적을 스스로 고치지 않는다** — 고친 코드는 리뷰받지 않은 코드가 된다. 두 보고를 편집·선별 없이 원문 그대로 완료 보고에 싣는다.
   - 완료 보고: 체크포인트 커밋 SHA 와 파일 목록, 작업 트리에 남긴 파일과 이유, 실행한 명령+exit code, **두 축 리뷰 보고 원문**(Standards·Spec), 잔여 위험. (`pane` 채널이면 이걸 `worker_done` **한 번**으로 보내고 턴을 끝낸다. 계획 결함이면 이슈에 PLAN-DEFECT append 후 `escalation`.)
5. 상태 전이: dispatch 시 `ready → in_progress`, 구현·전체 테스트·체크포인트 커밋·두 축 리뷰 보고까지 완료 시 `in_progress → in_review`.

> worker 는 리뷰를 '띄우고 원문 그대로 전달'만 한다. 리뷰어는 별도 컨텍스트이고, 판정은 아래 REVIEW 의 브레인이 한다 — 이 판정이 load-bearing 이다.

## REVIEW — 두 축 보고 판정 → 수정 수렴 → 전체 재검증 → 출하 게이트 → 출하 커밋·완료

리뷰어 실행은 §IMPLEMENT 4 에서 끝났다(worker 가 구현 직후 Matt `code-review` 절차로 Standards·Spec 두 fresh 서브에이전트를 띄움). 이 페이즈에서 브레인은 **새 리뷰어를 띄우지 않고**, 완료 보고에 실린 **두 축 보고 원문만** 읽어 판정한다(불변식 4; raw diff 는 두뇌에 안 들어옴). 보고가 하나라도 없으면 판정하지 않고 슬라이스를 `ready` 로 되돌린다(worker 규약 위반이지 코드·계획 결함이 아니므로 왕복 미계상).

**이건 슬라이스별 경량 티어다.** 내장 `code-review` 는 여기서 쓰지 않고, 엔진 라인 리뷰는 **피처 단위 1회(§DONE 딥 패스)**로 모은다. 두 축은 **섞거나 순위를 다시 매기지 않는다** — 축별로 분류한다.

| 지적 | 분류 |
|------|------|
| Standards — 문서화된 레포 규칙 위반 | 차단: 코드 결함 |
| Spec — 누락·부분 구현 / 잘못된 구현 / 요청하지 않은 범위 이탈 | 차단: 코드 결함 |
| 어느 축이든 원인이 이슈·PRD 자체의 모호·모순 | 차단: 계획 결함 |
| Standards — 코드 스멜 기준선(원문이 '항상 판단 사항'으로 규정) | 비차단: 이슈 `## Comments` 에 기록만 |

| 판정 | 전이 |
|------|------|
| 차단 지적 없음 | 아래 **리뷰 통과 후 출하 절차**로 진행한다. |
| 코드 결함(계획 유효) | findings를 이슈 `## Comments`에 append → `in_review → ready` → fresh worker가 수정·전체 테스트 후 수정 체크포인트 커밋을 올리고 수정분(`<리뷰 base>..HEAD`)에 `code-review` 절차를 다시 실행. 왕복 +1. |
| 계획 결함 | `PLAN-DEFECT`를 이슈 `## Comments`에 append(§PLAN-DEFECT) → `needs-info` → REPLAN. 왕복 +1. |
| 왕복 한도 초과(기본 3) | **하드스톱**: `in_review` 유지 + 사람 에스컬레이션. 계획이 근본적으로 틀렸다는 신호. |

### 리뷰 통과 후 출하 절차

1. **전체 재검증은 코드가 바뀐 경우에만** 다시 실행한다. HEAD 가 worker 완료 보고의 테스트 통과 체크포인트 커밋이면 그 기록으로 갈음하고(대조 결과를 Progress log 에 남긴다), 그 뒤에 커밋이 더 있으면 레포가 정한 전체 재검증을 HEAD 기준으로 실행한다.
2. `git log --format=%s <슬라이스 base>..HEAD` 가 이 슬라이스의 `checkpoint(<id>)` 커밋만 담는지 확인한다 — 다른 커밋(사람의 병렬 커밋 등)이 섞였으면 3의 reset 이 그 커밋을 슬라이스로 흡수하므로 멈추고 사람에게 알린다. 이어서 `git diff --stat <슬라이스 base>..HEAD`·`git status` 로 범위 누락·혼입·비밀·테스트/마이그레이션/API 계약 위반이 없는지 최종 확인한다. 같은 `git status` 에서 아직 커밋되지 않은 **영속 문서**(`references/local-feature-docs.md` §커밋 분류)를 골라 **docs 커밋 대상**으로 정한다 — 루프 작업물은 고르지 않는다. 실패나 새 결함이면 출하하지 않고 수정→리뷰로 되돌린다.
3. **슬라이스를 작업 트리로 되돌린다.** HEAD 를 **리뷰 통과 체크포인트**로 Progress log 에 기록하고 `git reset --soft <슬라이스 base>` 한다. 슬라이스 전체가 staged 변경으로 돌아와 사람이 IDE 의 미커밋 변경으로 확인할 수 있다. 체크포인트 커밋들은 reflog 와 Progress log 의 SHA 로 남는다.
4. **출하 게이트 — 출하 커밋과 완료 확인을 한 번에 묻는다.** 리뷰 판정, 재검증 증거, 슬라이스 파일 목록, docs 커밋 대상, 잔여 위험을 제시한다. 수용기준 중 테스트 기록으로 확인되지 않는 항목(수동 E2E·DB 상태·외부 시스템 확인 등)이 있으면 그 항목을 따로 적는다. API 계약·보안·인프라 위험이 큰 슬라이스면 `pr-impact-review` 실행을 한 줄 제안한다(레포에 그 스킬이 있을 때만; 수동 전용 스킬이라 자동 실행 금지).
   - `autoSliceCommit=false`: 여기서 멈추고 **'커밋하고 완료'** 승인을 받는다. 승인 하나가 출하 커밋·docs 커밋·완료 처리를 함께 덮는다. 미확인 항목이 있으면 질문에 적어 사람이 확인한 뒤 승인하게 한다 — 검증은 커밋이 아니라 작업 트리로 한다.
   - `autoSliceCommit=true`: 미확인 항목이 없으면 멈추지 않고 5로 간다. 있으면 `false` 일 때처럼 멈춘다 — 브레인은 확인되지 않은 수용기준 체크박스를 체크하지 않는다.
5. **대조 → 출하 커밋 → 완료**: 커밋 전에 `git write-tree` 가 리뷰 통과 체크포인트의 tree(`git rev-parse <체크포인트>^{tree}`)와 같고, 슬라이스 파일(`git diff --name-only <슬라이스 base> <체크포인트>`)에 unstaged 변경이 없는지(`git diff --quiet -- <그 파일들>`) 확인한다.
   - **같으면** 슬라이스 출하 커밋 1개를 피처 브랜치에 올리고, `git rev-parse HEAD^{tree}` 가 체크포인트 tree 와 같은지 다시 확인한 뒤 수용기준 체크박스 체크 → 슬라이스 `done` 으로 처리한다. 이어서 docs 커밋 대상이 있으면 별도 docs 커밋을 올린다. push·PR 은 만들지 않는다.
   - **다르면**(게이트 중 사람이 슬라이스 파일을 고친 경우) 출하하지 않는다 — 리뷰받지 않은 변경이다. `git reset --soft <리뷰 통과 체크포인트>` 로 체크포인트 이력을 되살리고, 사람 수정분을 `checkpoint(<id>): 사람 수정` 커밋으로 올린 뒤, 이슈 `## Comments` 에 그 사실을 적고 `in_review → ready` 로 돌린다. fresh worker 는 수정분의 전체 테스트와 두 축 리뷰만 한다. 왕복 카운트는 올리지 않는다(코드·계획 결함이 아니다).

---

## DONE — 피처 완결 딥 패스 + dev 머지 게이트

모든 슬라이스가 `done`/`cancelled`면 dev 머지 직전에 한 번:

1. **내장 `code-review` 딥 패스(피처 단위 1회)**: 서브에이전트가 `Skill(code-review, "high <대상>")` 를 실행한다 — 대상은 피처 PR 이 있으면 PR 번호, 없으면 피처 브랜치이며 `--comment`·`--fix` 는 붙이지 않는다(보고만). 리뷰된 diff 의 base 가 발견된 통합 base(보통 `dev`)와 다르면 그 사실을 판정과 함께 보고한다. finding 은 실제 코드와 대조 검증한다. 슬라이스마다 안 돌린 엔진 라인 리뷰를 여기서 amortize. 판정만 두뇌에 반환(불변식 4). 이 실행 자체는 자동 진행.
2. **findings 처리**:
   - 심각(버그/보안) → 해당 슬라이스를 `done → ready`(코드 결함) 또는 `→ needs-info`(계획 결함, §PLAN-DEFECT)로 되돌려 하류 루프 재진입. 왕복 +1. 재구현·재리뷰 후 DONE으로 복귀.
   - 경미/무시 가능 → 이슈 `## Progress log`에 근거 기록 후 진행.
3. **dev 머지 게이트(사람)**: 딥 패스 요약 + 잔여 위험 + **워크스페이스 잔여**를 제시하고 **멈춘다**. 워크스페이스 잔여 = `git status` 의 미커밋 영속 문서(있으면 docs 커밋 제안)와, 루프 작업물 중 §커밋 분류의 예외 기준에 걸리는 커밋 후보(근거 한 줄씩). dev 머지 뒤의 루프 작업물 보관과 워크트리 삭제는 `wrap-up-worktree` 같은 정리 스킬이 있으면 그것으로 한다(종료 리포트에 한 줄 안내). dev 머지·배포는 실 영향 → **절대 자동화 금지**(`autoSliceCommit`와 무관). 사람 승인 후에만 머지.
4. 인덱스 README에 완료 기록 → 종료 리포트.
5. **회고 제안(선택)**: 종료 리포트에 `/retro` 를 다음 액션 후보로 한 줄 제안한다 — 이 루프에서 막혔던 지점을 환경 개선(체크·코딩 표준·스티어링 파일)으로 바꾸는 단계다. 자동 실행하지 않는다(수동 전용 스킬이고, 결과가 환경 변경 제안이라 고르는 건 사람이다). 왕복이 한도에 근접했거나 PLAN-DEFECT·워커 유실이 있었던 루프면 권장한다고 함께 밝힌다.

---

## 사람 게이트 (전부 진짜 판단 — 자동 통과 금지)

- **lite 계획 승인**(§LITE 2, autoSliceCommit 동반) · **그릴링**(전부 사람) · **슬라이스 승인**(to-tickets, 영속 문서 docs 커밋 승인 동반) · **슬라이스 출하**(출하 커밋+완료 확인 한 번; `autoSliceCommit=true`면 테스트로 확인되지 않는 수용기준이 있을 때만) · **dev 머지**(DONE) · **PLAN-DEFECT 재계획** · **왕복 한도 하드스톱** · **배포/외부 부수효과 이슈의 실행 직전 승인**(대상·명령·커밋 제시 후 명시 승인 — 승인은 그 1회 실행에만 유효).
- 자동 진행 허용: `ready` 슬라이스 IMPLEMENT, 변경 범위 stage, worker 의 체크포인트 커밋, worker 의 두 축 리뷰 실행과 브레인의 판정, 리뷰 finding 수정·재리뷰, 전체 재검증, §DONE `code-review` 딥 패스 실행, (`autoSliceCommit=true`일 때) 슬라이스 출하 커밋과 완료 처리.
- 출하 커밋은 push 되지 않은 피처 브랜치 커밋이라 배포되지 않는다 → 출하 게이트는 "줄일 수 있는" 게이트라 토글 대상. **dev 머지·배포는 실 영향 → 절대 자동화 금지.**

## PLAN-DEFECT 역류 계약

계획 결함 발견 시 임의 우회 금지. grep 가능한 구조화 코멘트를 이슈 파일 `## Comments`에 append하고 `status: needs-info`로. 템플릿: `references/plan-defect-template.md`. 작성=worker(구현 중) 또는 브레인(두 축 보고 판정 시). 소비=이 스킬 REPLAN.

## HANDOFF — 상류 은퇴 시 하류 부트스트랩 프롬프트

ISSUES 승인·발행 직후, 상류 세션의 마지막 행동:
1. `loop-state.md` 시드(§0-A 상류 배선 + `grill: done` 기록 유지 + 슬라이스 목록 `ready`/`blocked` + phase=IMPLEMENT-ready + 왕복 0). **하류 배선과 토글은 여기서 정하지 않는다** — 하류 첫 진입의 §0-B 가 그 시점 상황을 보고 정한다.
2. **영속 문서 docs 커밋** (ISSUES 승인 때 docs 커밋도 승인받은 경우만): 홈 레포에서
   - **피처 브랜치 확보**: 없으면 통합 base(레포 CLAUDE.md 의 PR 타깃, 보통 `origin/dev`)에서 `feature/<slug>` 를 만든다. 작업 트리에 영속 문서 밖의 tracked 변경이 있으면 브랜치를 바꾸지 않고 멈춰 사람에게 알린다 — 남의 변경이 피처 브랜치로 따라온다.
   - **커밋**: `references/local-feature-docs.md` §커밋 분류의 영속 문서(이 기능이 만들거나 고친 ADR·`GLOSSARY.md`·`prd.md`·`design.md`)만 stage 해 docs 커밋 1개로 올린다. 루프 작업물은 stage 하지 않는다. push 하지 않는다.
   - 커밋 직후 `git show --stat HEAD` 로 대조하고, 피처 브랜치와 커밋 SHA 를 `loop-state.md` 배선에 적는다.
   - 승인이 없으면 건너뛴다 — 영속 문서는 첫 슬라이스 출하 게이트(§REVIEW 출하 절차)가 올린다.
3. **얇은** 하류 부트스트랩 프롬프트를 사용자에게 출력(설계 전문 재삽입 금지 — 다 이슈 파일에 있음) + 워크스페이스 `handoff.md`로 저장. 템플릿: `references/handoff-prompt-template.md`.
4. "**새 세션**을 열고 이 프롬프트를 붙여넣어라" 안내.

## 하네스 규칙 준수

- **자동 커밋/푸시 금지**(사람 명시 요청). `autoSliceCommit=true`는 해당 기능 범위의 슬라이스 출하 커밋(push 없음)에 대한 명시 승인 기록이다. worker 의 체크포인트 커밋은 feature-loop 호출로 opt-in 된 예외이고, push 하지 않으며 출하 게이트에서 풀린다. 피처/dev 머지·배포는 별도 사람 게이트이며 자동화하지 않는다.
- **리뷰 자동 실행은 두 지점뿐이다**(feature-loop 호출 = 이 두 지점에 대한 opt-in — 토큰 부담이 크지 않은 범위): (1) 슬라이스마다 worker 가 Matt `code-review` 절차를 Read 로 1회 수행(왕복 시 재실행), (2) §DONE 의 내장 `code-review` 딥 패스 1회. 이 밖에서는 리뷰 계열 스킬(내장 `/code-review`·`/review`·`/security-review`, `pr-impact-review` 등)을 자동 호출하지 않는다.
- **테스트/마이그레이션/API계약/scaffold 수정·비밀 커밋·비즈니스 로직 추측 금지.** AIDEV- 앵커 삭제 금지.
- 부모 세션과 자식 worker/reviewer가 worktree 하나를 공유한다. 별도 worktree는 명시적 병렬 팬아웃에서만 만든다.
