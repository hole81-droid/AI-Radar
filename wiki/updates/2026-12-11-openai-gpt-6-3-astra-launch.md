---
type: update
date: 2026-12-11
tools: [chatgpt, codex]
importance: medium
uses: [ax]
source: https://9to5mac.com/2026/12/11/openai-gpt-6-3-astra-announcement/
---

# OpenAI, GPT-6.3 Astra 출시 — 사용량 3배·API 속도 25%↑, 음성·영상 직접 인식

## 무엇이 있었나

OpenAI가 2026-12-11 **GPT-6.3 Astra**를 공개했다. GPT-6.2 Astra([[2026-11-17-openai-gpt-6-2-astra-sol-launch]])
대비 변화:

- **사용량**: Plus·Pro·Business 사용자에게 GPT-6.2 대비 **3배** 늘려 제공.
- **속도**: API 서빙 속도 **25%** 향상(standard·fast 모드 공통).
- **멀티모달**: 음성·영상을 직접 인식(최초 도입 — 기존엔 변환 과정을 경유).
- **코딩**: 기존 코드 관례(컨벤션) 준수가 개선됐고, 테스트 실패 시 자동으로 수정.
- **디자인**: GPT-6.2 대비 웹사이트 디자인 선호도가 80%↑(자체 평가, claimed·독립
  검증 미확인).
- 성능 주장: Terminal-Bench 4.1에서 Gemini 4 Neon·Claude Fable 5.2를 능가(자체 발표,
  claimed).
- 제공처: ChatGPT·Codex(Plus/Pro/Business/Edu/Enterprise 플랜).
- 가격: API 표준 요금은 GPT-6.2와 동일 유지(입력 $8/출력 $40, 백만 토큰당).

## 왜 중요한가

GPT-6 Astra 라인([[2026-09-04-openai-gpt-6-astra-launch]] 이후 Sol·Luna·Terra·Sol
런칭이 이어진 계열)의 최신 반복으로, 가격을 올리지 않고 사용량·속도·멀티모달 범위를
동시에 늘린 것이 특징이다. Codex 사용자에게도 같은 모델이 바로 적용돼 코딩 에이전트
품질에 직결된다.

## 활용/시사점

- **AX**: 기존 GPT-6.2 Astra 기반 워크플로를 쓰는 조직은 가격 변동 없이 사용량·속도
  혜택을 받는다 — 별도 마이그레이션 없이 체감 성능이 올라가는 사례.
- **강의**: "같은 가격에 사용량·속도가 늘어나는" 모델 개선 패턴을 설명할 때, 경쟁사
  Gemini 4 Neon·Claude Fable 5.2와의 벤치마크 주장(Terminal-Bench 4.1)을 비교 소재로
  쓸 수 있다 — 단, 독립 검증 전이므로 "자체 발표"임을 명시할 것.

## 출처

- [9to5Mac — OpenAI updates ChatGPT with Astra GPT-6.3 model (2026-12-11)](https://9to5mac.com/2026/12/11/openai-gpt-6-3-astra-announcement/)
- 관련: [[2026-11-17-openai-gpt-6-2-astra-sol-launch]] · [[2026-09-04-openai-gpt-6-astra-launch]] · [[chatgpt]] · [[codex]]
- raw: [[raw/2026-12/openai-gpt-6-3-astra-launch]]
