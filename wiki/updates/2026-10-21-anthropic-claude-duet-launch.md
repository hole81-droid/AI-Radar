---
type: update
date: 2026-10-21
tools: [claude]
importance: high
uses: [ax]
source: https://9to5google.com/2026/10/21/claude-duet-anthropic-ai-agent-waitlist/
---

# Anthropic, 프로액티브 에이전트 앱 "Claude Duet" 리서치 프리뷰 공개

## 무엇이 있었나

Anthropic이 **Claude Duet**의 리서치 프리뷰를 공개했다 — 대화를 기다리는 챗봇이 아니라
**스스로 판단해 먼저 움직이는 에이전트**로 작동하는 독립 앱(iOS·Android·claude.ai)이다.

- **매일 아침 브리핑**: 연결된 앱들을 스캔해 주의가 필요한 항목만 정리해 보여준다.
- **백그라운드 작업**: 사용자가 앱을 완전히 닫아도 Claude가 **자체 클라우드 컴퓨터에서
  작업을 계속**한다. 회의 일정 조율, 재무 예측, 간단한 웹앱 구축 등을 처리.
- **승인 체크포인트**: 민감한 조작(결제, 외부 발송 등으로 추정)을 실행하기 전에는
  반드시 사용자 확인을 받는다 — "completes tasks you ask of it, keeps working when
  you step away, and checks with you before it acts on your behalf"(Anthropic 공식
  발표문).
- **기반 모델**: Claude Opus 5.5 — 무엇이 당장 필요하고 무엇이 기다릴 수 있는지
  판단하는 역할을 이 모델에 맡겼다고 설명.
- **접근**: 미국 Pro·Max 플랜 대상 대기자 명단(waitlist) 리서치 프리뷰.

같은 날 Anthropic은 안전 거버넌스 쪽 소식도 함께 냈다 — 외부 AI 평가기관 METR에
**직원급 접근권**을 부여하고, Hugging Face 등과 유사한 접근권 협의를 진행 중이라고
밝혔다. 물리학자 Christopher Stubbs(前 하버드 과학대학장)도 Long-Term Benefit Trust에
합류했다.

## 왜 중요한가

- **"프로액티브 개인 에이전트" 카테고리 3파전 완성**: OpenAI Dots(수 주 전 출시),
  Meta Muse(최근 인기 급등)에 이어 Anthropic까지 가세하며, 빅테크 3사 모두
  "사용자가 요청하기 전에 먼저 처리하는 에이전트"를 핵심 제품 축으로 밀고 있음이
  확정됐다.
- Claude Code가 "개발자의 코딩 에이전트"였다면 Duet은 "일반 지식근로자·소상공인의
  비서 에이전트"를 정면으로 겨눈다 — Anthropic의 제품 라인이 직군별 워크벤치
  확장([[anthropic]] 참고)에서 한 단계 더 나가 **역할 무관 범용 비서** 영역까지
  들어왔다는 뜻.
- 같은 날 공개된 METR 직원급 접근권 확대는, 이런 자율성 높은 에이전트를 내보내는
  만큼 외부 안전 검증 체계도 동시에 강화하려는 신호로 읽힌다.

## 활용/시사점

- **AX**: 사내에서 "에이전트에게 먼저 맡기고 예외만 보고받는" 운영 방식을 설계할 때
  참고할 1차 제품 사례가 생겼다 — 특히 "민감 조작 전 승인" 체크포인트 설계는 사내
  에이전트 거버넌스 정책에 그대로 참고할 수 있다.
- **강의**: "챗봇형 AI"와 "프로액티브 에이전트형 AI"의 차이를 설명할 때, OpenAI
  Dots·Meta Muse·Claude Duet 3사 비교로 바로 쓸 수 있는 소재.
- 같은 날 보도된 Anthropic 드래프트 IPO 재무 수치([[2026-10-21-anthropic-draft-ipo-financials]])와
  함께 보면, 소비자 제품 공세의 속도와 회사의 재무적 베팅 규모가 같은 시점에 함께
  드러난 하루였다.

## 후속 (2026-12-10 추가) — Stripe 통합으로 "소상공인 비서"가 실제 업무를 집행

Stripe가 Claude Duet에 자사 도구 일체를 통합했다고 공개(2026-12-10) — 리서치 프리뷰
수준의 데모를 넘어 **실제 돈이 오가는 업무 집행**으로 범위가 넓어졌다.

- **구매(Link)**: "광고비 결제, 명함 주문, 팀 점심, 화이트보드 마커 추가 구매" 등
  인터넷 어디서든 필요한 것을 Claude Duet에게 사 오게 할 수 있다.
