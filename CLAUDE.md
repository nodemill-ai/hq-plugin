# hq-plugin

nodemill 업무툴 hq 의 Claude 플러그인 원본이자 공개 마켓플레이스 (`nodemill-ai/hq-plugin`) 다. 공개 레포라 누구나 읽으므로 커밋하는 모든 파일 (스킬 · 시험 케이스 · 문서) 에 비밀값 · 키 · 구성원 정보 (이름 · 이메일) 를 넣지 않는다. 인증은 OAuth 라 플러그인에 키가 필요 없다 — `plugin/.mcp.json` 에는 프로덕션 주소만 두고 헤더를 달지 않는다.

## 규칙
- 스킬이 부르는 MCP 도구 이름과 인자의 원본은 hq 레포 (이 레포 메인 체크아웃과 같은 상위 폴더의 `hq/`) `server/mcp/server.ts` (`MCP_TOOL_NAMES`) 다. hq 에서 도구를 바꾸는 작업 안에서 여기 스킬도 함께 고친다 (레포가 달라 커밋은 따로다).
- `plugin/` 아래를 바꿔 구성원이 설치해 받는 스킬이나 설정이 달라지면 `plugin/.claude-plugin/plugin.json` 의 `version` 을 올린다.
