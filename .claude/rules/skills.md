---
paths:
  - "plugin/skills/**"
  - "plugin/.claude-plugin/**"
  - ".claude-plugin/**"
  - "evals/**"
  - "scripts/check-skills*.py"
---

# 스킬 작성 — 플러그인 skill · 소개문 · 발동 시험

> 글자 한도, 할 말 (따옴표 문구) 개수, 프런트매터 허용 키는 `scripts/check-skills.py` 머리의 상수가 원본이고, 어기면 push 때 `scripts/check.sh` 가 한도와 함께 FAIL 을 찍는다. 스킬 본문 모양, 「공통:」 줄, 발동 시험은 검사 밖이라 손으로 지킨다.

- 스킬 소개문 (`description`) 은 한 줄 평문으로, 무엇을 하는지 한 문장 (마침표) 뒤에 사용자가 할 말 (`"…"`) 을 두고 `라고 할 때.` 로 맺는다. 도구 이름과 절차는 본문에만 쓴다 — 소개문에 절차를 요약하면 모델이 본문을 안 읽고 요약을 따른다. 소개문은 세션마다 목록에 실리니 기능을 더해도 늘리지 않고 할 말을 바꾼다.
- 플러그인 소개문 (`plugin.json` 과 `marketplace.json` 에 같은 글) 은 한두 문장으로 쓰고 스킬 · 도구를 나열하지 않는다.
- 스킬 본문은 목적 한 줄, 번호 붙인 절차, 사용 예 하나, 「한다 / 하지 않는다」 꼴 규칙 다섯 개 이하 순서다. compaction 뒤에는 스킬마다 앞부분만 남으니 갈래가 여럿이면 `references/` 파일로 나누고 본문 맨 앞에 「요청 → 읽을 파일」 표를 둔다 (예: `meeting`). 배경 · 이유 · 예외 · 실측 기록도 `references/` 로 빼고 본문엔 링크 한 줄만 둔다.
- 공통 규칙은 스킬마다 규칙 끝 「공통:」 한 줄로 `briefing` 의 그 줄에서 그 스킬에 맞는 항목을 복사한다. claude.ai 는 스킬을 폴더 단위로 올려 다른 스킬 폴더를 읽는다는 보장이 없다.
- 발동 시험은 스킬 소개문을 바꾸는 커밋 전에 레포 최상위에서 손으로 돌린다 (구독 사용량을 쓴다): `claude plugin eval . --trust-plugin --no-publish --ablation none --runs 1 -j 4 --model claude-opus-5-5 --threshold 0 --json <결과 파일>` → `aggregates.overallScore` 가 1 (모든 케이스 통과) 이어야 한다. `--threshold 0` 이면 `casesPassed` 는 늘 전체 수라 보지 않는다. 떨어진 케이스만 `--case <케이스> --runs 3` 으로 다시 돈다.
- 케이스 폴더 `evals/<케이스>/` 의 `prompt.md` 가 켜져야 할 말이고, `none-*` 폴더는 어떤 스킬도 안 켜져야 할 말이다. hq 도구는 이름만 흉내 낸다 (`evals/mocks/hq/_server.md`) — 실제 도구 설명에 고객사 이름이 있어 공개 레포에 올리지 않는다. 케이스 문구에도 실제 고객사 · 구성원 이름을 쓰지 않는다.
