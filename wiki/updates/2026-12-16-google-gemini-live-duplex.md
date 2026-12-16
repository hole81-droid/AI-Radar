---
type: update
date: 2026-12-16
tools: [gemini]
importance: medium
uses: [course, ax]
source: https://www.unite.ai/google-launches-gemini-live-duplex-1-for-real-time-ai-conversation/
---

# Google, 완전 양방향(full-duplex) 음성 모델 "Gemini Live Duplex 1"·프로덕션용 "Gemini Live 1" 동시 출시

## 무엇이 바뀌었나

Google이 2026-12-16 실시간 음성 대화 모델 두 개를 함께 내놨다.

- **Gemini Live Duplex 1**: Google 최초의 **완전 양방향(full-duplex)** 모델.
  기존 음성 AI는 "한쪽이 말하면 다른 쪽은 듣기만" 하는 반이중(half-duplex)
  구조라 사람이 끼어들면 버벅였는데, Duplex 1은 들어오는 음성·영상과 모델이
  내보내는 말소리가 **동시에 겹칠 수 있다** — 사람의 실제 대화처럼 끼어들기·
  맞장구가 자연스럽다. Artificial Analysis Speech-to-Speech Index 1위를
  주장한다. 현재 v1beta, 무료 API 할당량 제한.
- **Gemini Live 1**: 프로덕션 음성 에이전트용 엔진 업그레이드. 무료·유료 등급
  모두에서 정식(stable) 출시됐고, 모바일 Gemini 앱의 Live 기능에도 순차 적용된다.

두 모델 모두 Google AI Studio 또는 Live Interactions API로 테스트할 수 있다.

## 왜 중요한가

지금까지 음성 비서형 AI의 가장 큰 체감 약점은 "말이 겹치면 어색해진다"는
것이었다 — 상담원·안내원처럼 실시간으로 끼어들고 맞장구치는 대화는 반이중
구조로는 재현이 어려웠다. Duplex 1이 실제로 "보고·듣고·말하기"를 동시에
처리한다면, 콜센터·음성 비서처럼 **사람과 실시간으로 섞여 말해야 하는 업무**에
쓸 수 있는 음성 AI의 체감 품질이 한 단계 올라간다는 뜻이다. 동시에 안정판
Live 1을 일반 등급까지 바로 연 것은 "실험적 데모"가 아니라 **지금 당장 상용
서비스에 넣으라"는 신호다.

## 활용 포인트

- **AX**: 콜센터·음성 안내·실시간 상담 같은 업무에 음성 AI를 검토 중이라면,
  기존 반이중 모델 대비 "끼어들기 자연스러움"이 실제 체감 품질에 미치는 영향을
  파일럿으로 먼저 확인해볼 가치가 있다. Duplex 1은 아직 v1beta라 운영 안정성
  검증이 더 필요하다.
- **강의**: "반이중 vs 완전 양방향" 구분을 음성 AI 설계의 핵심 개념으로
  가르칠 수 있다 — 왜 지금까지의 음성봇이 "말 끊기 어색함"을 못 없앴는지,
  무엇이 바뀌면 해결되는지의 구체적 사례.

## 출처

- [Unite.AI — Google Launches Gemini Live Duplex 1 for Real-Time AI Conversation](https://www.unite.ai/google-launches-gemini-live-duplex-1-for-real-time-ai-conversation/)
- [Let's Data Science — Google launches Gemini Live 1 and first full-duplex Gemini Live Duplex 1](https://letsdatascience.com/news/google-launches-gemini-live-1-and-first-full-duplex-gemini-l-dd70f451)
