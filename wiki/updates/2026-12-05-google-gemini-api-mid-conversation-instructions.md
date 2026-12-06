---
type: update
date: 2026-12-05
tools: [gemini, claude]
importance: medium
uses: [course, ax]
source: https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/
---

# Gemini API, 대화 중간에 시스템 명령어·도구를 바꿔도 프롬프트 캐시가 깨지지 않게 변경

## 무엇이 있었나

Google이 Gemini API(Interactions API)에 **대화 중간에 시스템 명령어와 도구 목록을
변경해도 기존 프롬프트 캐시를 유지하는 기능**을 추가했다(2026-12-05 발표). 지금까지는
시스템 명령어나 도구를 바꾸려면 대화 처음부터 다시 처리해야 해서 비용·지연이 늘었는데,
이제는 `system_input` 단계로 새 지시사항을 끼워 넣고 `added_tools`/`removed_tools`로
함수 도구를 동적으로 바꿀 수 있다 — 이전 턴은 캐시된 채로 유지된다.

**Claude도 같은 종류의 기능을 이미 갖고 있다**(HN 댓글에서 교차 확인) — Anthropic 문서
`mid-conversation-system-messages`에 따르면 `mid-conversation-tool-changes`(2026-07-01
베타 헤더부터)·`mid-conversation-system-clear-at`(2026-08-21, 턴 범위 한정 메시지)를
거쳐 현재 **Stable** 상태다. 대화 중 `role: "system"` 메시지를 user 턴 직후에 끼워
넣는 방식으로 동일한 문제(캐시 무효화)를 해결했다. Claude Fable/Mythos 5~5.2,
Opus 5·5.5·4.8, Sonnet 5.5, Haiku 5.5가 지원하고 Sonnet 5는 미지원(최상위 `system`
필드만 가능).

## 왜 중요한가 (비개발자 관점)

장시간 실행되는 에이전트(예: 몇 시간짜리 코딩 세션, 고객상담 봇)는 중간에 "이제부터
이 규칙도 지켜라"거나 "이 기능은 지금부터 쓰면 안 된다"는 식으로 규칙이 바뀌는 일이
흔하다. 기존에는 이럴 때마다 대화 전체를 다시 계산해야 해서 비용과 응답 속도가
나빠졌다. 두 회사가 거의 같은 시기에 같은 문제를 풀었다는 것은, **"오래 실행되는
에이전트의 비용 구조를 어떻게 관리하는가"가 업계 공통의 다음 과제로 떠올랐다**는
신호로 읽을 수 있다.

## 활용/시사점

- **AX**: 고객상담·내부 승인 워크플로우처럼 세션 중 권한·정책이 바뀌는 업무에 에이전트를
  붙일 때, "세션 중간 규칙 변경"을 비용 증가 없이 처리할 수 있는지가 벤더 선택 체크
  항목으로 추가할 만하다. Gemini·Claude 둘 다 지원하므로 최소 요건으로 굳어지는 추세.
- **강의**: "프롬프트 캐싱"이 비용 최적화 개념으로만 다뤄지던 것에서, 이제 "에이전트
  런타임 중 정책을 안전하게 바꾸는 방법"까지 확장된 사례로 소개할 수 있다.

## 관련 페이지

- [[gemini]] — Gemini API 변경 이력
- [[loop-engineering]] — 에이전트 런타임 설계 개념

## 출처

- [Google — Mid-conversation system instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- [Anthropic — Mid-conversation system messages and tool changes](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages)
- [Hacker News](https://news.ycombinator.com/item?id=50785466)
