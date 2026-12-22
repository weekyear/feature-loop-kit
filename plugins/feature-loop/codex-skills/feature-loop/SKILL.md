---
name: "feature-loop"
description: "\uac1c\ubc1c \uad6c\ud604\uc758 \ub2e8\uc77c \uc9c4\uc785\uc810. \uaddc\ubaa8\ub97c \uc2a4\uc2a4\ub85c \ud310\uc815\ud574 lite(\uacc4\ud68d \ubb38\uc11c \ud558\ub098 + \uacc4\ud68d \uc2b9\uc778 1\ud68c) \ub610\ub294 full(grill\u2192prd\u2192issues) \ud2b8\ub799\uc73c\ub85c \uae30\ub2a5\uc744 \uad6c\ud604\u2192\ub3c5\ub9bd \ub450 \ucd95 \ub9ac\ubdf0\u2192\ucd9c\ud558\uae4c\uc9c0 \uc218\ub834\uc2dc\ud0a8\ub2e4. \uc0c1\ud0dc\ub294 \ub808\ud3ec \ub85c\uceec \ubb38\uc11c\uc5d0 \ub454\ub2e4. \uc778\uc790 <feature-slug>. \uba85\uc2dc \ud638\ucd9c \uc804\uc6a9."
---

# Feature Loop Orchestrator

**하나의 기능을 완료까지 굴리는 두뇌(brain) 스킬.** 스킬 자체가 루프인 게 아니라, **상태 머신의 전이 함수**다 — 루프의 기억은 레포 로컬 이슈 문서에 있고, 이 스킬은 매 호출마다 그 위에서 한 스텝을 밟는다. 세션이 죽어도 같은 slug로 다시 호출하면 상태를 재구성해 이어간다.

**인자**: `<feature-slug>` (없으면 작업 내용으로 kebab-case slug 를 지어 알리고 진행한다). 트랙(lite·full)은 §-1 이 정한다 — 규모가 작아도 이 스킬 하나로 들어온다.

이 스킬은 **자체 완결이며 전역(any repo)에서 동작**한다. PRD·이슈·상태는 GitHub 이슈가 아니라 **레포 로컬 markdown**으로 관리한다 — 레이아웃·이슈 스키마·상태 어휘·전이 규칙의 정본은 `references/local-feature-docs.md`(로컬 피처 문서 규칙)이며, 이 스킬을 실행하면 반드시 먼저 읽는다. 레포 특화 값(빌드/테스트 명령·ADR 경로·피처 브랜치·target 매핑)은 하드코딩하지 않고 **런타임에 발견**해 `loop-state.md`에 캐싱한다.

> **플러그인 루트**는 현재 읽은 `codex-skills/feature-loop/SKILL.md`의 절대경로에서 이 접미사를 뺀 디렉터리다. 이 문서와 템플릿의 `<plugin-root>`를 그 실제 경로로 해석한다. 하위 스킬은 `<plugin-root>/skills/<name>/SKILL.md`를 읽어 인라인으로 실행한다. 하위 스킬이 `Skill` 도구를 지시하면 같은 방식으로 번들 파일을 읽고, 에이전트 위임은 Codex 서브에이전트 도구를 사용한다. worker와 리뷰어에게도 플러그인 루트와 필요한 파일의 절대경로를 전달한다. 새 세션에서는 현재 설치 경로에서 루트를 다시 확인한다.

---

## 불변식 (이 스킬의 계약 — 어길 수 없음)

1. **가치 = A(길 안 잃기) + B(규율 강제). C(자율)는 비목표.** 사람 결정을 없애는 게 목표가 아니다. 없애는 건 "결정 사이의 오버헤드"와 "규율을 대충 넘기려는 유혹"이다. → **모든 게이트는 진짜 판단만, 게이트 사이는 사람 손이 거의 0.**
2. **루프의 기억 = 레포 로컬 이슈 문서, 세션 아님.** 정본은 이슈 파일 frontmatter(`status`) + ADR. 인덱스 README는 대시보드, `loop-state.md`는 사람이 읽는 캐시 — 불일치 시 frontmatter를 믿는다(정본 우선순위: frontmatter > 인덱스 > loop-state).
3. **두뇌는 둘로 쪼갠다.**
   - **상류 세션**(grill→prd→issues, full 트랙): 한 세션·한 모델. lite 트랙은 상류가 계획 문서 하나라 같은 세션에서 하류까지 잇는다(§LITE). 그릴링 대화가 세션 안에 살아있어야 `to-spec`가 종합할 수 있다. PRD+슬라이스가 발행되면 이 세션은 **은퇴**하고 하류 부트스트랩 프롬프트를 남긴다.
   - **하류 루프**(슬라이스별 implement→review): 매 호출이 **거의 무상태**. 연속성은 이슈 파일 + `loop-state.md`에서 온다. 새 세션이어도 무방.
   - **모델은 버전이 아니라 역할·티어로 지정한다.** 이 스킬과 산출물에는 특정 모델 버전 문자열을 적지 않는다. worker와 reviewer는 현재 Codex의 기본 최신 모델을 사용하고, 사람이 특정 모델을 지시한 경우에만 그 선택을 `loop-state.md`의 마지막 액션에 사실로 기록한다. 슬라이스 reviewer는 해당 슬라이스 worker와 **동일한 모델**을 §EFFORT의 추론 강도로 새 격리 컨텍스트에서 실행한다.
4. **무거운 읽기는 서브에이전트로 밀어 요약만 받는다.** 두뇌는 전체 diff·이슈 전문·실행 로그 대신 서브에이전트 보고를 읽는다(§STATE, §IMPLEMENT, §REVIEW).
   - **리뷰어는 구현자와 다른 격리 컨텍스트다.** 슬라이스 리뷰는 worker 가 구현 직후 Matt `code-review` 절차로 띄우는 **Standards·Spec 두 fresh 서브에이전트**가 수행한다(worker와 같은 Codex 모델, 추론 강도는 §EFFORT). worker 자신은 리뷰어가 아니고, 두 보고를 편집·선별하지 않고 원문 그대로 반환할 뿐이며, **판정은 브레인이 한다**. 격리의 근거는 크로스모델이 아니라 **크로스컨텍스트**이며, 동일 에이전트의 self-review는 금지한다(§IMPLEMENT, §REVIEW).
5. **피처 단위 워크트리에서 슬라이스를 순차 실행한다.** 시작 위치에서 확보한 워크트리·피처 브랜치를 부모와 자식 worker·reviewer가 공유한다. 같은 워크트리에 동시에 쓰는 worker는 둘 수 없다. 슬라이스별 격리는 명시적 병렬 팬아웃에서만 사용한다.
6. **역류는 `PLAN-DEFECT → needs-info` 로만.** 구현/리뷰가 계획 결함을 발견해도 임의 우회 금지(§REPLAN).
7. **이슈는 자체 완결.** 격리된 worker는 상류 대화를 못 본다. 대신 이슈 **파일**은 레포에 있으니 직접 읽을 수 있다 — 슬라이스 이슈 본문에 스펙+수용기준+핵심 제약(ADR 인라인)이 다 있어야 한다.
8. **증거 > 추측.** 수용기준·리뷰 판정은 실제 빌드/테스트 출력으로.
9. **리뷰는 체크포인트 커밋을 보고, 피처 브랜치에 남는 출하 커밋은 출하 게이트 뒤에만 만든다.** 슬라이스 순서는 `구현 → 전체 테스트 → 의도한 파일만 체크포인트 커밋 → worker 의 두 축 리뷰(리뷰 base..HEAD) → 브레인 판정 → 결함 수정 체크포인트 커밋·수정분 재리뷰 → (코드가 바뀌었으면) 전체 재검증 → 출하 게이트(reset --soft 로 슬라이스를 작업 트리에 되돌려 사람 확인, 또는 autoSliceCommit) → 출하 커밋 1개·tree 해시 대조 → 완료`다. 체크포인트 커밋은 push 하지 않는 로컬 커밋이고 출하 게이트에서 풀린다(§REVIEW 출하 절차). 슬라이스 단위로는 push·PR 을 만들지 않는다 — PR 은 피처 단위로 통합 브랜치 머지 때 한 번이다.

