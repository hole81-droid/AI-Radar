---
type: use-case
date: 2026-12-14
tools: [MCP, ChatGPT, Claude]
mechanism: [mcp]
domain: finance
task: 브라질 핀테크 Nubank 고객이 ChatGPT·Claude·Grok 같은 외부 AI 비서로 은행 계좌·카드 정보를 조회하고 Pix 결제를 준비하게 함
outcome: "12-14 일부 Croma·Ultravioleta 고객 대상 출시(단계적 확대), 결제는 전부 앱 내 사용자 승인 필수"
model: 미확인 (연결하는 비서 쪽 모델에 따라 다름 — ChatGPT·Claude·Grok Bot 지원 확인)
cost: 미확인 (개인 고객 연결은 무료, 비대상 고객은 대기명단)
permissions: 읽기(계좌·카드 조회)+결제 준비, 실행은 Nubank 앱 내 사용자 승인 필요. 사람 간 Pix 송금·카드결제·대출 신청은 불가
maturity: pilot
evidence: measured
importance: medium
uses: [ax]
source: https://www.unite.ai/nubank-rolls-out-ai-agent-access-for-account-queries-and-pix-payments/
---

> **공식**: Nubank가 mcp(Model Context Protocol)를 활용해 ChatGPT·Claude 등 외부 AI
> 비서가 은행 계좌 조회와 Pix 결제 준비를 수행 → 2026-12-14 일부 고객 대상 출시,
> 모든 실행은 앱 내 사용자 승인 필수

## 무엇을 자동화했나

브라질 65% 성인이 쓰는 핀테크 Nubank가 "Nubank para IAs"라는 이름으로 공개
MCP 서버(`nu-mcp.nubank.com.br`)를 열어, ChatGPT·Claude·Grok Bot처럼 MCP를
지원하는 외부 AI 비서가 고객 본인의 은행 데이터에 표준 인터페이스로 접근하게
했다. 처리 가능한 업무:

- 계좌 잔액·카드 사용 내역 등 **조회성 질의**
- 온라인 쇼핑몰 결제 등 **Pix(브라질 즉시결제망) 결제 준비** — 단, 최종 승인은
  항상 Nubank 앱에서 고객 본인이 눌러야 실행된다
- (불가) 사람 간 Pix 송금, 카드 결제 실행, 대출 신청 — 이 세 가지는 에이전트
  권한 밖에 명시적으로 남겨뒀다

## 어떻게 구성했나 (아키텍처)

MCP는 LLM과 외부 데이터·서비스를 잇는 개방 표준 인터페이스다. 종전처럼
AI 공급사마다 개별 연동(커스텀 API 통합)을 만드는 대신, Nubank가 **은행
쪽에서 한 번** MCP 서버를 만들어두면 MCP를 지원하는 어떤 AI 비서든 같은
방식으로 붙을 수 있다 — ChatGPT·Claude·Grok Bot을 공식 호환 목록으로
명시했고, 다른 MCP 호환 비서도 연결 가능하다고 밝혔다. 핵심은 **"조회·준비는
에이전트, 실행 승인은 반드시 사람"**이라는 권한 경계를 프로토콜 레벨이
아니라 상품 설계로 못박은 것이다.

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | 미확인 (연결하는 비서에 따라 다름, ChatGPT·Claude·Grok Bot 지원 확인) |
| 비용 | 개인 고객 연결은 무료, 비대상 고객은 대기명단 |
| 권한 설계 | 읽기(계좌·카드 조회) + 결제 준비 자동화, 실행은 100% 앱 내 사용자 승인. 사람 간 송금·카드결제·대출은 에이전트 권한 밖 |
| 성숙도 | pilot (12-14부터 Croma·Ultravioleta 일부 고객 한정 출시, 순차 확대 중) |
| evidence | measured (실제 출시·가동 확인, 다만 이용자 수·거래량 등 운영 지표는 미공개) |

## 성과와 수치

- 2026-12-14 Nubank Croma·Ultravioleta 등급 고객 일부 대상으로 실제 출시(기능 자체가 가동 중이라는 점에서 measured) — 전체 고객 확대는 대기명단 방식으로 순차 진행
- 운영 지표(연결 고객 수, 결제 준비 건수 등)는 공개되지 않음 — "출시했다"는 사실만 확정, 사용량은 미확인

## 재현 가이드

- **난이도**: 상 (금융사가 자체 MCP 서버를 구축·운영해야 하므로 일반 기업이 바로
  복제하기는 어렵다. 다만 "외부 AI 비서 연동 시 권한 경계를 어떻게 그을지"는
  업종 불문 참고 가능)
  - 준비물: 계좌·거래 데이터에 안전하게 접근할 수 있는 내부 API, MCP 서버
    구현, 실행 단계(결제·송금 등)를 사람 승인으로 분리하는 앱 내 확인 플로우
  - 핵심 단계(벤더 접근법에서 유추):
    1. 외부 LLM이 접근해도 되는 **조회 범위**를 먼저 정의(계좌·카드 조회)
    2. **준비까지는 자동, 실행은 수동 승인**으로 권한을 쪼갠다(Pix 결제 준비 vs 실행)
    3. 리스크가 큰 기능(사람 간 송금·대출)은 애초에 에이전트 권한 밖으로 제외
    4. 전체 고객이 아니라 특정 등급·대기명단으로 **단계적 출시**해 리스크를 통제

## 강의·AX 활용 포인트

- **AX**: 금융기관이 외부(타사) AI 에이전트에게 고객 데이터·결제 기능을 여는
  첫 공개 사례 중 하나다. "에이전트에게 무엇까지 맡기고 무엇은 반드시 사람이
  눌러야 하는가"를 상품 차원에서 설계한 참고 사례로, 규제산업의 에이전트
  권한 설계 논의에 바로 쓸 수 있다.
- **강의**: MCP가 "에이전트-기업 연동"의 표준 레이어로 쓰이는 구체적 사례.
  "조회는 자동화, 실행은 사람 승인"이라는 패턴은 금융뿐 아니라 HR·구매 등
  고위험 업무 자동화 설계 수업에 그대로 옮겨 가르칠 수 있다.

## 출처

- [Unite.AI — Nubank Rolls Out AI Agent Access for Account Queries and Pix Payments](https://www.unite.ai/nubank-rolls-out-ai-agent-access-for-account-queries-and-pix-payments/)
- [FourWeekMBA — Nubank, Bank to 65% of Brazil's Adults, Opens to AI Agents](https://fourweekmba.com/ai-nubank-bank-to-65-of-brazils-adults-opens-to-ai-agents/)
