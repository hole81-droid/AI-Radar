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

## 후속 (2026-12-05) — OpenAI·Anthropic 공동성명, 별개의 암호학 취약점 추가 발견

2026-12-05 OpenAI·Anthropic이 공동성명을 발표했다 — 양사가 **각자 별도로**(공동 프로젝트
아님) 미공개 모델로 테스트하던 중 인터넷 암호화 일부에서 수학적 약점을 추가로 발견했다고
밝혔다. 양사는 이번 발견이 **위에서 다룬 격자(lattice) 암호 연구와는 무관한 별개**라고
명시했다 — 혼동하지 말 것.

- 핵심 문구: "취약점은 근본 수학 자체에 있으며 원래부터 존재해왔다" — AI가 새 결함을
  만든 게 아니라 기존 결함을 찾아낸 것이라는 설명.
- 구체적 알고리즘·시스템명(RSA·타원곡선 등)은 공개하지 않았고 발견 시점도 "최근 몇
  달"로만 언급. 가장 강력한 모델들에 대한 보안 통제를 강화한다고 밝힘.
- 즉각적 공개 위협은 아니라고 선을 그었으나, **포스트 퀀텀 전환 완료 목표를 "몇 년
  뒤"에서 2027년 상반기로 앞당긴다**고 발표 — 12-02 NSA "즉시 전환" 권고와 같은 흐름.
  HN 반응 Anthropic 공지 670점·OpenAI 공지 89점.
- 같은 날 HN에서 "Yes, P-256 is probably cooked"(130점)·"Google rushed to swap Chrome
  P-256 key 11 days before NSA AI crypto warning"(49점) 등 타원곡선(P-256) 관련 추측이
  동반됐으나, 공동성명 자체는 어떤 곡선·알고리즘인지 특정하지 않았다 — 추측과 공식
  확인을 구분해서 읽을 것.

## 후속 (2026-12-06) — 커뮤니티 추측 계속, 공식 확인은 여전히 없음

공동성명이 어떤 곡선·알고리즘을 가리키는지 특정하지 않은 채로 하루 이틀이 더 지나며
커뮤니티 추측이 이어졌다. HN에 "How fast can you break an elliptic curve?"(174점,
ecdlp.live — 타원곡선 이산로그 문제를 직접 체감하게 하는 인터랙티브 툴)가 올라왔고,
AI Frontier Korea(노정석)도 EP126에서 "RSA가 뚫린다면?"을 주제로 다뤘다(둘 다
12-06). **둘 다 새로운 사실을 추가하지는 않았다** — 기존 공동성명(12-05)이 공개한
정보 이상의 구체적 확인은 여전히 없고, 커뮤니티가 "어떤 암호체계일까"를 계속 추측하는
단계다. 공식 확인이 나오면 이 절을 갱신할 것.

## 후속 (2026-12-09) — Anthropic, Claude의 암호 공격 연구 자체를 정책으로 금지

Anthropic이 Claude의 사용정책을 개정해 **"널리 쓰이는 암호를 깨는 새로운 방법을 찾는
연구"** 자체를 금지했다. 현행 표준 알고리즘 공격, 포스트 퀀텀 대체 알고리즘 공격,
보안 통신 프로토콜 설계 연구를 포괄하며, Opus 5.5·Fable 5.2·Mythos 5.2 세 모델
전체에 적용된다. Cyber Verification Program(보안 전문가 대상 확장 권한 프로그램)
가입자도 예외 없이 적용 대상이다.

- **계기**: 12-02 NSA의 "즉시 전환" 권고(위 후속 참조)가 **"AI 기업들의 암호 취약점
  공개"를 근거로 들었다는 보도**가 나온 뒤, Anthropic·Google·OpenAI가 NSA 요청에
  따라 AI를 통한 암호학 연구를 일시 중단했다는 사실이 확인됐다.
- Anthropic 공동창업자·Responsible Scaling Officer **Sam McCandlish**: "AI의 수학·
  암호학 역량이 빠르게 향상되고 있어 안전장치도 그 속도를 따라가야 한다."
- 영향 범위는 작다 — Opus 세션의 0.006% 미만으로 추정(Anthropic 자체 추산). 암호
  추가·구식 암호 설정 갱신 같은 **방어적 활용은 계속 허용**되나, 선의의 암호학
  연구도 함께 걸릴 수 있다는 우려가 제기됨.
- 양사의 포스트 퀀텀 전환 완료 목표(2027년 상반기, 12-05 후속 참조)는 그대로 유지.

**판단**: 이 저장소에 기록된 "AI가 찾은 암호학 취약점" 계열 사건(이번 lattice 연구,
07-28 HAWK·AES 선행 연구, 12-05 공동성명)이 결국 **발견 공개 → 업계 전환 가속
(NSA 권고) → 발견 능력 자체의 정책적 억제**라는 3단계로 이어진 사례로 정리된다.
AI 역량이 보안 연구개발(공격·방어 양쪽)에 미치는 영향을 다루는 조직은 "발견했을
때의 공개 절차"뿐 아니라 "그 역량 자체를 어떻게 제한할 것인가"도 거버넌스 설계에
포함해야 한다는 시사점.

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
- [Anthropic — Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) (12-05 후속, HN 670점)
- [OpenAI — 동일 공동성명](https://openai.com/index/joint-statement-recent-advances-cryptography/) (HN 89점)
- [Simon Willison — Quoting Joint statement from OpenAI and Anthropic](https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/)
- [CoinDesk — Anthropic's Claude can no longer be used to break widely used encryption](https://www.coindesk.com/tech/2026/12/09/anthropic-s-claude-can-no-longer-be-used-to-break-widely-used-encryption) (12-09 후속)
- [Dataconomy — Anthropic Bans Claude From Helping Break Encryption](https://dataconomy.com/2026/12/09/anthropic-bans-claude-from-helping-break-encryption/) (12-09 후속)
- raw/2026-12/anthropic-lattice-cryptography-quantum-algorithm.md
- [[raw/2026-12/latent-space-nsa-post-quantum-alert]]
- raw/2026-12/openai-anthropic-joint-statement-cryptography.md
