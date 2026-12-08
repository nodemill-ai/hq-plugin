---
paths:
  - "plugin/skills/**"
  - "plugin/.claude-plugin/**"
  - ".claude-plugin/**"
  - "evals/**"
  - "scripts/check-skills*.py"
---

# 스킬 작성 — 플러그인 skill · 소개문 · 발동 시험

> 스킬 = Claude 가 읽는 지시문. `scripts/check.sh` (`check-skills.py`) 가 검사하는 것 (한도 · 소개문 모양 · `references/` 링크 · 프런트매터 키) 은 push 때 막힌다 — 본문 모양 · 「공통:」 줄 · 발동 시험은 손으로 지킨다.

- `description` = 무엇을 하는지 목적 한 문장 (마침표) + 사용자가 할 말 3~4개 (`"…"`) + `라고 할 때.` — 한 줄 평문 · 140자 이하. 도구 이름 · 절차 · 범위 나열은 쓰지 않고 본문에만 둔다 (소개문에 절차를 요약하면 본문을 안 읽고 요약을 따른다). 기능을 더해도 소개문을 늘리지 않고 할 말을 바꾼다. 소개문은 매 세션 목록에 실린다.
- 플러그인 소개문 (`plugin.json` · `marketplace.json` — 같은 글) = 한두 문장 · 100자 이하 · 스킬 · 도구를 나열하지 않는다.
- 본문: 목적 1줄 → 절차 (번호) → 예 1개 → 규칙 ≤ 5 ("한다 / 하지 않는다" 형). 5,500자 이하 (compaction 뒤 스킬당 앞 5,000 토큰만 남는다) — 갈래가 여러 개면 갈래를 `references/` 파일로 나누고 본문 맨 앞에 「요청 → 읽을 파일」 표를 둔다 (`meeting`). 배경 · 이유 · 예외 사례 · 실측 기록도 `references/` 로 빼고 본문엔 링크 1줄. `references/` 파일은 모두 `SKILL.md` 가 직접 링크한다 (한 단계).
- 공통 규칙 (id 조회로만 · FORBIDDEN · 401 재로그인 · JSON 안 붙이기) 은 각 스킬 규칙 끝 "공통:" 1줄로 복사한다 — 스킬은 claude.ai 에서 폴더 단위로 올라가 다른 스킬 폴더의 파일을 읽는다는 보장이 없다.
- 발동 시험 (소개문을 바꾸는 커밋 전에 손으로 · Opus 1회 = 구독 사용량): `claude plugin eval . --trust-plugin --no-publish --ablation none --runs 1 -j 4 --model claude-opus-5-5 --threshold 0 --json <결과 파일>` → `aggregates.overallScore` 가 1 (전 케이스 통과) 이어야 한다 (`casesPassed` 는 `--threshold 0` 이면 늘 전체 수라 보지 않는다). 떨어진 케이스만 `--case <이름> --runs 3` 으로 다시. 케이스 = `evals/<이름>/` (켜져야 할 말 · 안 켜져야 할 말 `none-*`) · hq 도구는 이름만 모의 (`evals/mocks/hq/_server.md` — 실제 도구 설명은 고객사 이름이 들어 있어 올리지 않는다) · 케이스 문구에도 실제 고객사 · 구성원 이름을 쓰지 않는다.
