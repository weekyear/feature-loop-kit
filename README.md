# feature-loop-kit

기능 하나를 **계획 → 구현 → 독립 두 축 리뷰 → 출하**까지 굴리는 Claude Code 오케스트레이션 스킬 `feature-loop` 와, 그 스킬이 내부에서 읽어 쓰는 하위 스킬 묶음입니다.

- 규모를 스스로 판정해 **lite**(계획 문서 하나 + 승인 1회) 또는 **full**(grill → spec → tickets) 트랙으로 진행합니다.
- 상태는 GitHub 이슈가 아니라 레포 로컬 `docs/ai-dev/<feature-slug>/` 마크다운에 둡니다. 세션이 끊겨도 같은 slug로 다시 부르면 이어갑니다.
- 슬라이스마다 worker 가 구현하고, 격리된 두 리뷰어(Standards·Spec)가 리뷰하며, 판정과 머지는 사람이 합니다.

## 설치

```bash
claude plugin install feature-loop --marketplace weekyear/feature-loop-kit
```

세션 안에서는 `/plugin marketplace add weekyear/feature-loop-kit` 후 `/plugin install feature-loop@feature-loop-kit`.

## 사용

```
/feature-loop:feature-loop <feature-slug>
```

명시 호출 전용입니다(`disable-model-invocation`). 하위 스킬은 feature-loop 가 플러그인 안의 경로로 직접 읽으므로 따로 설치할 필요가 없습니다.

## 포함된 스킬

| 스킬 | 출처 |
|---|---|
| `feature-loop` | 이 레포 |
| `to-spec`, `to-tickets`, `code-review` | [mattpocock/skills](https://github.com/mattpocock/skills) 를 로컬 문서 워크플로에 맞게 수정 |
| `grill-with-docs`, `grilling`, `domain-modeling`, `implement`, `tdd`, `codebase-design`, `retro`, `writing-for-agents` | mattpocock/skills 원본 그대로 |

mattpocock/skills 는 MIT 라이선스입니다(`plugins/feature-loop/LICENSE-mattpocock-skills`).

## 선택 전제

- **worker 를 별도 터미널(pane)로 띄우는 모드**: Orca 와 그 `orchestration` 스킬이 필요합니다. 없으면 서브에이전트 모드로 진행합니다.
- **Codex worker**: `codex` CLI.

## upstream 동기화

`upstream` 브랜치에 mattpocock/skills 원본을 그대로 두고, `main` 이 그 위에 수정을 얹습니다. 수정 내역은 `git diff upstream -- plugins` 로 봅니다.

```bash
git switch upstream   # 새 upstream 판으로 해당 스킬 폴더를 교체하고 커밋
git switch main && git merge upstream
```

## License

MIT (mattpocock/skills 유래 파일은 해당 라이선스를 따릅니다)
