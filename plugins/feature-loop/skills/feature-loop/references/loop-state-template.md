# Loop State — <feature-slug>

> 사람이 읽는 캐시. 정본은 이슈 파일 frontmatter + ADR (우선순위: frontmatter > 인덱스 README > 이 파일).
> 하류는 무상태 — 매 호출 이 파일 + `issues/` 에서 재구성한다.

## 배선 (레포 특화)

> 로컬 문서 규칙·워크스페이스·ID PREFIX·ADR·글로서리·통합 브랜치와 base·target 매핑 = §0-A(상류 첫 호출).
> 빌드·테스트·(HANDOFF 가 비워 둔 경우의) 피처 브랜치·아래 승인 설정 = §0-B(하류 첫 진입). HANDOFF 시점엔 비워 둔다.

- 로컬 문서 규칙: `<plugin-root>/skills/feature-loop/references/local-feature-docs.md`
- 워크스페이스: docs/ai-dev/<slug>/   # 고정 규약, 없으면 스킬이 mkdir -p 로 생성. prd.md·issues/·이 파일·handoff.md·보조 노트가 여기 산다
- 이슈 ID PREFIX: <예: FEAT>
- ADR 디렉토리: docs/adr/
- 글로서리: <발견된 파일 — `GLOSSARY.md` | 레거시 `CONTEXT.md`(전환 전)>
- 빌드: <예: scripts/quick-build.sh>
- 테스트: <예: dotnet test ...>
- 피처 브랜치: feature/<slug>   # HANDOFF docs 커밋 때 만들었으면 여기 적힌다
- 통합 브랜치: <레포에서 확인한 머지 대상 브랜치>
- 통합 base: <비교 및 피처 브랜치 생성에 쓸 Git ref>
- 상류 docs 커밋: <SHA | 미커밋 — 첫 슬라이스 출하 게이트에서 올림>
- 후속 레포: <없음 | 레포 → 직접 | 다른 개발자 | 나중에 | 미확인 · 문서 경로>   # 이 루프에서 고치지 않고 넘길 레포(§DONE 5)

## target 매핑 (멀티레포/멀티영역 기능일 때만)

| target | repo 경로 | 작업 브랜치 | 검증 명령 |
|---|---|---|---|
| backend | <절대경로> | feature/<slug> | scripts/quick-build.sh |
| frontend | <절대경로> | <브랜치> | npm run build |

### target 규칙 (홈이 아닌 target 마다 — `references/multi-repo-target.md` §1)

- <target>: 변경 승인 <미확인 | 승인 (<날짜>, 임시 커밋·정리 포함)> · autoSliceCommit <true | false> · 통합 base <origin/dev> · 워크트리 <절대 경로>
  - 지침·Git·도구·선례: <경로 — 적용 범위 한 줄>
  - 자동 검사: <훅 → 대신 실행할 명령 | 해당 없음과 이유>
  - 복사한 로컬 파일: <경로 | 없음> · 머지 시 자동 배포: <워크플로 → 대상 | 없음>

## 설정

- allowCheckpointCommits: <미확인 | 승인 (<날짜>) | 거절 (<날짜>)>   # §0-B 리뷰용 임시 커밋 생성·정리 답변
- autoSliceCommit: <미확인 | true | false>   # §0-B 에서 사람에게 묻는다. false 면 출하 게이트('커밋하고 완료') 승인 한 번으로 출하 커밋+완료. true 면 리뷰·재검증 통과 시 출하 커밋+완료 자동(테스트로 확인 안 되는 수용기준이 있으면 그 슬라이스만 멈춤). worker 체크포인트 커밋은 이 토글과 무관. push·PR 없음, 통합 브랜치 머지·배포는 절대 자동 아님
- roundTripLimit: 3       # 슬라이스별 왕복 한도 — 초과 시 하드스톱 + 사람 에스컬레이션

## 상태

- track: <lite | full>   # §-1 이 고른다. 없으면 full(구 루프). 승급하면 full 로 바꾸고 마지막 액션에 사유
- plan: <미승인 | approved (YYYY-MM-DD)>   # lite 전용 — §LITE 2 승인 게이트 통과 기록
- 현재 페이즈: <LITE-PLAN|GRILL|PRD|ISSUES|IMPLEMENT|REVIEW|REPLAN|DONE>
- grill: <미완 | done (YYYY-MM-DD, ADR <번호 목록 | 없음>, 글로서리 <갱신 | 무변경>[, 출처: <결정 문서 링크>])>   # DECIDE 의 GRILL/PRD 판정 근거. 사람이 공유된 이해를 확인한 시점에만 done
- 마지막 액션: <한 줄, 절대시각>
- 이전 액션: <최근 3줄까지. 더 오래된 사실은 이슈 Progress log 가 정본>
- 활성 worker: none  # 실행 중에는 이슈 ID, 서브에이전트 ID, 시작 시각, 모델 티어, effort와 고른 근거를 기록하고 완료 결과를 이슈에 남긴 뒤 지운다.

## 슬라이스

| id | 제목 | status | target | 슬라이스 base | 출하 커밋 | 왕복 |
|----|------|--------|--------|----------|------|------|
| <PREFIX>-001 | ... | ready | backend | - | - | 0 |