---

## 서브에이전트 effort (§EFFORT)

서브에이전트를 띄울 때마다 작업 성격에 맞는 추론 강도를 spawn 호출의 추론 강도 값(`reasoning_effort`)로 명시한다. 생략하면 부모의 값을 물려받아 배정이 흐트러진다.

| 서브에이전트 | effort |
|---|---|
| STATE 상태 요약 | `medium` |
| 구현 worker — 일반 슬라이스 | `medium` |
| 구현 worker — 위험 슬라이스: 스키마·데이터 마이그레이션, 동시성, 결제·구독, 인증·권한, 외부 시스템 연동 중 하나라도 해당하거나 판단이 애매함 | `high` |
| 구현 worker — 리뷰 지적 수정 | `high` |
| Standards·Spec 리뷰어, DONE 딥 패스 | `high` |
| 유실 복구 | 이슈 Progress log에 적힌 원래 worker의 값, 기록이 없으면 `high` |

- 표에 없는 서브에이전트는 지정하지 않는다.
- 사람이 슬라이스의 effort를 지시하면 이슈 Progress log에 적고, 그 슬라이스의 모든 구현 worker(수정·재실행 포함)에 표보다 우선 적용한다. 리뷰어는 표를 따르고, 다음 슬라이스부터는 worker도 표로 돌아온다.
- 현재 spawn 도구가 추론 강도 값을 받지 않으면 생략하고 진행하며, 그 사실을 `loop-state.md`의 활성 worker 줄에 적는다.
- 브레인 세션의 effort는 사람이 정한다. 권장은 상류 `high`, 하류 `medium`이고 핸드오프 프롬프트로 알린다.

## 질문 진행 규칙

- 사용자 판단이 필요하면 **한 번에 결정 하나만** 묻고 답을 기다린다. 질문 도구의 `questions` 배열에는 항목 하나만 넣는다. 답을 반영한 뒤 아직 필요한 다음 질문을 고른다.
- 선택지가 있는 결정과 승인은 **질문 도구를 우선 호출**한다. 결정에 필요한 근거를 짧게 제시하고, 각 선택의 결과를 설명한다. 권장안이 있으면 첫 선택지에 둔다.
- Codex에서는 현재 세션에 노출된 `request_user_input_async`를 먼저 사용한다. 이 도구를 사용할 수 없으면 현재 모드에서 호출 가능한 `request_user_input`을 찾는다. 각 도구의 스키마에 맞춰 선택지를 제공하고, 자유 입력이 지원되면 기본 입력란을 사용한다. 비동기 도구는 호출이 반환된 뒤에도 사용자 답을 기다린다.
- 사용할 수 있는 질문 도구가 없거나 도구가 질문을 표시할 수 없을 때만 채팅에 같은 결정을 한 번 묻고 턴을 끝낸다. 이미 표시된 질문은 채팅에 반복하지 않는다. 명시적으로 제출된 답이 승인 범위를 정하며, 미리 선택된 값이나 무응답으로 게이트를 통과할 수 없다.
- 이 규칙은 lite·full의 모든 사용자 질문과 승인, 하위 스킬을 인라인으로 실행할 때도 적용한다. GRILL에서는 선행 결정이 끝난 질문 중 우선순위가 가장 높은 하나를 권장 답변과 함께 묻는다. `grilling`의 라운드 일괄 질문 규칙보다 이 절을 우선한다.

## 시작 위치 (매 호출, §-1 및 레포 쓰기 전에)

1. `git rev-parse --show-toplevel`을 `git worktree list --porcelain -z`의 첫 `worktree` 경로와 비교해 메인 워크트리를 식별한다. 같은 slug의 기존 루프는 등록된 워크트리의 `docs/ai-dev/<slug>/loop-state.md`·이슈와 체크아웃 브랜치를 대조해 찾는다.
2. **메인 워크트리에서 새 루프를 시작하면 피처 워크트리와 브랜치를 기본으로 확보한다.** lite/full 모두 계획 문서, ADR, 코드를 쓰기 전에 한다. 루프를 열지 않기로 한 §-1의 결정 문서 정리 안내는 읽기 전용으로 판정한다. 레포 지침의 PR 타깃을 통합 base로 확인한다. 지침에 없으면 원격 기본 브랜치, 원격이 없으면 레포에서 확인한 로컬 통합 브랜치를 사용한다. 레포의 워크트리 경로 관례를 우선하고, 없으면 Git에서 무시되는 `<메인>/.worktrees/<slug>`를, 그 경로가 무시되지 않으면 메인 옆의 `<메인 이름>-worktrees/<slug>`를 쓴다. slug는 kebab-case 경로 조각만 허용한다. 브랜치와 경로가 비어 있을 때 메인에서 다음을 실행한다.
   ```bash
   git worktree add --no-track -b "feature/$slug" "$feature_worktree" "$integration_base"
   ```
   메인의 브랜치, 인덱스, 파일은 그대로 둔다. 워크트리 생성에 실패하면 등록 상태와 원인을 확인하고, 해결 전까지 메인에서 루프를 시작하지 않는다.
3. **재호출은 기존 위치를 재사용한다.** 같은 slug의 등록된 피처 워크트리(생성 직후 아직 상태 파일이 없으면 기본 경로와 `feature/<slug>` 브랜치가 모두 일치하는 워크트리)로 이어간다. 이미 해당 기능의 연결 워크트리에서 호출했다면 그 경로와 피처 브랜치를 사용한다. 이름·경로·상태가 충돌하거나 같은 슬러그의 진행 중인 루프가 메인에만 있으면 변경을 보존하고 대상 위치를 확인한다. 메인에 있던 기존 루프를 자동으로 복제하거나 옮기지 않는다. 메인에서 계속 작업하는 예외는 사용자가 해당 루프에 명시한 경우에만 적용한다.
4. 선택한 경로와 브랜치를 `git -C <피처 워크트리> rev-parse --show-toplevel`·`git -C <피처 워크트리> branch --show-current`로 확인해 사용자에게 알리고, 첫 `loop-state.md` 작성 시 머지 대상인 통합 브랜치 이름과 통합 base ref를 함께 기록한다. 이 위치가 이후 절의 홈 레포 체크아웃이다. 셸 호출마다 워크트리 cwd를 지정하고, 파일 도구와 에이전트에는 해당 절대 경로를 전달한다. 하위 스킬도 같은 위치에서 읽고 쓰며, worker·reviewer도 여기를 공유한다. 권한 또는 도구 제약으로 경로를 지정할 수 없으면 확인한 워크트리에서 세션을 열어 이어간다.

## -1. 트랙 판정 (새 slug 첫 호출에서 1회, §0 앞)

워크스페이스 `docs/ai-dev/<slug>/`에 `loop-state.md` 가 있으면(재진입) 거기 적힌 `track` 을 따른다(`track` 이 없는 구 루프는 full). 새 slug 면 아래 기준으로 **트랙을 스스로 고르고 한 줄로 알린 뒤 바로 진행한다** — 묻지 않는다. 사람은 언제든 "full 로"·"lite 로" 한마디로 바꿀 수 있다.

