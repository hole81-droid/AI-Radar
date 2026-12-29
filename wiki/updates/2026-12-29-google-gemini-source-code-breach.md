---
type: update
date: 2026-12-29
tools: [gemini]
importance: high
uses: [ax]
source: https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html
---

# Google, 크리스마스 연휴 중 해킹으로 Gemini 모델 소스코드 유출 확인

## 무엇이 있었나

Google이 2026-12-29 신원 미상 공격자가 **12-24~25(크리스마스 연휴) 사이** 직원 자격증명
관련 취약점을 악용해 자사 클라우드 테스트 환경(독립된 테스트용 클라우드, 운영 환경과
분리)에 침입했다고 공개했다. 공격자는 이 환경에서 **Gemini 4 Hydrogen·Gemini 4
Carbon** 두 버전의 **소스코드(모델 가중치가 아니라 코드)** 사본을 빼냈다. Gemini 4
Carbon은 본 위키가 이미 추적 중인 모델([[2026-10-28-google-deepmind-gemini-4-carbon-launch]]
참조, 10-28 출시)이고, "Hydrogen"이라는 코드네임은 이번 사건으로 처음 외부에 노출됐다 —
**정확한 공개·출시 시점은 2차 보도마다 엇갈려 미확인**으로 남긴다.

Google은 "모델 변조·내부자 개입·고객 데이터·사용자 데이터·학습 데이터 무단접근의 흔적은
없다"고 밝혔고, Ads·Analytics·Merchant Center 등 다른 시스템도 영향받지 않았다고 선을
그었다. 보안팀이 공격자의 접근을 차단했고 수사기관과 공조 중이다. 발표 당일 Alphabet
주가는 약 1.6% 하락, CrowdStrike·Palo Alto Networks 등 보안업체 주가는 약 1.5% 상승했다.

## 왜 중요한가

**"가중치가 아니라 코드"**라는 구분이 이번 사건의 심각도를 가른다 — 모델 가중치(학습된
파라미터) 유출은 안전장치 무력화나 모델 자체 탈취로 이어질 수 있는 반면, 소스코드
유출은 아키텍처·학습 레시피가 노출되는 수준이다(경쟁사 역설계 위험은 있으나 즉시
복제 가능한 수준은 아니다). 그럼에도 **프론티어 모델을 만드는 3대 기업(Anthropic·
OpenAI·Google) 모두가 같은 주에 신뢰 위기를 겪었다는 점**이 공교롭다 — Anthropic은
Claude Desktop 숨겨진 디바이스 점검 모듈("Umber Finch") 공개·철회
([[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 12-28·12-29 후속), Google은
이번 소스코드 탈취로 **"AI 벤더가 자사 프론티어 모델 인프라를 얼마나 안전하게
지키는가"**라는 같은 질문에 동시에 직면했다.

## 활용/AX 시사점

기업이 AI 벤더를 평가할 때 모델 성능·가격뿐 아니라 **벤더의 내부 보안 체계(직원
자격증명 관리, 테스트 환경과 운영 환경의 격리 수준)**를 실사 항목에 넣을 근거가 되는
사건이다. "테스트 환경이 뚫렸다"는 설명은 안심 포인트이자 동시에 "애초에 왜 테스트
환경 자격증명이 소스코드 접근권으로 이어졌는가"라는 질문을 남긴다.

## 출처

- [CNBC — Google says attacker stole code of Gemini AI models in cyber breach](https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html)
- [The Hacker News — Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack](https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html)
- [TheNextWeb — Google says an attacker stole code from two Gemini AI models](https://thenextweb.com/news/google-gemini-4-code-stolen-hydrogen-carbon-breach)
- [ppc.land — Google had a Christmas break-in. Code for two Gemini models was copied](https://ppc.land/google-had-a-christmas-break-in-code-for-two-gemini-models-was-copied/)
