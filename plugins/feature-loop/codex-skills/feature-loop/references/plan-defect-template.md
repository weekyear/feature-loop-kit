# PLAN-DEFECT 코멘트 템플릿

구현/리뷰 중 계획 결함 발견 시 해당 이슈 파일의 `## Comments`에 아래 형식으로 append하고
frontmatter `status`를 `needs-info`로. grep 가능하도록 첫 줄은 반드시 `PLAN-DEFECT`.

```
PLAN-DEFECT <YYYY-MM-DD HH:MM TZ>
가정: <PRD/이슈/ADR가 전제한 것>
실제: <코드/시스템에서 관측된 사실>
영향: <이 슬라이스가 왜 계획대로 안 되는지>
옵션: (a) ...  (b) ...   — 상류 판단 필요
근거: <파일/커밋/테스트 출력 등 증거>
```

- 작성: worker(구현 중) 또는 브레인(두 축 리뷰 보고 판정 시).
- 소비: `$feature-loop:feature-loop`의 REPLAN 페이즈 — ADR/GLOSSARY.md/PRD/영향 슬라이스 이슈를 고치고, 영향 슬라이스만 `ready`로 복귀. 결정은 새 ADR로 기록.
- 임의 우회 금지: 이 신호 없이 worker가 조용히 계획을 재해석하면 표류한다.
