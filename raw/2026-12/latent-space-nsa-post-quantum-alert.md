# NSA, Frontier Labs, and Hyperscalers Raise Highest Alert to Move to Post-Quantum Cryptography Now — 수집 메모

원문: https://latent.space/p/ainews-nsa-frontier-labs-and-hyperscalers-raise-highest-alert-to-move-to-post-quantum-cryptography-n/
(Latent Space [AINews], 2026-12-03 06:03 UTC 게시, 2026-12-02 사건 다룸. WebFetch로 정독 수집)

## 핵심 사건

- NSA가 **2026-12-02**, 미국 국가안보 시스템 소유자·공급업체에 포스트 퀀텀(PQ) 암호화로의
  "즉시(immediately)" 전환을 권고.
- 배경: 프론티어 AI 랩(Anthropic)이 현재 암호화 기술의 (이론적) 취약점을 비공개로 먼저
  공개(disclosure)했기 때문 — [[2026-12-01-anthropic-lattice-cryptography-quantum-algorithm]]의
  CIRG 격자암호 논문과 같은 시점.
- Cloudflare CEO Matthew Prince가 X에서 "양자컴퓨터와는 무관하다"고 명확히 함(Simon
  Willison 블로그가 같은 날 인용, https://simonwillison.net/2026/Dec/3/matthew-prince/).
- NSA·CISA·백악관 별도 성명: "즉각적이고 광범위한 위협"은 아니라고 평가하되 "빠른
  SI(초지능?/상징 불명) 진화"에 대비하라고 촉구.

## 기업 공동 대응

Cloudflare·Amazon·Anthropic·Apple·Google·Microsoft·OpenAI·Oracle이 NIST PQ 표준의
"빠른 채택"을 공동 지지하는 성명 발표.

## 구체적 기준

- 금지 대상: AES-256 미만, SHA-384/512 미만 알고리즘.
- 권장 대안: ML-KEM, ML-DSA 등 양자 저항 암호화 알고리즘.
- Cloudflare 자체 보고: "트래픽의 73%가 이미 포스트 퀀텀 암호화 사용 중".

## 우려·반론

- 보안연구자 Filippo Valsorda: 경고가 널리 쓰이는 256비트 타원곡선에 대한 것일 가능성
  제기(구체적 확인 안 됨).
- 하드웨어에 고정된 신뢰 루트(trust root)를 가진 기기군의 전환이 명시 우선순위.

## 커뮤니티 반응 (HN)

- "Mozilla is accelerating its post-quantum transition after NSA advisory" (HN 49점)
- "Post-quantum key exchange in Tailscale v1.106" (HN 203점)
- "Joint statement from Anthropic et al. on transition to post-quantum cryptography" — X
  게시물 경로로만 확인(공식 anthropic.com 페이지 직접 URL 미확인)
