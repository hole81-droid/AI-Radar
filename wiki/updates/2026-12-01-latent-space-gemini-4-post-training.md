---
type: update
date: 2026-12-01
tools: [gemini]
importance: medium
uses: [course]
source: https://www.latent.space/p/gemini-4-post-training
---

# Latent Space, Gemini 4 포스트트레이닝 방법론 공개 인터뷰 — "벤치마크가 아니라 행동으로 모델을 낸다"

## 무엇이 있었나

Latent Space(swyx)가 2026-12-01 Google DeepMind의 Gemini 포스트트레이닝 리드 Melvin
Johnson과 Omar Sanseviero를 초청해 Gemini 4의 포스트트레이닝(사전학습 이후 미세조정·강화학습
단계) 방법론을 공개했다.

- 포스트트레이닝 팀이 담당하는 3개 축: **capability(역량)·behavior(행동)·usability(사용성)**
- 채점(grading) 설계가 "엔지니어링 리뷰어를 모사" — 코드 패치가 기술적으로 맞아도
  "머지 가능(mergeable)"하지 않으면 실패로 채점한다.
- Google 내부 에이전틱 코딩 플랫폼 **Antigravity의 내부 사용자 10만 명+**로부터 받은
  피드백을 학습 신호로 써서 다일(multi-day) 엔지니어링 과제 성능을 끌어올렸다.
- 같은 원칙을 MoE(Mixture-of-Experts) 라우팅에도 적용 — 전문가 배치를 TPU 토폴로지에
  맞춰 칩 간 트래픽을 최소화.
- 모델이 **50회 이상의 툴 호출**에 걸쳐 맥락을 유지하는 능력은 이 다일 과제 학습 분포에서
  나온다.

## 왜 중요한가 (비개발자 관점)

프론티어 모델 랩이 "무엇을 출시했는가"가 아니라 "**어떻게 평가·학습시켰는가**"를 직접
공개하는 경우는 드물다. 특히 "기술적으로 맞아도 머지 가능하지 않으면 실패"라는 채점
기준은, AI 역량 평가를 설계하는 모든 조직(벤더든 기업 내부 교육 과정이든)에 바로 쓸 수
있는 틀이다 — 정답 여부가 아니라 "실제로 업무에 쓸 수 있는가"를 기준으로 평가해야 한다는
원칙을 프론티어 랩이 스스로 실천하고 있다는 사례.

## 활용/시사점

- **강의**: AI 역량 평가 모듈에서 "정답 채점"과 "실무 적용 가능성 채점"의 차이를
  설명하는 실제 사례로 쓸 수 있다 — Gemini 4의 "mergeable" 기준이 좋은 예시.
- **AX**: 내부 AI 도입 파일럿을 평가할 때도 "기술적으로 작동하는가"가 아니라
  "그대로 업무에 반영 가능한가"를 기준으로 삼으라는 벤치마크 설계 시사점.
- 출처는 Latent Space(1차 구루 채널, 2026-11-16 신뢰 소스 지정) — 추가 2차 확인 없이
  채택.

## 관련 페이지

- [[2026-10-28-google-deepmind-gemini-4-carbon-launch]] — Gemini 4 Carbon 출시(모델 자체)
- [[2026-11-24-google-gemini-4-neon-launch]] — Gemini 4 Neon 출시

## 출처

- [Latent Space — How Google DeepMind Post-Trains Gemini 4](https://www.latent.space/p/gemini-4-post-training)
- raw/2026-12/latent-space-gemini-4-post-training.md
