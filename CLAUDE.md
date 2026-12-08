# hq-plugin

nodemill hq 업무툴의 Claude 플러그인 **원본** 이자 공개 마켓플레이스 (`nodemill-ai/hq-plugin`, PUBLIC). 구성원은 claude.ai `Add marketplace` 로 이 레포를 추가한다 — 비밀 · 키 · 구성원 정보를 절대 넣지 않는다 (서버는 OAuth 로그인한 구성원에게만 응답).

## 구조
- `.claude-plugin/marketplace.json` (이름 `nodemill`, 플러그인 `hq` → `./plugin`) · `plugin/` (`.claude-plugin/plugin.json` · `.mcp.json` · `skills/<name>/SKILL.md` · `README.md` = 사용자 설치 문서).
- `.mcp.json` 은 프로덕션 `https://hq.nodemill.ai/api/mcp` 만, 헤더 없음 (OAuth). 로컬 dev 서버 연결은 `plugin/README.md § 개발자 메모`.

## 검증
- `scripts/check.sh` = 소개문 · 본문 · 프런트매터 검사 (`scripts/check-skills.py` — 한도는 rule `.claude/rules/skills.md` · 프런트매터 키는 `name` · `description` · `license` · `compatibility` · `metadata` · `allowed-tools` 만 (claude.ai 가 그 외 키를 거부)) → `claude plugin validate plugin` → `claude plugin validate .`. push 하면 `.githooks/pre-push` 가 돌리고 실패하면 push 를 막는다 — clone 마다 한 번 `git config core.hooksPath .githooks` (worktree 는 따로 필요 없다). 검사 자체의 시험 = `python3 scripts/check-skills.test.py`.
- 로컬 검토: `claude --plugin-dir ./plugin`. 로컬 경로를 마켓플레이스로 추가하지 않는다 (이 Mac 의 `hq@nodemill` 이 그 폴더를 가리키게 바뀐다 · 되돌리기는 `plugin/README.md § 개발자 메모`).

## 규칙
- 스킬이 부르는 MCP 도구 이름 · 인자는 hq 레포 `server/mcp/server.ts` (`MCP_TOOL_NAMES`) 가 원본 — hq 에서 도구를 바꾸면 여기 스킬도 같이 고친다.
- 버전은 `plugin/.claude-plugin/plugin.json` 의 `version` — 사용자에게 보이는 변경마다 올린다. main 에 push 하면 "Sync automatically" 켠 계정에 자동 반영 (꺼진 계정은 claude.ai 에서 수동 업데이트). Claude Code 세션의 스킬 목록은 시작 때 스냅샷 — 올린 뒤 새 세션에서 확인한다 (nodemill 하네스가 이 스킬 절차에 기댄다).
