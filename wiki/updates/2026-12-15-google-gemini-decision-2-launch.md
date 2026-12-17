---
type: update
date: 2026-12-15
tools: [gemini]
importance: medium
uses: [ax, course]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
---

# Google, "Gemini Decision 2" 공개 — Decision-1 한 달 만에 속도·점수 모두 개선

## 무엇이 있었나

Google이 2026-12-15 **Gemini Decision 2**를 공개했다. 11-11 출시된 Decision-1
([[2026-11-11-google-gemini-decisions-api]])의 후속으로, 문장을 생성하지 않고
닫힌 선택지(예/아니오·객관식·루브릭 채점)를 한 번에 점수화하는 "결정 모델" 계열이다.

- **속도**: 종단간 API 지연 120~170ms(Decision-1은 150~250ms).
- **점수**: Artificial Analysis Decision Index 79점(Decision-1 66점 대비 +13점) —
  동급 중 프론티어로 재평가.
- **신규 역량**: 영상·오디오 네이티브 평가 지원, 장문맥(256K) 처리·멀티모달·복잡 추론에서
  가장 큰 개선. 에이전트 검증용 시각 그라운딩·비디오 이해, 도구사용 판단·검색 순위
  매기기 품질도 향상.
- **가격**: 입력 $0.10/백만 토큰·출력 **무료**(질문 여러 개를 동시에 평가해도 공유
  입력은 한 번만 과금).
- **제공**: Google AI Studio + Gemini for business 퍼블릭 프리뷰.

## 왜 중요한가

- Decision-1 공개 당시(11-11) 독립 평가(Artificial Analysis Decision Index 66점)는
  경쟁 모델과 동률~소폭 열세였다. 한 달 만에 79점으로 13점을 끌어올리며 "결정 전용
  모델" 카테고리에서 Google의 입지를 빠르게 다지는 모습이다.
- 생성형 LLM 호출 대신 "싸고 빠른 결정 호출"로 분류·승인·라우팅을 처리하는 흐름이
  한 달 만에 2세대로 이어질 만큼 벤더 투자가 집중되고 있다는 신호.

## 활용 포인트

- **ax**: Decision-1 도입을 검토 중이던 조직이라면 이번 2세대의 속도·점수 개선분을
  반영해 재평가할 시점. 출력 무료 과금 구조는 대량 분류·검수 업무의 단가를 더
  낮출 수 있다.
- **course**: "생성"과 "결정"을 분리해 에이전트 비용을 설계하는 모듈에서, 불과
  한 달 만의 2세대 출시 속도 자체를 "이 카테고리가 왜 경쟁이 치열한가"의 예시로
  쓸 수 있다.

## 출처

- [Google — Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
- [Hacker News (613점)](https://news.ycombinator.com/item?id=50911482)
- 전편: [[2026-11-11-google-gemini-decisions-api]]