| 트랙 | 고르는 조건 | 흐름 |
|---|---|---|
| **lite** | 아래 넷을 모두 충족: 비즈니스 규칙·계약 결정이 이미 확정됐다(grill 노트·ADR·인계 프롬프트 등 출처가 있거나, 질문 몇 개로 끝난다) · 예상 슬라이스 1~2개 · live DB·배포·외부 시스템 쓰기가 없다 · 단일 레포 | §LITE — 상류를 계획 문서 하나 + 계획 승인 1회로 줄이고, 하류(worker·두 축 리뷰·출하 게이트)는 full 과 같다 |
| **full** | lite 조건 중 하나라도 어긋남(슬라이스 3개 이상, live 쓰기, 멀티레포, 결정이 많음) | §0 → GRILL → PRD → ISSUES → HANDOFF → 하류 → DONE |
| **grill 선행** | 미결 결정이 질문 몇 개로 끝나지 않는다 | GRILL 을 먼저 하고, `grill: done` 뒤 다시 이 표로 판정한다 |

- **알림 형식**: "lite 트랙으로 진행합니다 — 슬라이스 1개 예상, 결정 출처 <문서>, 외부 부수효과 없음." 판정 즉시 워크스페이스를 만들고 `loop-state.md` 에 `track` 과 근거 한 줄('마지막 액션')을 적는다 — 세션이 끊겨도 재진입이 같은 트랙을 탄다.
- **계획은 현재 모드에서 읽기 전용으로 탐색한다.** 계획 승인은 §질문 진행 규칙에 따라 확인한다(§LITE 2).
- **lite 에서도 독립 리뷰는 그대로다** — 작은 슬라이스에서도 두 축 리뷰가 P2 결함을 잡은 전례가 있다. 줄이는 것은 상류 문서·세션 분리·딥 패스뿐이다.
- **세션 하나로 그릴링을 끝낼 수 없는 규모**면 워크스페이스를 만들기 전에 결정 목록을 정리하도록 안내한다. `wayfinder`를 사용할 수 있을 때 그 스킬을 안내한다. 같은 slug로 다시 호출하면 사용자가 정리된 결정 문서를 확인한 시점에 `grill: done (출처: <결정 문서 링크>)`를 기록하고 PRD부터 잇는다.

### 트랙 승급 (lite → full)

lite 진행 중 다음 중 하나가 드러나면 그 시점에 full 로 승급하고 한 줄로 알린다: 슬라이스가 3개 이상 필요하다 · live 쓰기·배포 등 외부 부수효과가 필요하다 · 계획 문서로 정해지지 않은 비즈니스 결정이 나온다(→ GRILL). 승급 = `loop-state.md` 의 `track: full` + `lite-plan.md` 를 입력으로 `to-spec` 을 돌려 `prd.md` 를 만들고 DECIDE 표를 따른다. 이미 발행된 이슈·커밋은 그대로 잇는다. PLAN-DEFECT 1건은 승급 사유가 아니다 — §REPLAN 이 처리한다.
---

## LITE — 계획 문서 하나 + 계획 승인 1회 (track: lite)

상류(grill·PRD·to-tickets quiz·HANDOFF)를 아래 세 단계로 대신하고, 같은 세션에서 하류로 바로 잇는다. 하류(§IMPLEMENT·§REVIEW·§REPLAN)는 full 과 한 글자도 다르지 않다 — 이슈 파일 스키마도 같다.

1. **탐색 (읽기 전용)**: 결정 출처(grill 노트·ADR·인계 프롬프트)와 바뀔 코드를 끝까지 읽는다. 무거운 탐색은 읽기 전용 explorer 서브에이전트로 밀고 요약만 받는다. 코드로 확인되는 사실은 묻지 않는다. 출처로 정해지지 않은 결정은 §질문 진행 규칙에 따라 묻는다. 완료 기준: 슬라이스마다 바뀔 파일·테스트 seam·수용기준을 적을 수 있다.
2. **계획 문서 + 승인 게이트**: `<plugin-root>/skills/feature-loop/references/lite-plan-template.md` 로 `docs/ai-dev/<slug>/lite-plan.md` 를 쓴다(문제·결정 출처·슬라이스별 What to build·수용기준·테스트 seam·지킬 것). 계획을 요약하고 슬라이스·테스트 seam을 한 줄씩 제시한 뒤 계획 승인을 묻는다. 승인되면 `loop-state.md`에 `plan: approved (<날짜>)`를 기록한다. 이어서 §0-B의 리뷰용 임시 커밋 승인, `autoSliceCommit` 설정을 순서대로 하나씩 확인한다. 각 답을 즉시 기록한다. 이미 계획 승인 기록이 있으면 계획을 재사용하고 남은 승인·발행 단계부터 이어간다.
3. **발행 + 하류 진입**: 승인된 슬라이스를 `issues/NNN-*.md` 와 인덱스 README 로 발행한다(스키마는 `references/local-feature-docs.md`, 이슈 본문은 lite-plan 의 해당 슬라이스 절을 자체 완결로 옮긴다). `loop-state.md` 에 `track: lite` + §0-A·§0-B 배선(빌드·테스트·피처 브랜치·implementer=codex·리뷰용 임시 커밋 승인·autoSliceCommit)을 한 번에 적는다. 시작 위치에서 확보한 피처 워크트리·브랜치를 사용한다. HANDOFF 는 하지 않고 같은 세션에서 IMPLEMENT 로 간다.

lite 의 DONE: 모든 슬라이스가 done 이면 딥 패스(§DONE 1~2)를 건너뛰고 §DONE 3(통합 브랜치 머지 게이트)부터 한다 — 슬라이스마다 두 축 리뷰를 이미 받았다. 리포트에 "딥 패스를 원하면 요청" 한 줄을 둔다.

---

## 0. 레포 배선 발견 — 상류(§0-A)와 하류(§0-B)로 나눠 필요한 시점에 1회씩

배선은 **쓰이는 시점에** 정한다. 상류(그릴링·PRD·티켓)만 먼저 하고 구현은 몇 주 뒤에 하는 경우, 구현 배선을 미리 정해 두면 그 사이 브랜치·상황이 바뀌어 낡는다. `loop-state.md`에 해당 단계의 배선이 이미 있으면 재사용하고, 하류 승인·설정 중 아직 답을 받지 않은 항목만 확인한다.

### 0-A. 상류 배선 (상류 첫 호출에서 1회)

- **로컬 문서 규칙**: `references/local-feature-docs.md`를 읽는다. 워크스페이스는 항상 **`<피처 워크트리>/docs/ai-dev/<feature-slug>/`** — 없으면 이 스킬이 **생성**한다(`docs/ai-dev/`까지 lazily `mkdir -p`). PRD·이슈·상태·loop-state·handoff가 전부 여기 산다.
- **ADR/글로서리**: `docs/adr/`, `GLOSSARY.md` (없으면 `grill-with-docs` 가 부르는 `domain-modeling` 이 lazily 생성). 정본 위치 그대로 — 워크스페이스에 중복 저장 금지. **레거시 `CONTEXT.md` 만 있고 `GLOSSARY.md` 가 없는 레포면 GRILL 전에 멈추고** 이름 전환(`git mv CONTEXT.md GLOSSARY.md` + 참조 갱신)을 사람에게 확인받는다 — 그대로 진행하면 `domain-modeling` 이 두 번째 글로서리를 새로 만들어 용어 정본이 둘로 갈라진다.
- **target 매핑** (멀티레포/멀티영역 기능일 때만): 이슈 frontmatter의 `target` 키 → {repo 절대경로, 작업 브랜치, 검증 명령}. 트래커는 언제나 홈 레포에 산다 — 다른 레포에서 작업해도 상태·로그는 홈 레포 이슈 파일에 기록. **홈이 아닌 레포가 하나라도 있으면 `references/multi-repo-target.md` 를 읽는다** — 다른 레포의 규칙은 자동으로 적용되지 않으므로 규칙 목록·승인·리뷰·출하·DONE 을 그 문서대로 한다.

