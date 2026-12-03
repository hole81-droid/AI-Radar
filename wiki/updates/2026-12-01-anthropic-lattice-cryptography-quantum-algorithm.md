---
type: update
date: 2026-12-01
tools: [claude]
importance: high
uses: [ax]
source: https://www.aljazeera.com/economy/2026/12/1/anthropic-unveils-algorithm-that-could-theoretically-break-post-quantum-enc
---

# 미공개 Claude 모델이 격자(lattice) 포스트 퀀텀 암호의 이론적 양자 공격법 발견

## 무엇이 있었나

Anthropic이 미공개 Claude 모델들을 활용해 NIST가 표준화한 포스트 퀀텀 암호 ML-KEM·
ML-DSA(FIPS 203·204, 격자 기반)의 수학적 토대를 공략하는 **이론적 양자 알고리즘**을
발견했다고 2026-11-30~12-01 공개했다. 논문 4편(총 541쪽, Lean 4 형식검증 증명 포함,
GitHub 공개 — 주요 정리 132개·중간 정리 190개)으로 구성되며, 1편이 핵심 양자 알고리즘,
나머지 3편은 구조화되지 않은(unstructured) 격자 암호 일반의 안전성 근거를 보강하는
이론 작업이다. 발표 전 미국 정부와 독립 암호학자들에게 사전 공유했다.

독립 기구 Cryptography Incident Review Group(CIRG)이 검토 의견을 냈다 — 수학적으로는
유효하지만 "현행 NIST 표준을 무력화하기엔 한참 못 미친다", 공격은 비대칭적(asymptotic)이라
현재 규모가 아니라 미래의 훨씬 커진 시스템을 이론적으로 위협할 뿐이며, 필요한 양자 연산
규모가 동등한 고전 연산보다 훨씬 크다고 평가했다. CIRG는 포스트 퀀텀 전환을 지체 없이
계속하고 하이브리드 암호 방식을 쓰라고 권고했다.

## 왜 중요한가 (비개발자 관점)

[[2026-07-28-claude-mythos-post-quantum-crypto-break]]가 다룬 HAWK(격자 기반 전자서명
후보, 실질적 취약점)·AES(고전 대칭키, 공격 고도화)와 달리 이번 대상은 **이미 표준으로
확정된** ML-KEM·ML-DSA이고, 공격도 아직 존재하지 않는 대규모 양자컴퓨터를 전제로 한
순수 이론 수준이다. 그런데도 HN에서 793점·댓글 436개의 큰 반응을 끌었다 — The Block은
"완전한 nothingburger"라는 제목으로 보도했지만, 동시에 "AI가 2년 넘게 검증된 표준의
수학적 토대까지 새 공격 각도를 찾아낸다"는 사실 자체가 반복되고 있다는 점(야코비안
추측, 페르마 마지막 정리, HAWK에 이어)에서 계속 주목받는다.

## 활용/시사점

- **AX**: 보안팀이 있는 조직은 "AI가 만든 이론적 취약점 보고"를 받았을 때 즉시 패닉하지
  말고 독립 검토기구(이번 CIRG처럼)의 2차 평가를 함께 확인하는 절차를 마련해둘 필요가
  있다 — 이번 사례는 회사 자체 발표와 독립 검토가 같은 날 함께 나온 좋은 선례다.
- 포스트 퀀텀 전환을 이미 진행 중인 조직에는 "하이브리드 암호 방식 채택"이라는 CIRG
  권고가 실무 체크포인트로 바로 쓸 수 있다.

## 후속 (2026-12-02~03) — NSA가 "즉시 전환" 경보로 격상, 7개 대기업 공동성명

이 발견 직후 **NSA가 2026-12-02 미국 국가안보 시스템 소유자·공급업체에 포스트 퀀텀
암호화로 "즉시(immediately)" 전환하라고 권고**했다 — Anthropic의 비공개 사전 공유가
계기였다. NSA·CISA·백악관은 별도 성명에서 "즉각적이고 광범위한 위협"은 아니라고
평가하되 "빠른 진화"에 대비하라고 촉구했다.

- **Cloudflare·Amazon·Anthropic·Apple·Google·Microsoft·OpenAI·Oracle**이 NIST
  포스트 퀀텀 표준의 "빠른 채택"을 공동 지지하는 성명 발표.
- 금지 대상: AES-256 미만, SHA-384/512 미만 알고리즘. 권장 대안: ML-KEM·ML-DSA.
  Cloudflare 자체 보고 "트래픽의 73%가 이미 포스트 퀀텀 암호화 사용 중".
- Cloudflare CEO **Matthew Prince**는 X에서 "양자컴퓨터와는 무관하다"고 선을 그었다
  (Simon Willison이 같은 날 블로그에 인용).
- 보안연구자 Filippo Valsorda는 경고가 널리 쓰이는 256비트 타원곡선에 대한 것일
  가능성을 제기(구체적 확인은 안 됨).
- 커뮤니티 반응: "Mozilla is accelerating its post-quantum transition after NSA
  advisory"(HN 49점), "Post-quantum key exchange in Tailscale v1.106"(HN 203점).

**판단**: CIRG의 "현행 표준엔 못 미침" 평가와 NSA의 "즉시 전환" 권고가 동시에 존재하는
것은 모순이 아니다 — CIRG는 "지금 당장의 위협"이 아니라고 봤고, NSA는 "미래의 더 큰
양자컴퓨터·더 오래 보관되는 데이터"를 전제로 선제 대응을 권고한 것이다. 다만 이번
사례는 AI가 찾은 이론적 취약점 하나가 **산업 전반의 암호 전환 일정을 실제로 앞당긴**
구체적 선례로 기록할 가치가 있다.

## 관련 페이지

- [[2026-07-28-claude-mythos-post-quantum-crypto-break]] — 같은 계열의 선행 연구(HAWK·AES)
- [[2026-10-16-anthropic-claude-ecdsa-curve-origins]] — Claude의 암호학 연구 활용 사례

## 출처

- [Al Jazeera](https://www.aljazeera.com/economy/2026/12/1/anthropic-unveils-algorithm-that-could-theoretically-break-post-quantum-enc)
- [TechXplore](https://techxplore.com/news/2026-12-anthropic-theoretical-encryption-internet.html)
- [The Block — "A complete nothingburger"](https://www.theblock.co/news/ecosystems/2026-12-01-a-complete-nothingburger-anthropic-releases-lattice-cryptography-research-says-findings-pose-no-practical-threat-today-448218)
- [CIRG 독립 검토 성명](https://cirg.org/statements/1/) (HN 793점)
- [Latent Space [AINews] — NSA, Frontier Labs, and Hyperscalers Raise Highest Alert to Move to Post-Quantum Cryptography Now](https://latent.space/p/ainews-nsa-frontier-labs-and-hyperscalers-raise-highest-alert-to-move-to-post-quantum-cryptography-n/) (12-02~03 후속)
- [Simon Willison — Quoting Matthew Prince](https://simonwillison.net/2026/Dec/3/matthew-prince/)
- raw/2026-12/anthropic-lattice-cryptography-quantum-algorithm.md
- [[raw/2026-12/latent-space-nsa-post-quantum-alert]]
