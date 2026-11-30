---
type: update
date: 2026-11-20
tools: []
importance: medium
uses: [ax]
source: https://thinkingmachines.ai/news/inkling-2-mini/
---

# 오픈 가중치 "루프 트랜스포머"의 등장 — Thinking Machines Inkling 2 Mini(11-20), Z.ai GLM-5.4(11-23)

## 무엇이 있었나

같은 층을 여러 번 되풀이해 통과시키는 **루프(looped) 트랜스포머**가 사흘 간격으로 두 번 공개됐다. 파라미터를 늘리지 않고 "생각 깊이"만 늘리는 구조다.

- **Inkling 2 Mini**(Thinking Machines Lab, 11-20, HN 1,491점): 총 26.4B·활성 3.4B(루프 포함 5.4B)의 MoE, 메모리 약 20GB. 24층 중 중간 두 블록을 토큰당 3회 반복해 48층분을 통과한다. 가중치 공개(라이선스는 페이지에 미기재), 32GB 이상 Mac에서 Ollama로 구동 가능.
  - 자사 보고: DeepSWE v1.1 48.2%, SWE-bench Verified 79.2%, Terminal Bench v2.1 71.6%, BrowseComp 79.0%, MCP Atlas 82.7%. 반면 다회전 대화(MultiChallenge 50.0%)·복합 제약(33.4%)은 Qwen3.8-27B에 뒤지고, 지식은 루프로 늘지 않는다고 스스로 밝혔다.
  - 제3자: Vals는 CyberBench에서 Claude Opus 5.5와 동률이며 비용은 1/4 미만이라고 했고, Soumith Chintala는 DGX Spark에서 약 75 tok/s, 체감은 "Qwen 3.8 27B 정도"라고 보고했다(Latent Space 인용).
- **GLM-5.4**(Z.ai, 11-23, HN 1,189점): 자사 첫 루프 트랜스포머. 벤치마크 수치는 글에 없고 가중치는 "안전 보강 후 공개 예정", 일반 API 없이 Coding Plan 구독으로만 접근. Simon Willison은 펠리컨 시험 결과를 "솔직히 별로"라고 평했다([Simon](https://simonwillison.net/2026/Nov/23/glm-54/)).

## 왜 중요한가

- 노트북급 하드웨어에서 코딩 에이전트 성능이 상당 수준으로 올라오는 흐름이다. 단 위 수치는 대부분 개발사 보고이며, 독립 검증은 Vals 등 일부에 한정된다.
- 같은 주 HN에서 로컬 AI 입문 가이드(Inkling·Qwen·Unsloth, 783점)와 Qwen3.8-27B 10GB 양자화(NariQ, 196점)도 화제였다 — 로컬 모델 관심이 커진 주간이다(제목 수준).

## 활용 포인트

- AX: 민감 데이터를 외부로 보내기 어려운 업무에 "사내 단말 구동 모델"을 검토할 근거가 하나 늘었다. 다만 다회전 대화·복합 지시에서 약하다는 개발사 자체 고지를 업무 적합성 판단에 반영한다.

## 출처

- [Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/) · [GLM-5.4](https://z.ai/blog/glm-5.4)(본문 직접 수집은 비어 Simon 글로 대체) ([[raw/2026-11/2026-11-20-thinking-machines-inkling-2-mini]])
- 선행: [[2026-11-05-thinking-machines-inkling-2-small]]