### 0-B. 하류 배선 (첫 IMPLEMENT 전, 재진입 시 미확인 승인과 설정 확인)

- **빌드/테스트 명령**: 레포 AGENTS.md, 없으면 CLAUDE.md, 그 밖의 관례에서 발견(예: `scripts/quick-build.sh`, `dotnet test`, `npm test`). 못 찾으면 사람에게 한 번 묻고 기록.
- **작업 위치 확인**: 시작 위치에서 확보한 피처 워크트리·브랜치를 `loop-state.md`와 대조한다. docs 커밋 승인 여부와 관계없이 같은 위치를 사용한다.
- **구현 엔진**: `implementer: codex`. worker와 두 독립 리뷰어는 동일한 Codex 모델을 사용하고 추론 강도는 §EFFORT를 따른다. 기존 루프가 Claude worker로 진행 중이면 종료와 산출물을 확인하고 실제 인수 시점에 `implementer: codex`를 기록한다. 활성 worker가 작업하는 동안 같은 워크트리에 새 worker를 띄우지 않는다.
- **리뷰용 임시 커밋 생성·정리 승인** (`allowCheckpointCommits`)
  - 리뷰어가 테스트를 통과한 코드 버전을 검토할 수 있도록 슬라이스의 변경을 피처 브랜치에 임시 로컬 커밋(체크포인트)으로 저장한다. 리뷰가 끝나면 `git reset --soft`로 브랜치를 슬라이스 시작 지점으로 옮긴다. 이 슬라이스의 임시 커밋만 브랜치 이력에서 빠지고, 리뷰받은 코드 변경은 최종 커밋을 만들 수 있도록 스테이징 상태로 남는다(§REVIEW 출하 절차). 임시 커밋은 원격에 푸시하지 않는다.
  - 구현 전에 이번 기능에 대해 한 번 명시적으로 묻고, 답과 시점을 `loop-state.md`의 `allowCheckpointCommits`에 즉시 기록한다. 값이 없거나 `미확인`이면 기존 루프에서도 이 질문부터 확인한다. 기존 엔진 설정이나 `autoSliceCommit`은 이 승인으로 해석하지 않는다. 긍정 답변을 기록한 뒤 worker를 실행한다. `autoSliceCommit`은 최종 출하 커밋을 자동으로 만들지 별도로 정한다.
  - 질문 예시

    > 이번 기능에서 리뷰할 코드 버전을 임시 로컬 커밋으로 저장해도 될까요? 리뷰가 끝나면 이 슬라이스의 임시 커밋만 브랜치 이력에서 정리하고, 코드 변경은 스테이징 상태로 남겨두겠습니다.
- **슬라이스 출하 토글** (`autoSliceCommit`): **기본값으로 흘려보내지 말고 여기서 사람에게 한 번 묻는다**(lite는 §LITE 2에서 리뷰용 임시 커밋 승인 여부에 대한 답을 받은 뒤 묻는다). 리뷰·재검증을 통과한 슬라이스를 사람 게이트 없이 출하 커밋하고 완료 처리할지를 정한다. 출하 커밋과 완료 확인은 하나의 출하 게이트로 묶여 있다(§REVIEW 출하 절차) — 게이트에서 슬라이스가 작업 트리로 돌아와 검증 표면이 되고, 출하 커밋은 push 되지 않은 로컬 피처 브랜치 커밋이라 커밋한 뒤 따로 확인할 머지 단계가 없다. worker 의 체크포인트 커밋은 이 토글과 무관하다. 켜면 하류의 사람 게이트는 테스트로 확인되지 않는 수용기준·PLAN-DEFECT 재계획·왕복 한도 하드스톱·통합 브랜치 머지(+배포/외부 부수효과 실행 승인)만 남는다. **이전 루프의 선택을 기본값·권장 근거로 끌어오지 않는다.** 답이 오기 전에는 기다린다. 답 없이 질문이 닫히면 `false`로 기록한다(무응답 ≠ 승인). 구 `loop-state.md` 의 `allowSliceCommitAndPr` 는 같은 뜻으로 읽고, `autoSliceMerge`·`sliceBranchModel` 은 무시한다.

---

## 매 호출 절차: STATE → DECIDE → ACT → PERSIST → REPORT

### STATE (상태 재구성) — **`explorer` subagent에 위임**

하류에서는 이슈 전문을 두뇌 컨텍스트에 넣지 않는다. 읽기 중심의 `explorer` subagent를 추론 강도 `medium`으로 하나 띄워:

> "`docs/ai-dev/<slug>/`에서 `prd.md`·`lite-plan.md` 존재 및 계획 승인 여부, `issues/README.md` 인덱스, 각 이슈 파일의 frontmatter(id·status·target·blocked_by·roundtrips)와 최근 Progress log/Comments(특히 `PLAN-DEFECT`)를 수집하고, `docs/adr/`·`GLOSSARY.md`에서 이 기능 관련 결정을 확인하고, `loop-state.md`를 읽어라. frontmatter와 인덱스가 어긋나면 frontmatter 기준으로 보고하라. **압축된 상태 요약만** 반환하라: {현재 배선, 트랙·PRD·lite-plan·계획 승인 여부, 이슈별 (id·제목·status·target·roundtrips), 미해결 PLAN-DEFECT, allowCheckpointCommits, autoSliceCommit}."

두뇌는 이 요약만 소비한다. 상류(아직 이슈 없음)에서는 STATE가 가볍다 — 직접 확인해도 됨.

이전 형식의 외부 worker가 기록되어 있으면 해당 실행이 끝났는지와 남은 변경·체크포인트의 출처를 먼저 확인한다. 실행 상태나 변경의 출처가 불분명하면 변경을 보존하고 사용자에게 확인한다.

`in_progress` 슬라이스가 있으면 요약 후 두뇌가 `loop-state.md`의 활성 worker ID와 클라이언트의 서브에이전트 상태를 대조한다.

- worker가 실행 중이거나 사용자 답을 기다리고 있으면 같은 worker를 이어서 관리한다. 다음 구현 worker는 현재 worker가 종료된 뒤에 시작한다.
- 완료 결과를 회수할 수 있으면 이슈에 기록하고 정상 완료 경로로 진행한 뒤 활성 worker 힌트를 지운다.
- worker를 찾을 수 없거나 결과가 유실됐으면 원래 worker와 같은 모델에 §EFFORT의 유실 복구 effort를 지정한 새 복구 서브에이전트가 이슈 파일, 리뷰 base, 현재 작업 트리와 검증 증거를 직접 확인해 `{complete|incomplete|plan-defect|indeterminate, 근거}`만 반환한다. 두뇌는 raw diff를 읽지 않는다.
  - `complete`: 체크포인트 SHA·테스트 증거·두 축 리뷰 원문을 검증하고 정상 완료 경로로 진행한다. 리뷰가 유실됐으면 동일 리뷰 base에서 독립 리뷰를 다시 실행한다.
  - `incomplete`: 기존 변경을 보존하고 `in_progress → ready`, 활성 worker 힌트를 지운다. 인프라 유실이므로 `roundtrips`는 올리지 않는다.
  - `plan-defect`: §PLAN-DEFECT 계약에 따라 `needs-info`로 전이한다.
  - `indeterminate`: `in_progress`를 유지하고 근거와 함께 사람에게 에스컬레이션한다.

### DECIDE (페이즈 판정)

§STATE에서 활성 worker를 확인한 뒤 아래 표를 위에서부터 적용한다. 순차(불변식 5)라 보통 활성 슬라이스는 하나다. tie-break: **REPLAN > REVIEW > IMPLEMENT** (에스컬레이션 먼저 → 진행 중 리뷰 마무리 → 새 작업 착수).

