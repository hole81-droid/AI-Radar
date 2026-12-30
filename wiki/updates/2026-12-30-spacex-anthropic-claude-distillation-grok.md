---
type: update
date: 2026-12-30
tools: [claude]
importance: high
uses: [ax]
source: https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html
---

# NYT 보도: SpaceX 엔지니어들이 1년 넘게 Claude 출력으로 Grok을 몰래 학습시켰다

## 무엇이 있었나

New York Times가 2026-12-30 전·현직 SpaceX 직원 인터뷰를 근거로, SpaceX 엔지니어들이
**1년 넘는 기간** 동안 Grok(xAI)의 응답을 Anthropic Claude의 출력과 비교하고, 때로는
Claude의 출력을 **그대로 Grok 학습 데이터에 업로드**했다고 보도했다. 이른바 "증류
(distillation)" 방식 — 더 강한 모델의 출력을 학습 신호로 써서 약한 모델을 개선하는 기법
— 을 경쟁사 모델에, 권한 없이 적용했다는 것이 핵심 의혹이다.

- Anthropic 고위 경영진의 문제 제기 이후 SpaceX가 직원들의 Anthropic AI 모델 접근권을
  차단했다.
- 1월에 있었던 앞선 차단 이후에도 일부 SpaceX 엔지니어가 **개인 계정**과 Blackbox AI 같은
  **제3자 서비스**를 통해 Claude 접근을 유지하려 했다고 보도됐다.
- SpaceX·Tesla는 NYT의 질의에 응답하지 않았고, Anthropic은 언급을 거부했다 — 양측 모두
  보도 내용을 공식 확인도 부인도 하지 않은 상태다.

## 왜 중요한가

Anthropic은 최근 두 달간 "Umber Finch" 디바이스 점검 모듈(12-28·12-29)·외부 연구
제한(12-18)·Opus 5.6 무통보 삭제 의혹(12-25~27) 등으로 **가해자로 지목되는 논란을
연달아 겪어 왔다**([[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 참조). 이번
보도는 구도가 정반대다 — Anthropic이 **자사 모델 출력을 경쟁사에게 무단 도용당한 피해자**로
그려진다. 같은 회사를 둘러싼 신뢰 이슈가 "회사가 사용자에게 무엇을 했는가"와 "경쟁사가
회사에게 무엇을 했는가"라는 두 축에서 동시에 불거지고 있다는 점이 이번 주의 특이점이다.

또한 SpaceX의 모회사 격 인물인 Elon Musk가 xAI/Grok을 이끌면서, 동시에 12-20에는 같은
Musk가 Anthropic의 "외부 연구 제한" 정책을 공개 비판("Good point", Nvidia Jensen Huang
영상에 호응)한 바 있다(이 페이지 참조 [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]]
12-20 후속) — "모델 접근·연구 제한을 둘러싼 업계 신뢰"라는 같은 주제를 두고, 비판자였던
인물이 동시에 피소 당사자(산하 회사)이기도 한 모순적 위치에 있다.

## 활용/시사점

- **AX 관점**: 프론티어 AI 벤더 간 이용약관(ToS) 위반·모델 증류를 둘러싼 분쟁이 처음으로
  구체적 보도(NYT 1차 취재, 전·현직 직원 인터뷰 기반)로 나왔다. 기업이 여러 AI 벤더를
  동시에 쓸 때 "한 벤더의 출력을 다른 모델 학습에 쓰는 것"이 계약상 금지 행위일 수
  있다는 점을 사내 AI 거버넌스 정책에 명시할 근거가 된다.
- 접근 차단에도 개인 계정·제3자 중개 서비스로 우회가 시도됐다는 대목은, 기업 환경에서
  AI 접근권 통제(SSO·계정 화이트리스트)만으로는 섀도 사용을 완전히 막기 어렵다는
  점을 보여주는 사례다.

## 관련 페이지

- [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] — 같은 시기 Anthropic을 둘러싼
  반대 방향(가해자로 지목)의 신뢰 위기 누적 기록
- [[2026-08-11-spacexai-grok-bot-launch]] · [[2026-08-12-xai-grok-4-6-launch]] — SpaceXAI/Grok
  타임라인

## 출처

- [Virginia Business — SpaceX covertly used Anthropic AI to train Grok, New York Times reports](https://virginiabusiness.com/spacex-engineers-covertly-used-anthropic-ai-to-train-grok-nyt/)
- [TheNextWeb — SpaceX used Claude to improve Grok for over a year, then lost access](https://thenextweb.com/news/spacex-grok-training-claude-anthropic-distillation)
- [Forbes — SpaceX Engineers Caught Secretly Training Grok On Anthropic's Claude, Report Says](https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/)
- [Reuters — SpaceX covertly used Anthropic AI to train Grok, New York Times reports](https://www.reuters.com/business/media-telecom/spacex-covertly-used-anthropic-ai-train-grok-new-york-times-reports-2026-12-30/)
