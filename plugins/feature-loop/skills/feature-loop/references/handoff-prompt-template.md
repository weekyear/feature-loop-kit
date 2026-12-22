# 하류 부트스트랩 프롬프트 템플릿

상류 세션(grill→prd→issues)이 은퇴할 때 출력 + 워크스페이스에 `handoff.md`로 저장.
**얇게 유지** — 설계 전문을 다시 넣지 않는다. 하류는 무상태라 이슈 파일/ADR/loop-state.md에서 재구성한다.

```
/feature-loop <slug>

[상류 완료 — 하류 부트스트랩]
- PRD: docs/ai-dev/<slug>/prd.md 발행됨
- 슬라이스: <PREFIX>-001 ~ <PREFIX>-NNN (issues/README.md 인덱스 참조; 시작 가능분은 ready, 나머지 blocked)
- loop-state.md: docs/ai-dev/<slug>/loop-state.md 시드 완료
- 피처 브랜치·상류 docs 커밋: <feature/<slug> @ <SHA> | 미커밋 — 첫 슬라이스 출하 게이트에서 올림>
- 하류 배선·토글: 아직 정하지 않음 — 하류 첫 진입에서 §0-B 가 정한다(빌드·테스트 명령, 피처 브랜치, 통합 브랜치와 base 확인, 리뷰용 임시 커밋 승인, autoSliceCommit 질문)
- 하류 권장 모델(브레인): 최상위 추론 티어의 **최신** 모델 (별칭으로 고름 — `opus` 또는 `fable`. 버전 문자열 쓰지 말 것)
- 하류 권장 effort(브레인): `medium` — `/effort`에서 고르고 `s`로 이번 세션에만 적용한다. worker·reviewer의 effort는 스킬이 §EFFORT로 따로 지정한다
- 슬라이스 출하 순서: 구현(implement 골격, tdd) → 전체 테스트 → 의도 파일 체크포인트 커밋 → worker 의 두 축 리뷰(Matt code-review, 리뷰 base..HEAD) → 브레인 판정 → 수정 체크포인트 커밋·수정분 재리뷰 → (코드가 바뀌었으면) 전체 재검증 → 최종 diff 확인 → reset --soft 로 슬라이스를 작업 트리에 되돌림 → 출하 게이트(autoSliceCommit=false 면 사람의 '커밋하고 완료' 승인 한 번) → 출하 커밋 1개·tree 해시 대조(미커밋 영속 문서는 별도 docs 커밋, push·PR 없음) → 완료

새 세션을 열고 위 명령을 붙여넣어라. 하류 루프가 STATE(서브에이전트)로 상태를 재구성한 뒤,
IMPLEMENT부터 이어간다. 상세 스펙/제약은 전부 이슈 파일 + ADR에 있다(여기 재삽입 금지).
```

주: **모델 버전 문자열을 이 프롬프트에 박지 않는다**(불변식 3). 핸드오프는 며칠~몇 주 뒤에 열릴 수 있어
버전을 적어두면 이미 지난 모델을 권장하게 된다. 별칭(`opus`/`fable`/`sonnet`)은 항상 최신본으로 해석되므로
티어·별칭으로만 쓰고, 실제 선택은 새 세션의 `/model`에서 사람이 한다.

주: 하류 첫 호출은 새 세션이어도 무방(불변식 3). 상류의 그릴링 대화는 이미 PRD/ADR/GLOSSARY.md로 외부화됐다.
