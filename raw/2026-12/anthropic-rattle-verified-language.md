# Rattle: Anthropic의 형식검증 가능 프로그래밍 언어

> 원문: https://github.com/anthropics/rattle (2026-12-19 WebFetch)
> HN: https://news.ycombinator.com/item?id=50953345 (466점, 2026-12-18)

## What It Is

Rattle은 Anthropic이 공개한 **연구 프리뷰 단계의 Rust 유사 의존타입 언어**다.
"LLM이 대부분의 코드를 작성하는 시대에 올바르고 안전한 소프트웨어를 만드는 것"을
목표로, 프로그램을 실행 바이트 수준까지 형식 검증할 수 있게 설계했다.

## 핵심 구조

- **AnTT**: Rattle의 증명 보조 시스템. Cartesian cubical type theory + higher
  inductive types를 구현하며, **Lean의 Mathlib(~23만 개 정리)을 AnTT 라이브러리로
  번역**해 포함한다 — 여기에는 일반화 리만가설(GRH)의 Lean 증명 번역본도 포함된다.
- 함수에 `requires`/`ensures` 계약을 AnTT로 작성 → 컴파일러 MIR 위의 증명 의무로
  승격 → 검증된 백엔드가 x86 Linux 실행파일까지 의미 보존을 증명.
- 컴파일러 자체도 AnTT로부터 부트스트랩됨.

## 검증된 애플리케이션 사례

- 표현식 언어 컴파일러(의미론→x86 바이트 전체 증명)
- zlib 압축해제 — libdeflate 대비 약 1.5배 빠르면서 AVX-512 어셈블리까지 전량 검증
- 레이트레이서 — 물리(실수) → 부동소수점 → SIMD/스레드까지 증명
- 포멀 x86 모델 위에서 리눅스 부팅 — GCC·Python·Java JIT·nginx·Doom·Lean 자체 실행

## 한계·주의사항

- 악의적/신뢰 불가 코드에 대한 보안 감사 미실시, AnTT·Rattle 양쪽에 알려진 구멍 존재.
- 부트스트랩은 미검증 AnTT+Rust 툴체인에 의존. x86/Linux 모델까지의 증명은
  "일치 테스트"이지 "증명"은 아님(프로세서 버그 없음 등 환경 가정).
- **연구 프리뷰 — 유지보수·기여 받지 않음.** Apache 2.0, Copyright 2026 Anthropic PBC.
- `skills/` 폴더에 Agent Skills 형식의 AI 모델 통합 포함.

## 왜 중요한가 (스캔 메모)

같은 주 Alpöge-Anon-Claude 리만가설 증명 논란([[2026-11-20-anthropic-alpoge-riemann-hypothesis-claim]])에서
핵심 쟁점이 "검증 가능한 방식으로 AI 산출물을 공개했는가"였는데, Rattle의 AnTT가
바로 그 논란에 쓰인 것과 같은 계열의 Lean/Mathlib 번역 증명 체계를 일반 프로그램
검증에 적용한 것이다. "AI가 작성한 코드를 어떻게 신뢰할 것인가"라는 같은 질문에 대한
Anthropic의 인프라 차원 답변으로 읽힌다.
