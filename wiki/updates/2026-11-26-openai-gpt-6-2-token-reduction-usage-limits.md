---
type: update
date: 2026-11-26
tools: [codex, chatgpt]
importance: medium
uses: [ax, course]
source: https://micjm.com/blog/openai-is-in-cost-control-mode/
---

# GPT-6.2 Astra·Sol, "덜 생각하는" 모델이 됐다는 실사용 분석 — 사용 한도도 줄었다는 보고

## 무엇이 있었나

OpenAI가 GPT-6.2 Astra·Sol을 내놓은 뒤 두 건의 보도·분석이 겹쳤다.

1. **토큰 절감 분석(11-26)**: 개발자가 운영하는 실작업 대전 시스템 "Agent Duel" 데이터에서 6.2 모델은 같은 상대 대비 과제당 추론·출력 토큰이 이상치로 적었다. 추론 토큰 감소의 p값은 Sol 0.00013·Astra 0.0064, 출력 토큰은 Sol 0.0055·Astra 0.022. 저자의 결론은 "혹평 속 출시된 모델이 비용 절감용으로 튜닝된 것으로 보인다"이다. 본문에 가격·한도·정확한 토큰 수는 없고 차트에만 있다.
2. **사용 한도 축소(HN 516점)**: OpenAI 직원의 X 게시물이 "Astra는 한도가 40%, Sol은 25% 더 빨리 소진된다"고 전한다고 링크됐다. X 원문은 접근 불가로 직접 확인하지 못했다(미확인, HN 제목 기준).

한 개인의 데이터셋이라는 점, 한도 수치는 2차 인용이라는 점이 한계다. 11-17 뉴스레터의 "Codex 한도에 밀려 Claude Code로 전환" 후기와 방향이 같아 여러 사용자에게서 겹치는 체감으로 볼 만하다.

## 왜 중요한가

모델 이름 숫자가 올라가도 **같은 과제에 쓰는 사고량(토큰)과 한도가 조용히 바뀔 수 있다.** 도구 선택·예산 산정 시 벤치마크 점수보다 "과제당 비용과 한도 소진 속도"를 직접 재야 한다는 근거다. 같은 주 [[2026-11-24-google-gemini-4-neon-launch]]의 쿼터 논란(Antigravity)과 맞물려 "정액제 한도는 공급자가 바꿀 수 있는 변수"라는 AX 운영 교훈을 준다.

## 출처

- [OpenAI may be in cost control mode](https://micjm.com/blog/openai-is-in-cost-control-mode/) ([[raw/2026-11/openai-gpt-6-2-cost-control]])
- [HN: OpenAI cuts GPT-6.2 usage](https://news.ycombinator.com/item?id=50651117) (X 원문 링크, 미확인)
