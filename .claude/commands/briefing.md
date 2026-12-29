---
description: 오늘 메일 요약 → 일정 후보 → 날씨 → 데일리 브리핑 작성 후 Notion 브리핑 DB에 기록
---

# briefing

사용자가 이 명령을 입력하면 아래 절차를 실행합니다. 자동 실행은 하지 않으며, 사용자가 시킬 때만 진행합니다.
이 명령은 **메일 요약 DB 적재**와 **브리핑 DB 기록(같은 날짜는 덮어쓰기)** 을 사용자가 미리 승인한 것입니다.
일정 등록·수정·삭제와 메일 발송은 승인 대상이며, 이 명령에 포함되지 않습니다.

지침: `ai_agent/workspace/01_Daily_Briefing/Skill/daily_briefing.md` (먼저 읽고 따릅니다. 하위 지침: `skill_email.md`, `Calendar_Manager.md`, `weather_check.md`)

## 절차

1. **메일 수집·요약**: `.claude/commands/email/summary/daily.md` 절차를 그대로 실행합니다.
2. **일정 후보 정리**: 메일에서 일정으로 보이는 건을 `Calendar_Manager.md` 형식으로 정리해 보고하고 **등록 승인을 요청**합니다.
   - 승인 전에는 등록하지 않습니다. 승인된 건만 `notion_calendar.mjs` / `calendar_manager.mjs` 규칙(등록 위치 미지정 시 구글·노션 둘 다)으로 등록합니다.
3. **일정 조회**: 오늘 날짜로 `node ai_agent/config/notion_calendar.mjs list <오늘> <오늘>`, `node ai_agent/config/calendar_manager.mjs list <오늘> <오늘>`을 실행합니다.
4. **날씨 조회**: `node ai_agent/config/weather_check.mjs brief <오늘>`을 실행합니다. 실제 응답만 사용합니다.
5. **브리핑 작성**: `daily_briefing.md` 5~10장에 따라 시간 충돌·이동 시간, 날씨 연계 준비물·주의사항을 반영해 작성합니다. 영문은 한글로 번역합니다.
6. **노션 기록**: `node ai_agent/config/briefing_notion.mjs save '<json>'`로 먼저 신규/덮어쓰기를 점검한 뒤 `--confirm`을 붙여 기록합니다. (같은 날짜가 2건 이상이면 중단하고 보고)
7. **보고**: 핵심 3줄 요약 → 브리핑 본문(보고 양식) → 실패·확인 필요 사항 순으로 보고합니다.
   - 2단계에서 일정이 새로 등록되면 3~6단계를 다시 실행해 같은 날짜 기록을 최신으로 덮어씁니다.

## 문제 발생 시 (반드시 보고)

- 메일·캘린더·노션·날씨 연동 실패는 임의로 채우지 말고 `[에러 원인]` / `[현재 상태]` / `[해결을 위해 필요한 조치 또는 권한]`만 간단히 보고합니다. 실패한 단계 외의 단계는 계속 진행합니다.
- 일정이 없으면 `[일정 없음] / YYYY-MM-DD / 오늘 등록된 일정이 없습니다` 형식을 사용합니다.
- 토큰·비밀번호·이메일 주소 등 민감 정보는 출력하지 않습니다.
