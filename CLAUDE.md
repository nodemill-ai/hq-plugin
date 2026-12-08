# hq-plugin

nodemill 업무툴 hq 의 Claude 플러그인 원본이자 공개 마켓플레이스 (`nodemill-ai/hq-plugin`) 다. 공개 레포라 누구나 읽으므로 커밋하는 모든 파일 (스킬 · 시험 케이스 · 문서) 에 비밀값 · 키 · 구성원 정보 (이름 · 이메일) 를 넣지 않는다. 인증은 OAuth 라 플러그인에 키가 필요 없다 — `plugin/.mcp.json` 에는 프로덕션 주소만 두고 헤더를 달지 않는다.

## 검증
- 올리기 전 검사 = `scripts/check.sh`. push 하면 `.githooks/pre-push` 가 돌리고 실패하면 push 를 막는다. 새로 clone 한 곳에서는 `git config core.hooksPath .githooks` 를 한 번 해야 훅이 돈다. 이 레포의 worktree 는 메인 체크아웃의 git 설정을 함께 쓰므로 다시 하지 않아도 된다. `scripts/check-skills.py` 를 고치면 `python3 scripts/check-skills.test.py` 도 돌린다.
- 로컬 검토는 `claude --plugin-dir ./plugin` 으로 그 세션에서만 한다. 레포 폴더를 `/plugin marketplace add <경로>` 로 추가하지 않는다 — 이 Mac 에 이 레포를 등록해 둔 `nodemill` 마켓플레이스가 그 폴더를 가리키게 바뀌어 모든 세션이 검토본을 읽는다 (되돌리기 = `plugin/README.md § 개발자 메모`).

## 규칙
- 스킬이 부르는 MCP 도구 이름과 인자의 원본은 hq 레포 (이 레포 메인 체크아웃과 같은 상위 폴더의 `hq/`) `server/mcp/server.ts` (`MCP_TOOL_NAMES`) 다. hq 에서 도구를 바꾸는 작업 안에서 여기 스킬도 함께 고친다 (레포가 달라 커밋은 따로다).
- `plugin/` 아래를 바꿔 구성원이 설치해 받는 스킬이나 설정이 달라지면 `plugin/.claude-plugin/plugin.json` 의 `version` 을 올린다. main 에 push 하면 claude.ai 플러그인 설정의 "Sync automatically" 를 켠 계정은 자동으로 받고, 끈 계정은 그 사람이 claude.ai 에서 업데이트한다. Claude Code 세션은 스킬 목록을 시작 때 읽어 두므로, push 하고 이 Mac 의 설치본을 새 버전으로 업데이트한 뒤 (`plugin/README.md § 개발자 메모`) 새 세션에서 바뀐 스킬을 확인한다.
