---
type: update
date: 2026-12-04
importance: medium
uses: [ax]
source: https://claude.com/resources/articles/introducing-personal-finance-in-claude
---

# Claude에 "Personal Finance"(개인금융) 기능 출시

## 무엇이 있었나

Anthropic이 Claude에 은행 계좌를 연결해 대화로 개인 재정을 파악하는 **Personal
Finance** 기능을 출시했다(2026-12-04).

- **대상**: Pro·Max·Ultra 요금제의 미국 거주 개인 사용자(베타). 기업 대상은 아니며,
  향후 금융 전문가와의 협력을 모색 중이라고 밝혔다.
- **기능**: 연결된 계좌의 잔액·거래 내역 분석, "이번 달 돈이 어디로 갔어?" 같은
  질문에 지출을 카테고리별로 분석, 월별 비교, 중복 청구·예상 밖 수수료 탐지, 맞춤
  대시보드 생성, APR 같은 금융 용어 설명.
- **보안**: 읽기 전용 접근만 허용 — 송금·투자 조작은 불가능하다. Plaid를 통해 은행
  비밀번호를 Anthropic에 넘기지 않고 연결한다.
- **접근**: Claude 사이드바의 "Personal Finance" 옵션.

## 왜 중요한가

Claude가 소비자 생산성 도구에서 **읽기전용 금융 어드바이저형 에이전트**로 영역을
넓히는 사례다. Claude Science(과학 연구 워크벤치)·Claude Science 등 수직 특화
기능을 잇는 "버티컬 Claude" 전략의 연장선이며, 경쟁사(ChatGPT·Gemini)가 아직
동급 기능을 내놓지 않은 영역에서 선점을 시도한 것으로 볼 수 있다.

## 활용/시사점

- **강의**: "읽기전용 권한 + 외부 커넥터(Plaid)"로 신뢰를 설계하는 패턴 — 민감
  데이터를 다루는 에이전트 기능의 권한 설계 예시로 쓰기 좋다.
- **AX**: 소비자용 기능이지만, 기업 어드바이저리·내부 재무분석 업무에 "읽기전용
  연결 + 대화형 분석" 구조를 적용할 때의 참고 사례. 국내 사례인
  [[theaxlabs-claude-financial-advisors-korea-securities]](증권사 어드바이저 자동화)와
  대조하면, 소비자용/B2B용 Claude 금융 기능이 같은 시기에 각각 발전하고 있는 흐름을
  볼 수 있다.

## 출처

- [Claude — Introducing Personal Finance in Claude](https://claude.com/resources/articles/introducing-personal-finance-in-claude) (2026-12-04)