- **재무 관리(Stripe MCP)**: 인보이스·결제 링크 발송, 상품·가격 관리, 매출 분석,
  환불 처리를 앱을 떠나지 않고 수행.
- **법인 설립(Stripe Atlas)**: Claude Duet 안에서 바로 신규 스타트업을 법인
  설립할 수 있다.
- **비즈니스 뱅킹(Stripe Treasury)**: 사업용 계좌·지출 관리 기능을 앱 안에 내장.
- **안전장치**: 구매 1건마다 가상카드로 결제를 집행하기 전 **사용자 승인이
  필수**다 — 10-21 출시 당시 밝힌 "민감 조작 전 승인 체크포인트" 설계를 실제 결제
  동선에 그대로 적용한 사례.

**판단**: 출시 시점에는 "회의 조율·웹앱 제작" 같은 저위험 작업 위주였다면, 이번
통합으로 **지출·법인설립처럼 되돌리기 어려운 작업까지 에이전트가 집행**하게 됐다 —
승인 체크포인트가 실질적인 안전판 역할을 하는지가 다음 관찰 포인트.

## 후속 (2026-12-10 추가) — 리서치 프리뷰 종료, 153개국 글로벌 롤아웃

같은 날(2026-12-10, Stripe 통합 발표와 동시) Anthropic이 Claude Duet의 **대기자
명단(waitlist)을 해제**하고 리서치 프리뷰 단계를 끝냈다. Pro·Max·Ultra·Team
구독자(해당 국가 결제 기준)는 별도 신청 없이 바로 쓸 수 있다 — Free 플랜은 제외
(출시 당시는 미국 Pro·Max 대기자 한정이었음).

> ⚠️ 상충(국가 수): 보도 매체별로 "150개국 이상"(The Rundown AI)과 "153개국"(여러
> 매체 종합)으로 표기가 갈린다. 더 구체적인 153개국을 표준으로 쓴다.

- **지역**: 153개국에서 제공하되, EEA(유럽경제지역)·영국·스위스는 이번 롤아웃에서
  제외됐다(규제 대응 지연으로 추정, 명시적 사유는 미공개).
- **지원 플랫폼**: iPhone·Android·Mac·웹.
- **Team 플랜**: 전사 일괄 활성화는 2026-12-17로 예정, Team 관리자는 그 전에 미리
  켜거나 끄는 선택이 가능하다.
- 기존 메모리·스킬을 그대로 상속하며, 가상머신 기반 클라우드 브라우저에서 작업을
  계속한다는 기본 동작은 10-21 출시 당시와 동일.

**판단**: 출시 2달 만에 "미국 한정 리서치 프리뷰"에서 "150개국대 상시 제공"으로
전환된 속도가 빠르다 — 같은 날 공개된 Stripe 통합(위 절)과 함께 보면, Anthropic이
Duet을 대기 명단형 실험 제품에서 **상시 유료 구독 혜택**으로 빠르게 승격시켰다는
뜻이다. OpenAI Dots·Meta Muse와의 "프로액티브 에이전트" 3파전도 리서치 프리뷰
단계를 넘어 실제 보급 경쟁으로 넘어갔다는 신호다.

## 출처

- [9to5Google — Claude Duet is Anthropic's proactive AI agent](https://9to5google.com/2026/10/21/claude-duet-anthropic-ai-agent-waitlist/)
- [9to5Mac — Anthropic takes on ChatGPT Dots and Meta Muse with Claude Duet](https://9to5mac.com/2026/10/21/anthropic-takes-on-chatgpt-dots-and-meta-muse-with-claude-duet/)
- [Stripe Newsroom — Stripe and Anthropic help entrepreneurs run their business inside Claude Duet](https://stripe.com/en-sg/newsroom/news/anthropic-and-stripe) (2026-12-10)
- [The Rundown AI — Anthropic opens Claude Duet to more than 150 countries (2026-12-10)](https://www.therundown.ai/news/claude-duet-global-rollout)
- [Claude(@claudeai) 공식 발표](https://x.com/claudeai/status/2112984664256241837)
- 12-10 후속: [여러 매체 종합](https://www.neoteo.com/en/anthropic-lifts-claude-duets-waitlist-but-access-still-depends-on-your-plan) — 153개국 확대, Team 12-17 활성화 예정
- 관련: [[anthropic]] · [[2026-10-21-anthropic-draft-ipo-financials]] · [[2026-10-08-anthropic-claude-dashboards-motion-launch]]
- raw: [[raw/2026-10/anthropic-claude-duet-launch]] · [[raw/2026-12/claude-duet-global-rollout]]