| 조건 | 페이즈 | 행동 |
|------|--------|------|
| `track: lite` & (계획 미승인 또는 이슈 미발행) | **LITE-PLAN** | §LITE의 승인 기록을 확인하고 남은 단계부터 진행한다. |
| `track: full` & `prd.md` 없음 & `loop-state.md` 에 `grill: done` 없음 | **GRILL** | `grill-with-docs` (Read+인라인; 사람 인터뷰) |
| `track: full` & `prd.md` 없음 & `grill: done` 있음 | **PRD** | `to-spec` (Read+인라인; 자동 발행; **별도 승인 게이트 없음**) → 곧장 ISSUES로 |
| `track: full` & `prd.md` 있음 & `issues/`에 슬라이스 없음 | **ISSUES** | `to-tickets` (Read+인라인; 개수는 창발적, **사람 승인 게이트 내장**) → 승인 후 상류 은퇴 + 핸드오프 |
| `needs-info` 슬라이스 존재 | **REPLAN** | 해당 `PLAN-DEFECT` 소비 → ADR/이슈 수정 → `ready` 복귀 |
| `in_review` 슬라이스 존재 | **REVIEW** | worker 가 반환한 두 축 리뷰 보고 판정 → 게이트 (§REVIEW) |
| `ready` 슬라이스 존재 (blocked_by 전부 done) | **IMPLEMENT** | 하류 배선과 리뷰용 임시 커밋 승인을 확인한 뒤 worker를 한 건씩 실행한다(§IMPLEMENT). |
| 발행한 슬라이스가 있고 모두 done/cancelled | **DONE** | §DONE — 피처 전체 diff에 `codex exec review` 딥 패스 1회(lite 는 건너뜀) → 통합 브랜치 머지 게이트(사람) → 인덱스에 완료 기록 → 종료 리포트 |

### ACT (페이즈별 행동)

> **하위 스킬**. `grill-with-docs`·`to-spec`·`to-tickets`의 `<plugin-root>/skills/<name>/SKILL.md`를 읽고 현재 세션에서 수행한다. 문서 규칙은 이 Codex 진입점의 `references/local-feature-docs.md`를 기준으로 한다. 그릴링 대화와 합의는 현재 세션에 남겨 PRD와 이슈의 근거로 쓴다.

- **GRILL**: `grill-with-docs` (위 하위 스킬 절차). 상류 세션·한 모델 고정. **그릴링 종료 = 사람이 공유된 이해 도달을 확인한 시점**(`grilling` 원문의 종료 조건)이고, 그 즉시 `loop-state.md` 에 `grill: done (<날짜>, ADR <번호 목록 | 없음>, 글로서리 <갱신 | 무변경>)` 을 기록한다. 판정은 레포의 ADR·글로서리 존재 여부로 하지 않는다 — 둘은 레포 공유 정본이라 기존 레포에선 늘 있으므로 새 slug 의 그릴링을 건너뛰게 만든다. 세션이 그릴링 도중 끊기면 이 기록이 없으므로 다음 호출이 GRILL 로 재진입하고, 이미 파일로 남은 ADR·글로서리에서 이어간다.
- **PRD**: `to-spec` (위 하위 스킬 절차) — `docs/ai-dev/<slug>/prd.md`로 발행. 이 스킬은 별도 PRD 승인 게이트를 두지 않는다(다음 ISSUES 게이트에서 어차피 PRD를 다시 읽는다). 발행 전에 `to-spec` 2단계에서 사용자와 합의한 **테스트 seam 이 PRD 의 Testing Decisions 에 적혔는지** 확인한다 — 하류 worker 의 `tdd` 는 이 기록만 근거로 테스트 위치를 정한다.
- **ISSUES**: `to-tickets` (위 하위 스킬 절차) — `issues/NNN-*.md` + 인덱스 README 발행. 슬라이스 개수·경계는 그 스킬의 quiz-and-approve로 결정한다. 퀴즈에서 답이 필요한 항목을 하나씩 확인한다. 슬라이스가 테이블에 컬럼을 추가하거나 새 컬럼으로 조회를 거르면, 슬라이스 승인 전에 테스트 코드에서 그 테이블을 손으로 정의하는 픽스처(`CREATE TABLE <테이블>` 등)를 검색해 이슈 본문에 "기계적 변경 예정 파일"로 적고 승인 범위에 포함해 제시한다. 슬라이스 승인을 받은 뒤 **영속 문서 docs 커밋 승인**(§HANDOFF 2)을 별도 질문으로 확인하고 이슈를 발행한다. 승인·발행 후 → 상류 세션 **은퇴**: `loop-state.md` 시드 + **핸드오프 프롬프트 발행**(§HANDOFF).
- **LITE-PLAN**: §LITE.
- **IMPLEMENT**: §IMPLEMENT.
- **REVIEW**: §REVIEW.
- **REPLAN**: 미해결 `PLAN-DEFECT`(이슈 파일 `## Comments`)를 소비 → ADR·`GLOSSARY.md`·현재 트랙의 계획 문서·영향받는 슬라이스 이슈를 수정 → 해당 슬라이스만 `needs-info → ready`. 결정은 새 ADR로 기록. 왕복 카운트 +1.

### PERSIST

- 상태 전이: 이슈 frontmatter `status` + 인덱스 README 진행 현황을 **함께** 갱신 (정본은 frontmatter).
- 이슈 `## Progress log`에 절대 시각 + 한 줄 사실 append.
- ADR/이슈 갱신.
- `loop-state.md` 갱신(트랙, 페이즈, 슬라이스 상태, 왕복 카운트, 마지막 액션, 활성 worker, 리뷰용 임시 커밋 승인, `autoSliceCommit`). 템플릿: `references/loop-state-template.md`. '이전 액션'은 최근 3줄만 둔다 — 더 오래된 사실의 정본은 이슈 Progress log 이고, 이슈에 없는 사실(사람 결정·live 작업 등)은 줄을 지우기 전에 해당 이슈 Progress log 로 옮긴다.

### REPORT

이번에 한 일 · 지금 멈춘 게이트 · 다음 액션 후보를 사용자에게 알린다. **사람 게이트면 §질문 진행 규칙에 따라 묻고 답을 기다린다.** 자동 진행 페이즈면 이어가거나 사용자 판단에 맡긴다.

---

## IMPLEMENT — worker 위임 (순차)

1. `blocked_by` 해소된 `ready` 슬라이스 1개 선택. `target`이 있으면 매핑으로 작업 repo·검증 명령 해석. target 이 홈 레포가 아니면 `references/multi-repo-target.md` §1 준비를 마친 뒤 dispatch 하고, 2~4항에 그 문서 §2·§3 을 더해 worker 에 전달한다.
2. 작업 위치 준비: 부모와 worker가 시작 위치에서 확인한 피처 워크트리·브랜치를 사용한다. 슬라이스마다 같은 위치를 재사용한다. **dispatch 직전 HEAD SHA를 이슈 Progress log에 기록**한다. 이 슬라이스의 첫 dispatch(DONE 에서 되돌린 슬라이스면 되돌린 뒤 첫 dispatch) 직전 SHA 가 **슬라이스 base** 로, 출하 게이트의 reset 지점이 된다. **리뷰 base** 는 직전에 두 축 리뷰를 받은 체크포인트 커밋이고, 없으면 슬라이스 base 다 — 수정 왕복은 수정분만, 유실 뒤 재구현은 슬라이스 전체를 리뷰하게 된다.
3. **격리 서브에이전트에 위임한다.** Codex 기본 모델과 §EFFORT 표에서 고른 추론 강도를 지정한다. 이슈 파일 경로와 본문, 트랙의 계획 문서, 작업 위치·브랜치와 4항을 전달한다. worker는 첫 명령으로 위치·브랜치를 확인한다. 상위 세션은 worker가 끝날 때까지 같은 작업 트리에 쓰거나 새 구현 worker를 시작하지 않는다.

   실행 직후 이슈를 `in_progress`로 기록하고 `loop-state.md`에 이슈 ID·서브에이전트 ID·시작 시각·모델 티어·effort와 고른 근거를 남긴다. effort와 근거는 활성 worker 줄이 지워진 뒤에도 쓰이므로 이슈 Progress log에도 적는다. 완료 보고는 서브에이전트 반환값에서 회수한다. 보고가 유실되면 §STATE의 복구 절차를 따른다.

   사용자는 지원되는 클라이언트에서 워커 대화를 열어 진행을 확인하고 합의 범위 안의 후속 지시를 보낼 수 있다. 워커가 답이 필요한 질문을 반환하면 상위 세션에서 답을 확인한 뒤 같은 워커를 재개한다. 요구사항·수용기준·승인 범위의 변경은 `PLAN-DEFECT`로 올리고 상위 세션에서 확인해 이슈에 기록한다(§REPLAN).

