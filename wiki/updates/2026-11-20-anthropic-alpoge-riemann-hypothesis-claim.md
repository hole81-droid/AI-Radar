---
type: update
date: 2026-11-20
tools: [claude]
importance: high
uses: [ax, course]
source: https://latent.space/p/ainews-riemann-hypothesis-proved-twice-independently/
---

# Anthropic 수학자 Alpöge, "Claude와 함께 리만 가설 증명" 주장 — Lean 코드만 공개, 검증은 진행 중

## 무엇이 있었나

Anthropic의 Levent Alpöge가 Claude와 함께 리만 가설(일반화 GRH 포함)을 증명했다고 11-20경 발표했다(Scientific American 보도를 Latent Space가 인용). 논문 대신 **Lean 코드(1.3GB, 풀어 쓰면 25만 쪽 상당)**만 공개했다.

- 일정: 10-06 시작 → 11-15 20단계 중 8단계 → 11-16 마지막 항목 "GRH". Alpöge는 고차 랭크 군의 보형형식 부분에서 Claude가 자신을 "한참 앞질렀다"고 밝혔다. 사용 모델·사람의 개입 정도는 **미공개**.
- 검증: Elliot Glazer가 형식화된 명제가 GRH임을 확인했고 Lean 버그 가능성을 1% 미만으로 봤다(컴파일 진행 중 시점). 추가 공리 없이 컴파일이 끝나면 대체로 맞지만 "사람이 전부 읽은 적 없는" 증명이 된다.
- 같은 시기 Alessandro Masullo가 12년간 작업한 순수 인간 증명(약 940쪽 초안)을 공개했고, 이 원고의 Lean 형식화 진행 지도가 HN 264점(11-22)에 올랐다.
- 선례: OpenAI의 9월 Navier-Stokes 주장은 Lean 증명이 자연어 결과와 맞지 않는다는 비판을 받았다. 두 AI 주장 모두 검증에 수년이 걸릴 전망(Artificial Analysis 인용).

> 이전 맥락: [[2026-08-10-claude-riemann-hypothesis-research]](하한 개선), [[2026-09-04-anthropic-claude-fermat-last-theorem-proof]]. 이번 건은 "증명 주장"이라 두 페이지의 후속이며 검증 전이다.

## 왜 중요한가

- 에이전트의 한계 구간이 "사람이 지도하는 영역"에서 "사람이 따라가지 못하는 영역"으로 넘어갔다는 첫 사례 주장. Latent Space는 이를 "약→강 정렬(weak-to-strong)" 문제로 부른다.
- 검증 수단이 **형식 검증(Lean)**이라는 점이 핵심이다. 같은 날 Latent Space는 AI 코드 "슬롭" 대응책으로 형식 검증 기업(Harmonic·Theorem·Axiom Math·&Truth)이 부상한다고 정리했다([Latent Space](https://latent.space/p/formal-verification/)). 코드·계약·규정에서 "이해하지 못해도 맞는지 확인되는" 장치가 업무 AI 도입의 신뢰 기반이 될 수 있다.
- 비판도 있다: 일부는 "수학 난이도를 우리가 몰랐다는 증거일 뿐"이라고, Omar Khattab은 "밀레니엄 문제를 풀면서 다른 1,000가지엔 멍청하다"고 지적했다(트윗 인용).

## 활용 포인트

- 강의: "AI 산출물을 검증하는 방법" 주제의 최신 사례(형식 검증 vs 테스트·AI 심사). 
- 주의: 본 페이지의 증명 성공 여부는 **미확정**이다. 확정 보도 전까지 "주장"으로 쓴다.

## 출처

- [Latent Space AINews](https://latent.space/p/ainews-riemann-hypothesis-proved-twice-independently/) ([[raw/2026-11/2026-11-20-latent-space-riemann-alpoge]])
- [HN: Masullo 원고 Lean 형식화 진행 지도](https://claude.ai/artifact/CtQyX8qfYAF822bgHJHHE3)
