---
name: schedule
description: 회사 캘린더 일정을 잡고 옮기고 취소하고 조회한다. "목요일 3시 가나 미팅", "내일 미팅 옮겨 줘", "이번 주 일정", "휴가 등록" 이라고 할 때.
---

# 일정 (hq 캘린더)

hq 일정 도구 (`listEvents` · `createEvent` · `updateEvent` · `deleteEvent`) 로만 한다. Google 캘린더 커넥터는 쓰지 않는다 (hq 와 이어져 있지 않다).

## 조회 — "이번 주 일정"
1. `listEvents { from, to }` (`YYYY-MM-DD` · 최대 62일) → 날짜별 `시각 제목 (장소)` · 종일 = "종일" · `meeting` 이 있으면 "회의록 있음" · `hq.tentative` = "잠정".

## 만들기 — "목요일 3시 가나 미팅 잡아 줘"
1. 날짜 · 시각 확정 (다가오는 요일 · 끝 시각 없으면 1시간). 고객사는 `listCustomers` 표기로. 함께할 사람을 말했으면 `listMembers` 로 id.
2. 제목: 사외 `<고객사> <주제>` (`가나금속 ERP 1차 시연`) · 사내 `<주제>` · 개인 `<휴가|외근> — <이름>`. **사외 = 외부 고객이 실제로 참석하는 미팅만** — 고객 일이라도 우리끼리 논의하면 사내 (`<주제>` · 예 `다라상사 홈페이지 초기 스펙 논의`). 미팅이면 시각을 정해 잡는다 — **종일 일정에는 시각을 정하기 전까지 안건을 적을 수 없다**.
3. 한 줄 확인: "11월 6일 (목) 15:00–16:00 · 가나금속 미팅 — 만들까요?"
4. `createEvent { title, startDate, startTime, endTime, location?, memberIds? }` — 종일 = 시간 없이 (여러 날 = `endDate`) · 매주 = `repeat: "weekly"` (+ `repeatUntil`) · 회사의 큰 일정 ("베타 4~5월", "부산 합류 대략 3월") = 종일 + `showInYear: true` (날짜가 대략이면 `tentative: true`).
5. 보고 + `https://hq.nodemill.ai/calendar?month=YYYY-MM&day=YYYY-MM-DD`. 시간 일정은 시작 10~15분 전에 함께 (없으면 전원) 에게 알림이 간다.

## 옮기기 · 취소
1. `listEvents` 로 대상 1개 확정 (여럿이면 고르게) → `hq.eventId`.
2. 반복 일정이면 "이번만 / 반복 전체" 를 묻는다. 이번만 옮기기 = `deleteEvent { eventId, date }` + `createEvent` (반복 없이) · 이번만 취소 = `deleteEvent { eventId, date }` · 전체 = `updateEvent` / `deleteEvent { eventId }` · 이후 그만 = `updateEvent { repeatUntil }`.
3. 한 줄 확인 → 실행.

## 예
"내일 미팅 4시로" → `listEvents` (11-05) → "11월 5일 (목) 가나금속 미팅 15:00 → 16:00–17:00 로 옮길까요?" → `updateEvent { eventId, startTime: "16:00", endTime: "17:00" }`

## 규칙
- 확인 전에 만들지 · 고치지 · 지우지 않는다.
- 반복 일정의 한 번만 바꿀 때 `updateEvent` 를 쓰지 않는다 (반복 전체가 바뀐다).
- 안건 · 회의록은 `meeting` 스킬 — 안건 적기 = hq 미팅 화면 ("다가오는 미팅" · 캘린더 일정 상세 "안건 적기") 또는 `addMeetingAgenda { eventId }` (`listEvents` 의 `id`).
- 공통: id 는 조회로만 얻는다 · 401 · 연결 오류 = "hq 다시 로그인 (Code `/mcp` · claude.ai 플러그인 Connectors 탭)" 안내 후 멈춤 · 결과 JSON 을 붙이지 않는다.
