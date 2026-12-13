---
type: update
date: 2026-12-09
tools: [gemini, claude, chatgpt]
importance: high
uses: [ax]
source: https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/
---

# Google, Gemini Agent에 Claude·OpenAI 모델 동시 탑재 — "3대 프론티어 모델 전부 제공하는 유일한 하이퍼스케일러"

## 무엇이 있었나

Google이 2026-12-09 기업용 "Gemini agent"를 전 세계 웹·모바일로 확대하며, Workspace뿐
아니라 Jira·Microsoft 365·Salesforce·ServiceNow 같은 서드파티 업무 도구에도 직접 연동했다.

- **멀티벤더 모델 선택**: 관리자가 통합 콘솔에서 **Anthropic Claude Opus 5.5·Sonnet 5.5를
  즉시 추가**할 수 있고, **OpenAI 모델은 다음 주 프리뷰로 추가**된다. Google은 이로써
  "단일 통합 엔터프라이즈 AI 플랫폼 안에서 3대 프론티어 모델(Gemini·Claude·OpenAI)을
  모두 제공하는 유일한 하이퍼스케일러"가 된다고 자평했다.
- **업무별 라우팅**: 단순 작업은 빠른 모델(Gemini 4 Argon·Hydrogen), 복잡한 작업은
  Neon으로 자동 라우팅.
- **"Minis"**: 온보딩·보고서 작성 같은 반복 업무를 코드 없이 처리하는 전용 서브에이전트.
- **데이터 연동**: BigQuery·Databricks·Snowflake 직접 연결 + 권한 기반 응답 정확도를
  높이는 "Knowledge Catalog".
- **수치**: Fortune 100의 약 90%가 Gemini 사용 중, 지식노동 AI 서비스 전체 좌석 1억+
  판매. Deloitte 등 초기 고객은 수일 걸리던 워크플로를 분 단위로 단축했다고 소개(공식
  발표, claimed).

## 왜 중요한가

- 지금까지 각 빅테크는 자사 모델을 자사 플랫폼에 우선 배치하는 전략이 일반적이었다.
  Google이 **경쟁사 모델(Claude·OpenAI)을 자사 거버넌스 틀 안에 직접 끌어들인** 것은
  "플랫폼 중립적 라우터" 전략으로의 전환 신호다 — Claude Code·Codex가 각자 모델
  라우팅 기능을 넣는 것과는 반대 방향(자사 모델 생태계에 경쟁사를 받아들이는 쪽)이다.
- 기업 고객 입장에서는 "어느 벤더 플랫폼을 쓸까"와 "어느 모델을 쓸까"를 분리해 결정할
  수 있는 선택지가 하나 더 생긴 셈이다.

## 활용 포인트

- AX: 멀티벤더 모델 전략을 이미 세운 조직은 Gemini Agent의 "업무별 모델 선택" 기능이
  사내 AI 거버넌스 콘솔을 별도로 구축하지 않고도 비슷한 효과를 낼 수 있는지 검토할
  근거가 된다.
- 가격·세부 거버넌스 조건(데이터 처리 위치, Claude·OpenAI 호출 시 과금 주체)은 이번
  발표에 공개되지 않았다 — 도입 전 반드시 별도 확인이 필요하다.

## 출처

- [Google — Bringing the Gemini agent to businesses everywhere](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)
- [Workspace — Introducing the Gemini agent and Minis in Google Workspace](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace)