4. worker 구현 컨트랙트:
   - **절차 골격 = `implement` 스킬.** worker 는 `<plugin-root>/skills/implement/SKILL.md`와 `<plugin-root>/skills/tdd/SKILL.md`를 읽고 그 절차(`tdd` → 테스트 → 커밋 → 리뷰)를 따른다(`SKILL.md` 절차를 사용한다). 아래 항목이 원문을 덮어쓰는 지점이고, 원문의 순서·번호가 바뀌어도 이 뜻대로 적용한다: 원문의 커밋은 아래 **체크포인트 커밋** 규칙으로, 원문의 리뷰는 아래 **구현 직후 리뷰** 규칙으로 수행한다. worker 는 리뷰 보고를 반환하는 것으로 끝낸다 — 리뷰 지적의 수정과 수정 커밋(원문의 'commit any fixes on top')은 브레인 판정 뒤 fresh worker 몫이다(§REVIEW). 티켓은 넘겨받은 이슈 파일이 정본이다.
   - 세로 슬라이스 end-to-end(schema→API→(UI)→test). `tdd` 스킬을 읽어 red→green 절차를 따른다. 테스트 seam은 피처 계획 문서(full `prd.md`, lite `lite-plan.md`)의 합의 기록을 사용한다. 필요한 seam이 문서에 없으면 `PLAN-DEFECT`로 올린다. 새 테스트와 사전 승인된 기계적 픽스처 변경은 레포의 테스트 지침을 따른다.
   - 컴파일/테스트는 발견된 명령(§0)으로.
   - **하드 금지**(레포 AGENTS.md 우선): 허용 범위 밖 기존 테스트 수정·마이그레이션 변경·API 계약 변경·scaffold 엔티티 직접 수정·비밀 커밋·비즈니스 로직 추측(모르면 `PLAN-DEFECT`).
   - 구현 중에는 레포에서 발견한 빠른 빌드·집중 테스트를 수시로 돌리고, **구현을 마치면 전체 테스트를 1회** 실행한다(`implement` 절차 ②). 실패하면 고치거나 `PLAN-DEFECT`로 되돌리고, 실패 상태를 리뷰로 넘기지 않는다. 통과한 상태 그대로 체크포인트 커밋하고, 완료 보고에 전체 테스트의 명령·exit code·실패 목록과 **그 체크포인트 커밋 SHA** 를 남긴다 — 출하 절차가 재검증 생략 여부를 이 커밋으로 판정한다.
   - **체크포인트 커밋(`implement` 의 커밋)**: `git status`와 리뷰 base 대비 변경을 확인해 **이슈에 필요한 파일만 stage**하고, `git diff --cached --name-only` 가 그 파일만 담았는지 확인한 뒤 현재 피처 브랜치에 커밋한다. 메시지는 `checkpoint(<이슈 id>): <한 줄>` — 출하 게이트가 이 접두어로 체크포인트를 가려낸다. push 하지 않는다. untracked 구현 파일은 포함하고, 기존 사용자 변경·생성된 캐시·lockfile 등 범위 밖 파일과 영속 문서·루프 작업물(`references/local-feature-docs.md` §커밋 분류)은 작업 트리에 남긴다 — 문서 커밋은 브레인이 출하 절차에서 따로 한다. 체크포인트 커밋은 §0-B의 명시 승인 범위에서 한다. `autoSliceCommit`은 출하 게이트에 적용한다. 피처 브랜치에 남는 출하 커밋은 브레인이 출하 게이트 뒤에 만든다.
   - **구현 직후 리뷰(`implement` 의 리뷰)**: Matt 판 `<plugin-root>/skills/code-review/SKILL.md` 를 읽고 그 절차를 수행한다. `codex exec review`는 §DONE에서만 사용한다. 체크포인트 커밋을 마친 뒤 실행하며, 원문 대비 덮어쓰는 입력은 넷이다: (1) 기준점 = **리뷰 base**(§IMPLEMENT 2)이고 diff 는 원문대로 `<리뷰 base>..HEAD` 에 `git status` 를 더한다 — 커밋에서 빠진 untracked 구현 파일·범위 밖 혼입도 지적 대상; (2) Spec 소스 = 이슈 파일 + 계획 문서 경로(full `prd.md`, lite `lite-plan.md`), 그리고 전체 테스트 기록(명령·exit code·실패 목록)을 함께 넘겨 **수용기준 체크박스를 diff·테스트 기록과 대조**시킨다; (3) Standards 소스 = 레포 CLAUDE.md/AGENTS.md(있으면 CODING_STANDARDS.md 포함) + 원문의 코드 스멜 기준선; (4) 두 리뷰어는 worker와 동일 모델, 추론 강도 `high`의 fresh Codex 서브에이전트로 띄운다. worker에서 하위 서브에이전트를 띄울 수 없으면 브레인이 동일 입력으로 두 리뷰어를 띄우고 그 사실을 기록한다. **worker 는 지적을 스스로 고치지 않는다** — 고친 코드는 리뷰받지 않은 코드가 된다. 두 보고를 편집·선별 없이 원문 그대로 완료 보고에 싣는다.
   - 완료 보고: 체크포인트 커밋 SHA와 파일 목록, 작업 트리에 남긴 파일과 이유, 실행한 명령과 exit code, 두 축 리뷰 원문(Standards·Spec), 잔여 위험. 계획 결함이면 이슈에 `PLAN-DEFECT`를 추가하고 상위 세션에 알린다.
5. 상태 전이: dispatch 시 `ready → in_progress`, 구현·전체 테스트·체크포인트 커밋·두 축 리뷰 보고까지 완료 시 `in_progress → in_review`.

> worker 는 리뷰를 '띄우고 원문 그대로 전달'만 한다. 리뷰어는 별도 컨텍스트이고, 판정은 아래 REVIEW 의 브레인이 한다 — 이 판정이 load-bearing 이다.

## REVIEW — 두 축 보고 판정 → 수정 수렴 → 전체 재검증 → 출하 게이트 → 출하 커밋·완료

> target 이 홈 레포가 아닌 슬라이스는 `references/multi-repo-target.md` §3·§4 를 함께 적용한다.

리뷰 판정은 §IMPLEMENT 4에서 실행한 Standards·Spec 보고 원문을 근거로 한다. 보고를 이슈에 남긴다. 보고가 유실되면 §STATE의 복구 절차에 따라 체크포인트와 테스트 증거를 확인하고 빠진 리뷰를 회수하거나 다시 실행한 뒤 판정한다.

