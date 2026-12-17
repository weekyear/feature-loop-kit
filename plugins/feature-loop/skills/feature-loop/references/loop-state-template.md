# Loop State — <feature-slug>

> 사람이 읽는 캐시. 정본은 이슈 파일 frontmatter + ADR (우선순위: frontmatter > 인덱스 README > 이 파일).
> 하류는 무상태 — 매 호출 이 파일 + `issues/` 에서 재구성한다.

## 배선 (레포 특화)

> 로컬 문서 규칙·워크스페이스·ID PREFIX·ADR·글로서리·target 매핑 = §0-A(상류 첫 호출).
> 빌드·테스트·(HANDOFF 가 비워 둔 경우의) 피처 브랜치·implementer·dispatch·아래 설정의 autoSliceCommit = §0-B(하류 첫 진입). HANDOFF 시점엔 비워 둔다.

- 로컬 문서 규칙: `<plugin-root>/skills/feature-loop/references/local-feature-docs.md`
- 워크스페이스: docs/ai-dev/<slug>/   # 고정 규약, 없으면 스킬이 mkdir -p 로 생성. prd.md·issues/·이 파일·handoff.md·보조 노트가 여기 산다
- 이슈 ID PREFIX: <예: CGP>
- ADR 디렉토리: docs/adr/
- 글로서리: <발견된 파일 — `GLOSSARY.md` | 레거시 `CONTEXT.md`(전환 전)>
- 빌드: <예: scripts/quick-build.sh>
- 테스트: <예: dotnet test ...>
- 피처 브랜치: feature/<slug>   # HANDOFF docs 커밋 때 만들었으면 여기 적힌다
- 상류 docs 커밋: <SHA | 미커밋 — 첫 슬라이스 출하 게이트에서 올림>
- implementer: claude  # claude(worker=격리된 Claude pane 세션/서브에이전트, 기본) | codex(worker=Codex, 옵트인)
                       #   claude 일 때 워커 모델은 opus 고정 — pane 은 `claude --model opus`,
                       #   서브에이전트는 Agent 툴 model:"opus". 별칭이라 최신 Opus 세대를 자동으로 따라간다
                       #   리뷰어는 worker 가 띄우는 Standards·Spec 두 fresh 서브에이전트(worker 와 같은 엔진·모델 티어)
- dispatch: subagent   # subagent(Agent 툴, 기본) | pane(Orca 터미널 + orchestration task/worker_done, 옵트인)
                       #   implementer와 직교 — 엔진(누가 구현) × 채널(어떻게 전달·감독). §IMPLEMENT에만 적용
                       #   STATE·DONE은 이 값과 무관하게 언제나 서브에이전트, REVIEW 는 브레인 판정만(리뷰어는 worker 안에서 실행)
                       #   시드 때 기본값에 흘려보내지 말고 명시적으로 정한다 — pane 을 고르는 근거는 둘뿐:
                       #     (a) 사람이 지켜보며 중간에 방향을 틀어야 함  (b) 명세 모호성이 높아 ask/reply 로 왕복을 아낌
                       #     "장시간이니까 pane" 은 근거가 아니다(워커 pane 을 브레인과 함께 닫으면 생존 이점이 없다)
                       #   pane 을 고른 슬라이스가 있으면 여기에 그 id 를 함께 적는다
                       #   pane 인데 orchestration 미활성이면 subagent 로 되돌리고 그 사실을 아래 '마지막 액션'에 기록

## target 매핑 (멀티레포/멀티영역 기능일 때만)

| target | repo 경로 | 작업 브랜치 | 검증 명령 |
|---|---|---|---|
| backend | <절대경로> | feature/<slug> | scripts/quick-build.sh |
| frontend | <절대경로> | <브랜치> | pnpm webview build |

## 설정

- autoSliceCommit: false   # §0-B 에서 사람에게 묻는다. false 면 출하 게이트('커밋하고 완료') 승인 한 번으로 출하 커밋+완료. true 면 리뷰·재검증 통과 시 출하 커밋+완료 자동(테스트로 확인 안 되는 수용기준이 있으면 그 슬라이스만 멈춤). worker 체크포인트 커밋은 이 토글과 무관. push·PR 없음, dev 머지·배포는 절대 자동 아님
- roundTripLimit: 3       # 슬라이스별 왕복 한도 — 초과 시 하드스톱 + 사람 에스컬레이션

## 상태

- track: <lite | full>   # §-1 이 고른다. 없으면 full(구 루프). 승급하면 full 로 바꾸고 마지막 액션에 사유
- plan: <미승인 | approved (YYYY-MM-DD)>   # lite 전용 — §LITE 2 승인 게이트 통과 기록
- 현재 페이즈: <LITE-PLAN|GRILL|PRD|ISSUES|IMPLEMENT|REVIEW|REPLAN|DONE>
- grill: <미완 | done (YYYY-MM-DD, ADR <번호 목록 | 없음>, 글로서리 <갱신 | 무변경>[, 출처: wayfinder 지도 <링크>])>   # DECIDE 의 GRILL/PRD 판정 근거. 사람이 공유된 이해를 확인한 시점에만 done
- 마지막 액션: <한 줄, 절대시각>
- 이전 액션: <최근 3줄까지. 더 오래된 사실은 이슈 Progress log 가 정본>
  <!-- dispatch: subagent 슬라이스 도중 브레인 컨텍스트 압축이 일어났다면 그 사실과 완료 알림 수신 여부를
       여기에 반드시 남긴다 — 압축이 백그라운드 서브에이전트를 죽이는지는 아직 미실측이라 이 관측이 데이터다 -->

## 슬라이스

| id | 제목 | status | target | 슬라이스 base | 출하 커밋 | 왕복 |
|----|------|--------|--------|----------|------|------|
| <PREFIX>-001 | ... | ready | backend | - | - | 0 |
