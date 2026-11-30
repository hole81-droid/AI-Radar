---
type: use-case
date: 2026-11-19
tools: [claude-code, codex]
mechanism: [mcp]
domain: dev-automation
task: 이슈 트래커를 에이전트가 작업을 만들고 처리하는 "제품 개발 시스템"으로 전환
outcome: 이슈의 절반 이상을 에이전트가 생성(1년 전 3%), ARR $1억+·유료 고객 4만+
model: 미확인(고객이 OpenAI·Anthropic 모델·하네스 선택)
cost: AI 크레딧 과금(공개 API 가격+소폭 마크업)
permissions: 지원 답변은 AI 초안·사람 승인
maturity: production
evidence: claimed
importance: medium
uses: [ax]
source: https://latent.space/p/why_linear_says_issue_tracking_is_dead_cristina_cordova_coo/
---

> **공식**: Linear가 MCP 서버·에이전트 플랫폼(mcp)을 활용해 이슈 트래킹의 생성·분류·할당을 에이전트에 넘김 → 에이전트 생성 이슈 3%→50% 초과, ARR $1억+ (COO 인터뷰, 회사 주장)

## 무엇을 자동화했나

이슈 작성·라벨링·할당·종결 같은 수작업을 에이전트가 맡는 구조. Linear는 MCP 서버(2025-05), 에이전트용 API 플랫폼, Codex·Cursor·GitHub Copilot 연동, 자체 Linear Agent, 반복 에이전트 작업 Loops를 내놨고 6월에는 앱 안에서 Claude Code·Codex를 돌리는 코딩 세션을 추가했다.

## 어떻게 구성했나 (아키텍처)

- "DB 위에 MCP 서버만 얹는 SaaS는 실수"라는 판단: 앱 안의 에이전트 워크플로가 밖의 것보다 낫지 않으면 앱을 열 이유가 없다. **에이전트 사용량과 앱 사용량 두 선**을 함께 본다(에이전트만 오르면 상품화).
- 의견이 뚜렷한 도구라 에이전트가 받는 데이터가 깨끗하다("버그"를 팀마다 다르게 정의하지 않음).
- 지원 티켓은 AI 초안·사람 결정. 소통 지연이 빨라 고객이 AI 답변으로 오해하기도 한다.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | 미확인(고객 선택) |
| 비용 | 공개 API 가격+소폭 마크업, AI 크레딧(좌석제는 6월 종료) |
| 권한 | 지원 답변 사람 승인 |
| 성숙도 | production |

## 성과와 수치

에이전트 생성 비중 3%→50% 초과, ARR $1억+, 유료 고객 4만+, 순매출 유지율 177%, 직원 약 170명(전부 COO 발언). 독립 검증 없음 — `claimed`. COO 본인도 "일부 초고속 $100M ARR은 $30~40M급 계약 몇 건이며 1년 계약이 갱신될 때 실체가 드러난다"고 경고.

## 재현 가이드

- 난이도: 중
- 준비물: 팀 도구(이슈·티켓)의 MCP/API 개방, 에이전트별 권한 범위
- 핵심 단계: ① 도구에 MCP 서버 노출 ② 에이전트 생성 작업 비율 계측 ③ 사람이 결정할 단계(승인·발송) 명시 ④ 에이전트 비용은 크레딧 과금으로 투명화

## 강의·AX 활용 포인트

사내 업무 도구를 "사람이 클릭하는 앱"에서 "에이전트도 일하는 시스템"으로 보는 관점 전환의 사례. 계측 지표(에이전트 vs 앱 사용량)와 "사람이 결정하는 단계" 설계가 곧 도입 체크리스트다.

## 출처

- [Latent Space 인터뷰 — Cristina Cordova](https://latent.space/p/why_linear_says_issue_tracking_is_dead_cristina_cordova_coo/) ([[raw/2026-11/2026-11-19-latent-space-linear-cordova]])
