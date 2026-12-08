---
name: plugin-check
description: Use when checking, locally reviewing or releasing a change to the hq plugin in this repo — running scripts/check.sh, trying skills with claude --plugin-dir, bumping the version and confirming the new skills after push. Trigger on 플러그인 검사 · check.sh · 로컬 검토 · plugin-dir · 버전 올리기 · 플러그인 배포 · 바뀐 스킬 확인 in hq-plugin.
origin: nodemill (2026-12-08 · hq-plugin `CLAUDE.md` 의 검증 절과 버전 줄에서 옮김)
---

# 플러그인 검사 · 로컬 검토 · 배포

## 검사와 로컬 검토
- push 전 검사 = `scripts/check.sh`. push 하면 `.githooks/pre-push` 가 돌리고 실패하면 push 를 막는다. 새로 clone 한 곳에서는 `git config core.hooksPath .githooks` 를 한 번 해야 훅이 돈다. 이 레포의 worktree 는 메인 체크아웃의 git 설정을 함께 쓰므로 다시 하지 않아도 된다. `scripts/check-skills.py` 를 고치면 `python3 scripts/check-skills.test.py` 도 돌린다.
- 로컬 검토는 `claude --plugin-dir ./plugin` 으로 그 세션에서만 한다. 레포 폴더를 `/plugin marketplace add <경로>` 로 추가하지 않는다 — 이 Mac 에 이 레포를 등록해 둔 `nodemill` 마켓플레이스가 그 폴더를 가리키게 바뀌어 모든 세션이 검토본을 읽는다 (되돌리기 = `plugin/README.md § 개발자 메모`).

## 버전을 올린 뒤
- main 에 push 하면 claude.ai 플러그인 설정의 "Sync automatically" 를 켠 계정은 자동으로 받고, 끈 계정은 그 사람이 claude.ai 에서 업데이트한다. Claude Code 세션은 스킬 목록을 시작 때 읽어 두므로, push 하고 이 Mac 의 설치본을 새 버전으로 업데이트한 뒤 (`plugin/README.md § 개발자 메모`) 새 세션에서 바뀐 스킬을 확인한다.
