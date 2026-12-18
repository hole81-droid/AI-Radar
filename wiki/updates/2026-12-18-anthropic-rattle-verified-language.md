---
type: update
date: 2026-12-18
tools: [claude]
importance: medium
uses: [course, ax]
source: https://github.com/anthropics/rattle
---

# Anthropic, 형식검증 가능 프로그래밍 언어 "Rattle" 연구 프리뷰 공개

## 무엇이 있었나

Anthropic이 **Rattle**이라는 Rust 유사 의존타입 언어를 연구 프리뷰로 공개했다(HN 466점,
2026-12-18). 목표는 "LLM이 대부분의 코드를 작성하는 시대에, 사람이 이해하지 못해도
프로그램이 실행 바이트 수준까지 올바르다는 것을 증명할 수 있게" 하는 것이다.

- 함수에 `requires`/`ensures` 계약을 **AnTT**(Rattle의 증명 보조 시스템, Cartesian cubical
  type theory 기반)로 작성 → 컴파일러 MIR 위의 증명 의무로 승격 → 검증된 백엔드가
  x86 Linux 실행파일까지 의미 보존을 증명하는 구조.
- AnTT는 **Lean의 Mathlib(약 23만 개 정리)을 통째로 번역해 포함**하며, 여기에는
  일반화 리만가설(GRH)의 Lean 증명 번역본도 들어 있다.
- 검증 사례: zlib 압축해제(libdeflate 대비 ~1.5배 빠름, AVX-512 어셈블리까지 검증),
  레이트레이서(물리→부동소수점→SIMD/스레드), 포멀 x86 모델 위에서 리눅스 부팅
  (GCC·Python·Java JIT·nginx·Doom·Lean 자체 실행까지 확인).
- 한계: 악의적 코드에 대한 보안 감사 미실시, AnTT·Rattle 양쪽에 알려진 구멍 존재.
  x86/Linux 모델까지의 증명은 "일치 테스트"이지 완전한 증명은 아니다(프로세서 버그
  없음 등 환경 가정 포함). **유지보수·기여 받지 않는 연구 프리뷰** 단계.

## 왜 중요한가

같은 주 Anthropic 수학자 Alpöge의 "검증 불가능하게 난독화된 증명 공개" 논란
([[2026-11-20-anthropic-alpoge-riemann-hypothesis-claim]])에서 핵심 쟁점이 "AI 산출물을
검증 가능한 방식으로 공개했는가"였다. Rattle의 AnTT는 그 논란에 쓰인 것과 같은
Lean/Mathlib 계열 형식검증 체계를 **일반 프로그램**(암호·압축·그래픽 등)에 적용한
것이다 — "AI가 작성한 코드를 사람이 다 읽지 못해도 어떻게 신뢰할 것인가"라는 같은
질문에 대한 Anthropic의 인프라 차원 답변으로 읽힌다.

## 활용 포인트

- 강의: "AI 코드 산출물 검증" 주제에서 테스트·코드리뷰와 대비되는 "형식 검증" 접근을
  소개하는 최신 사례. 다만 연구 프리뷰 단계라 실무 도입 사례는 아직 없다.
- AX: 금융·보안처럼 "틀리면 안 되는" 코드 영역에서 형식 검증 스타트업(Harmonic·
  Theorem·Axiom Math 등, [[2026-11-20-anthropic-alpoge-riemann-hypothesis-claim]] 참조)이
  부상하는 흐름과 같은 맥락 — 빅테크가 직접 언어·툴체인을 내놓기 시작했다는 신호.

## 출처

- [GitHub — anthropics/rattle](https://github.com/anthropics/rattle)
- [HN(466점)](https://news.ycombinator.com/item?id=50953345)
- raw: [[raw/2026-12/anthropic-rattle-verified-language]]
