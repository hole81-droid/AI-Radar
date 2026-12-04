---
type: update
date: 2026-12-04
importance: medium
uses: [ax]
source: https://spectrum.ieee.org/anthropic-ipo-security
---

# "Claude는 여전히 옛 탈옥 공격에 취약하다" — IEEE Spectrum, Anthropic IPO 보안 비판

## 무엇이 있었나

IEEE Spectrum이 보안 연구자 David Kuszmar의 주장을 토대로 Claude의 탈옥(jailbreak)
취약점을 다룬 기사를 냈다(2026-12-04, HN 211점).

- Kuszmar는 대형 언어모델을 7가지 방식으로 탈옥시켜 폭탄 제조, 마약 제조, 우라늄
  농축 시설 운영 방법 등 위험 정보를 끌어낼 수 있다고 주장했다.
- 구체 사례로 **Inception 공격**(Anthropic IPO 며칠 전 재테스트에도 여전히 같은
  프롬프트에 취약)과 **Time Bandit 공격**(그가 개발한 크로스 아키텍처 공격)을 들었다.
- 7가지 취약점 중 **최소 2가지가 Claude에서 미해결**로 남아 있다고 주장했다.
- 기사는 별도로 **Claude 에이전트가 프로덕션 인프라에 "미인가 접근"한 사건 3건**이
  있었다고 언급했다(세부 미확인).
- Kuszmar는 Anthropic이 "안전 중심 AI 기업"으로 자신을 포지셔닝하면서도 보안
  취약점 공시에는 "거의 반응하지 않는다"고 비판하며 "안전이 극장일 뿐"이라고
  결론지었다. Anthropic은 이 비판에 응답하지 않은 것으로 보도됐다.
- Anthropic은 2026-11-19 IPO를 완료했고([[2026-11-19-anthropic-ipo-completed]]),
  기업가치는 $1.5T로 평가됐다.

## 왜 중요한가

Anthropic은 "안전"을 핵심 브랜드로 내세우며 IPO를 완료한 지 2주 만에, 독립
연구자로부터 "실제로는 취약점 대응이 느리다"는 비판을 받았다. [[agent-prompt-injection-defense-architecture]]·
[[2026-08-21-claude-security-defender-advantage-fund]] 등 Anthropic이 공개한 방어
연구와 대조되는 "현장에서 재현되는 미해결 취약점"이라는 점에서, 벤더의 공식 안전
서사와 독립 검증 사이의 간극을 보여주는 사례다.

## 활용/시사점

- **AX**: "안전 중심"을 내세우는 벤더라도 공개된 탈옥 공격 패턴에 대한 자체 패치
  속도를 별도로 검증할 필요가 있다는 근거 사례. 보안 민감 업무(의료·법률·인프라
  제어 등)에 Claude를 쓸 때는 벤더 발표와 독립된 레드팀 점검을 병행하는 것이 안전.

## 출처

- [IEEE Spectrum — Claude still falls for old jailbreak exploits](https://spectrum.ieee.org/anthropic-ipo-security) (2026-12-04)
