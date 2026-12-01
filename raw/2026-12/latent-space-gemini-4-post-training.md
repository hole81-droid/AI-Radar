# Latent Space — "How Google DeepMind Post-Trains Gemini 4"

- 원문: https://www.latent.space/p/gemini-4-post-training (팟캐스트+글, 2026-12-01)
- 출연: Melvin Johnson(Gemini 포스트트레이닝 리드), Omar Sanseviero(Google DeepMind)

## 핵심 내용 (WebSearch 요약, 2026-12-02 수집, Latent Space 1차 채널 — 신뢰 소스)

- 포스트트레이닝 팀이 담당하는 3개 축: **capability·behavior·usability**
- 채점(grading) 설계가 "엔지니어링 리뷰어를 모사" — 코드 패치가 기술적으로 맞아도
  "머지 가능(mergeable)"하지 않으면 실패로 채점
- Google 내부 에이전틱 코딩 플랫폼 **Antigravity의 내부 사용자 10만 명+**로부터 받은 피드백을
  학습 신호로 활용 — 다일(multi-day) 엔지니어링 과제 성능을 끌어올리는 핵심 요소
- 같은 원칙이 MoE(Mixture-of-Experts) 라우팅에도 적용 — 전문가(expert) 배치를 TPU 토폴로지에
  맞춰 칩 간 트래픽을 최소화
- 모델이 **50회 이상의 툴 호출**에 걸쳐 맥락을 유지하는 능력은 다일 과제 학습 분포에서 나온다는 설명

## 메모
- 모델 자체 출시 발표가 아니라 **포스트트레이닝 방법론 공개 인터뷰**. 기존
  [[2026-10-28-google-deepmind-gemini-4-carbon-launch]]·[[2026-11-24-google-gemini-4-neon-launch]]와
  달리 "어떻게 만들었는가"를 다룸.
- "벤치마크가 아니라 행동(behavior)으로 모델을 낸다"는 프레이밍은 다른 매체(startuphub.ai 등)도
  같은 표현으로 보도.