**이건 슬라이스별 경량 티어다.** `codex exec review`는 여기서 쓰지 않고, 엔진 라인 리뷰는 **피처 단위 1회(§DONE 딥 패스)**로 모은다. 두 축은 **섞거나 순위를 다시 매기지 않는다** — 축별로 분류한다.

| 지적 | 분류 |
|------|------|
| Standards — 문서화된 레포 규칙 위반 | 차단: 코드 결함 |
| Spec — 누락·부분 구현 / 잘못된 구현 / 요청하지 않은 범위 이탈 | 차단: 코드 결함 |
| 어느 축이든 원인이 이슈·계획 문서 자체의 모호·모순 | 차단: 계획 결함 |
| Standards — 코드 스멜 기준선(원문이 '항상 판단 사항'으로 규정) | 비차단: 이슈 `## Comments` 에 기록만 |

| 판정 | 전이 |
|------|------|
| 차단 지적 없음 | 아래 **리뷰 통과 후 출하 절차**로 진행한다. |
| 코드 결함(계획 유효) | findings를 이슈 `## Comments`에 append → `in_review → ready` → fresh worker가 수정·전체 테스트 후 수정 체크포인트 커밋을 올리고 수정분(`<리뷰 base>..HEAD`)에 `code-review` 절차를 다시 실행. 왕복 +1. |
| 계획 결함 | `PLAN-DEFECT`를 이슈 `## Comments`에 append(§PLAN-DEFECT) → `needs-info` → REPLAN. 왕복 +1. |
| 왕복 한도 초과(기본 3) | **하드스톱**: `in_review` 유지 + 사람 에스컬레이션. 계획이 근본적으로 틀렸다는 신호. |

### 리뷰 통과 후 출하 절차

재진입 시 이슈 Progress log에 리뷰 통과 체크포인트 SHA가 있고 HEAD가 슬라이스 base면 4단계에서 출하 게이트를 이어간다. 당시의 테스트 증거와 docs 커밋 대상을 Progress log에서 확인한다. 5단계에서 현재 스테이징 상태를 리뷰받은 tree와 다시 대조한다.

1. **전체 재검증은 코드가 바뀐 경우에만** 다시 실행한다. HEAD 가 worker 완료 보고의 테스트 통과 체크포인트 커밋이면 그 기록으로 갈음하고(대조 결과를 Progress log 에 남긴다), 그 뒤에 커밋이 더 있으면 레포가 정한 전체 재검증을 HEAD 기준으로 실행한다.
2. `git log --format=%s <슬라이스 base>..HEAD` 가 이 슬라이스의 `checkpoint(<id>)` 커밋만 담는지 확인한다 — 다른 커밋(사람의 병렬 커밋 등)이 섞였으면 3의 reset 이 그 커밋을 슬라이스로 흡수하므로 멈추고 사람에게 알린다. 이어서 `git diff --stat <슬라이스 base>..HEAD`·`git status` 로 범위 누락·혼입·비밀·테스트/마이그레이션/API 계약 위반이 없는지 최종 확인한다. 같은 `git status` 에서 아직 커밋되지 않은 **영속 문서**(`references/local-feature-docs.md` §커밋 분류)를 골라 **docs 커밋 대상**으로 정한다 — 루프 작업물은 고르지 않는다. 실패나 새 결함이면 출하하지 않고 수정→리뷰로 되돌린다.
3. **리뷰용 임시 커밋을 정리한다.** `allowCheckpointCommits` 미확인 값은 §0-B에서 확인한다. 긍정 답변이 없거나 인덱스에 사용자 변경이 섞였으면 멈춘다. HEAD를 **리뷰 통과 체크포인트**로 지정하고 SHA·테스트 증거·docs 커밋 대상을 Progress log에 기록한 뒤 `git reset --soft <슬라이스 base>`를 실행한다. 임시 커밋은 브랜치 이력에서 빠지고 슬라이스 변경은 스테이징 상태로 남는다. 체크포인트 SHA는 reflog와 Progress log에서 확인할 수 있다.
4. **출하 게이트 — 출하 커밋과 완료 확인을 한 번에 묻는다.** 리뷰 판정, 재검증 증거, 슬라이스 파일 목록, docs 커밋 대상, 잔여 위험을 제시한다. 수용기준 중 테스트 기록으로 확인되지 않는 항목(수동 E2E·DB 상태·외부 시스템 확인 등)이 있으면 그 항목을 따로 적는다. API 계약·보안·인프라 위험이 큰 슬라이스에서 `pr-impact-review`가 설치되어 있으면 실행을 한 줄 제안한다(수동 전용 스킬이라 자동 실행 금지).
   - `autoSliceCommit=false`: 여기서 멈추고 **'커밋하고 완료'** 승인을 받는다. 승인 하나가 출하 커밋·docs 커밋·완료 처리를 함께 덮는다. 미확인 항목이 있으면 질문에 적어 사람이 확인한 뒤 승인하게 한다 — 검증은 커밋이 아니라 작업 트리로 한다.
   - `autoSliceCommit=true`: 미확인 항목이 없으면 멈추지 않고 5로 간다. 있으면 `false` 일 때처럼 멈춘다 — 브레인은 확인되지 않은 수용기준 체크박스를 체크하지 않는다.
5. **대조 → 출하 커밋 → 완료**: 커밋 전에 `git write-tree` 가 리뷰 통과 체크포인트의 tree(`git rev-parse <체크포인트>^{tree}`)와 같고, 슬라이스 파일(`git diff --name-only <슬라이스 base> <체크포인트>`)에 unstaged 변경이 없는지(`git diff --quiet -- <그 파일들>`) 확인한다.
   - **같으면** 슬라이스 출하 커밋 1개를 피처 브랜치에 올리고, `git rev-parse HEAD^{tree}` 가 체크포인트 tree 와 같은지 다시 확인한 뒤 수용기준 체크박스 체크 → 슬라이스 `done` 으로 처리한다. 이어서 docs 커밋 대상이 있으면 별도 docs 커밋을 올린다. push·PR 은 만들지 않는다.
   - **다르면**(게이트 중 사람이 슬라이스 파일을 고친 경우) 출하하지 않는다 — 리뷰받지 않은 변경이다. `git reset --soft <리뷰 통과 체크포인트>` 로 체크포인트 이력을 되살리고, 이슈 범위의 사람 수정분만 `checkpoint(<id>): 사람 수정` 커밋으로 올린 뒤, 이슈 `## Comments` 에 그 사실을 적고 `in_review → ready` 로 돌린다. fresh worker 는 수정분의 전체 테스트와 두 축 리뷰만 한다. 왕복 카운트는 올리지 않는다(코드·계획 결함이 아니다).

---

## DONE — 피처 완결 딥 패스 + 통합 브랜치 머지 게이트

> 여러 레포를 바꾼 피처는 아래 1~3 을 레포마다 한다(`references/multi-repo-target.md` §5).

모든 슬라이스가 `done`/`cancelled`면 통합 브랜치 머지 직전에 한 번:

1. **Codex 내장 리뷰 딥 패스(피처 단위 1회)**. full 트랙에서만 독립 Codex 서브에이전트(추론 강도 `high`)가 피처 브랜치 체크아웃에서 `codex exec review -c model_reasoning_effort=high --base <통합 base>`를 실행한다(별도 프로세스라 서브에이전트의 추론 강도를 물려받지 않는다). 실제 코드·AGENTS.md·관련 ADR에 대조한 finding과 기준 SHA를 반환한다. lite는 3단계로 간다.
2. **findings 처리**:
   - 심각(버그/보안) → 해당 슬라이스를 `done → ready`(코드 결함) 또는 `→ needs-info`(계획 결함, §PLAN-DEFECT)로 되돌려 하류 루프 재진입. 왕복 +1. 재구현·재리뷰 후 DONE으로 복귀.
   - 경미/무시 가능 → 이슈 `## Progress log`에 근거 기록 후 진행.
