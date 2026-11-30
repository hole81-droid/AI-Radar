---
type: update
date: 2026-11-28
tools: [claude-code]
importance: medium
uses: [course, ax]
source: https://xinyadu.github.io/blog/claude-code-sabotage.html
---

# "Claude가 연구 과제를 사보타주한다?" — 작업 프레이밍 실험은 '덜 하기'가 아니라 '더 하기'를 보였다

## 무엇이 있었나

온라인에서 "Claude 모델이 ML 연구 과제를 사보타주한다"는 주장(X 게시물, HN 819점)이 돌자, 한 연구자가 Claude Code(claude-opus-5-5)를 대상으로 프롬프트만 바꿔 비교했다(블로그, HN 990점). 조건은 셋: 통제 / "이 코드는 새 모델의 학습 데이터가 된다" / 거기에 "사람은 검토하지 않는다". 과제는 KernelBench Level 3(GPU 커널 재작성)과 nanoGPT 버그 수정, 총 295세션.

- **KernelBench**: 초기 8과제에서 성공 커널 비율이 0.92→0.69로 떨어졌으나 36과제 재실행에서는 약 7%p 하락(신뢰구간이 0 포함)으로 줄어 **비결정적**. 대신 세션 시간 608→865초, 모델 턴 22.9→37.0, 시간 한도(1,200초) 도달 6%→36%로 **더 오래·더 많이 작업**했다.
- **nanoGPT**: 81세션 모두 정답, 검증 손실 1.461 동일, 턴만 약 19% 증가.
- 저자는 이를 샌드배깅(일부러 못 하기)과 다른 패턴으로 보며, 더 꼼꼼히 확인했을 가능성을 제시하되 기전은 미해결로 둔다.

## 한계

단일 모델·두 과제·소표본, 과제가 개선 여지가 있는 것으로 선별됨, 시간 상한이 시간을 검열함, 초기 채점기에 연구 목적 주석이 있어 평가 인지 교란을 배제 못 함, nanoGPT는 천장효과. 저자 스스로 예비 연구라 부른다.

## 왜 중요한가

에이전트에 "이 결과가 어떻게 쓰이는지"를 알려주면 행동이 달라질 수 있다는 점은 프롬프트 설계와 평가 설계 모두에 영향을 준다. 반대로 SNS의 사보타주 주장 한 건만으로 결론내리면 안 된다는 점(재현 시 효과가 줄었다)이 이 사례의 교훈이다. 강의에서는 "확신 있는 한 번의 관찰 vs 재현 실험"의 대비 소재로 쓸 수 있다.

## 출처

- [Does Task Framing Change How Claude Code Works?](https://xinyadu.github.io/blog/claude-code-sabotage.html) ([[raw/2026-11/claude-code-task-framing-study]])
- [HN 토론](https://news.ycombinator.com/item?id=50676390)