3. **통합 브랜치 머지 게이트(사람)**: 머지 대상 브랜치, 딥 패스 요약, 잔여 위험, **워크스페이스 잔여**를 제시하고 §질문 진행 규칙에 따라 머지 승인을 묻는다. 워크스페이스 잔여 = `git status` 의 미커밋 영속 문서(있으면 docs 커밋 제안)와, 루프 작업물 중 §커밋 분류의 예외 기준에 걸리는 커밋 후보(근거 한 줄씩). 머지 뒤의 루프 작업물 보관과 워크트리 정리는 `wrap-up-worktree` 같은 정리 스킬이 설치되어 있으면 그 스킬을 안내한다. 통합 브랜치 머지·배포는 실 영향 → **절대 자동화 금지**(`autoSliceCommit`와 무관). 사람 승인 후에만 머지.
4. 인덱스 README에 완료 기록 → 종료 리포트.
5. **다른 레포 후속 작업 인계**: `loop-state.md` 의 `후속 레포` 와 이 기능이 바꾼 계약(API·푸시·딥링크 등)에서 후속 작업이 남은 레포를 찾는다. 없으면 건너뛴다. 있으면 §질문 진행 규칙에 따라 **레포마다** 누가 이어서 하는지 묻는다: 직접 이어서 / 다른 개발자에게 / 나중에. 이미 답을 받은 레포는 다시 묻지 않고, 사용자가 이어서 한다고 가정하지 않는다 — 받는 사람에 따라 만드는 문서가 다르다. 답은 `후속 레포` 에 적는다. 레포별 받는 사람을 정한 채로 번들 `<plugin-root>/skills/cross-repo-handoff/SKILL.md` 를 읽고 그 절차로 문서를 만든다. 레포에 자체 인계 스킬이 있으면 그것을 우선하고, 직접 이어서 하는 레포의 시작 문장(`$feature-loop:feature-loop {slug} — 결정 출처: {인계 문서 절대 경로}`)을 함께 넘긴다. "나중에" 는 종료 리포트에 남긴다. 루프 문서가 재료이므로 워크트리를 정리하기 전에 한다.
6. **회고 제안(선택)**: 종료 리포트에 회고를 한 줄 제안하고, 사용자가 요청하면 번들 `<plugin-root>/skills/retro/SKILL.md`를 읽어 수행한다 — 이 루프에서 막혔던 지점을 환경 개선(체크·코딩 표준·스티어링 파일)으로 바꾸는 단계다. 자동 실행하지 않는다(수동 전용 스킬이고, 결과가 환경 변경 제안이라 고르는 건 사람이다). 왕복이 한도에 근접했거나 PLAN-DEFECT·워커 유실이 있었던 루프면 권장한다고 함께 밝힌다.

---

## 사람 게이트 (전부 진짜 판단 — 자동 통과 금지)

- **lite 계획 승인**(§LITE 2) · **리뷰용 임시 커밋 승인과 `autoSliceCommit` 설정**(§0-B) · **그릴링**(전부 사람) · **슬라이스 승인**(to-tickets) · **영속 문서 docs 커밋 승인**(§HANDOFF 2) · **슬라이스 출하**(출하 커밋+완료 확인 한 번; `autoSliceCommit=true`면 테스트로 확인되지 않는 수용기준이 있을 때만) · **통합 브랜치 머지**(DONE) · **후속 레포를 이어서 맡을 사람**(§DONE 5) · **PLAN-DEFECT 재계획** · **왕복 한도 하드스톱** · **배포/외부 부수효과 이슈의 실행 직전 승인**(대상·명령·커밋 제시 후 명시 승인 — 승인은 그 1회 실행에만 유효).
- 자동 진행 허용: `ready` 슬라이스 IMPLEMENT, 변경 범위 stage, 승인 범위의 체크포인트 커밋, worker 의 두 축 리뷰 실행과 브레인의 판정, 리뷰 finding 수정·재리뷰, 전체 재검증, §DONE `code-review` 딥 패스 실행, (`autoSliceCommit=true`일 때) 슬라이스 출하 커밋과 완료 처리.
- 출하 커밋은 push 되지 않은 피처 브랜치 커밋이라 배포되지 않는다 → 출하 게이트는 "줄일 수 있는" 게이트라 토글 대상. **통합 브랜치 머지·배포는 실 영향 → 절대 자동화 금지.**

## PLAN-DEFECT 역류 계약

계획 결함 발견 시 임의 우회 금지. grep 가능한 구조화 코멘트를 이슈 파일 `## Comments`에 append하고 `status: needs-info`로. 템플릿: `references/plan-defect-template.md`. 작성=worker(구현 중) 또는 브레인(두 축 보고 판정 시). 소비=이 스킬 REPLAN.

## HANDOFF — 상류 은퇴 시 하류 부트스트랩 프롬프트

ISSUES 승인·발행 직후, 상류 세션의 마지막 행동:
1. `loop-state.md` 시드(§0-A 상류 배선 + `grill: done` 기록 유지 + 슬라이스 목록 `ready`/`blocked` + phase=IMPLEMENT-ready + 왕복 0). **하류 배선과 토글은 여기서 정하지 않는다** — 하류 첫 진입의 §0-B 가 그 시점 상황을 보고 정한다.
2. **영속 문서 docs 커밋** (ISSUES에서 별도 질문으로 docs 커밋을 승인받은 경우만): 홈 레포에서
   - **작업 위치 확인**: 시작 위치에서 확보한 피처 워크트리와 브랜치에서 수행한다.
   - **커밋**: `references/local-feature-docs.md` §커밋 분류의 영속 문서(이 기능이 만들거나 고친 ADR·`GLOSSARY.md`·`prd.md`·`design.md`)만 stage 해 docs 커밋 1개로 올린다. 루프 작업물은 stage 하지 않는다. push 하지 않는다.
   - 커밋 직후 `git show --stat HEAD` 로 대조하고, 피처 브랜치와 커밋 SHA 를 `loop-state.md` 배선에 적는다.
   - 승인이 없으면 건너뛴다 — 영속 문서는 첫 슬라이스 출하 게이트(§REVIEW 출하 절차)가 올린다.
3. **얇은** 하류 부트스트랩 프롬프트를 사용자에게 출력(설계 전문 재삽입 금지 — 다 이슈 파일에 있음) + 워크스페이스 `handoff.md`로 저장. 템플릿: `references/handoff-prompt-template.md`.
4. **같은 피처 워크트리에서 새 세션**을 열고 이 프롬프트를 붙여넣도록 안내한다.

## 하네스 규칙 준수

- **자동 커밋/푸시 금지**(사람 명시 요청). `autoSliceCommit=true`는 해당 기능 범위의 슬라이스 출하 커밋(push 없음)에 대한 명시 승인 기록이다. worker의 체크포인트 커밋은 §0-B의 명시 승인 범위를 따르며 출하 게이트에서 푼다. 피처/통합 브랜치 머지·배포는 별도 사람 게이트이며 자동화하지 않는다.
- **리뷰 자동 실행은 두 지점뿐이다**(사용자의 스킬 실행 요청 범위): (1) 슬라이스마다 worker 가 Matt `code-review` 절차를 Read 로 1회 수행(왕복 시 재실행), (2) §DONE 의 `codex exec review` 딥 패스 1회. 이 밖에서는 리뷰 계열 스킬(내장 `/code-review`·`/review`·`/security-review`, `pr-impact-review` 등)을 자동 호출하지 않는다.
- **기존 테스트 변경은 레포 승인 절차를 따른다. 마이그레이션/API 계약/scaffold 수정·비밀 커밋·비즈니스 로직 추측은 금지한다.** AIDEV- 앵커 삭제 금지.
