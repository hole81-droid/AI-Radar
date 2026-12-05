# OpenAI·Anthropic 공동성명 — "최근 암호학 발견에 대하여"

- 원문(Anthropic): https://www.anthropic.com/news/joint-statement-cryptography (HN 670점)
- 원문(OpenAI): https://openai.com/index/joint-statement-recent-advances-cryptography/ (HN 89점)
- Simon Willison 인용: https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/ (2026-12-05)
- 2차 보도: The Block(https://www.theblock.co/news/ecosystems/2026-12-05-openai-anthropic-say-their-ai-models-found-weaknesses-in-internet-cryptography-as-binance-river-move-coins-450786),
  the-decoder(https://the-decoder.com/openai-and-anthropic-confirm-unreleased-ai-models-found-weak-spots-in-internet-encryption-prompting-a-mid-2027-upgrade/)

## 수집 요약 (2026-12-06 수집)

- 2026-12-05 OpenAI·Anthropic 공동성명: 양사가 **각자 별도로**(공동 프로젝트가 아님) 미공개
  모델로 테스트하던 중 인터넷 암호화 일부에서 수학적 약점을 발견했다고 공개.
- 핵심 문구: "이 취약점은 근본 수학 자체에 있으며 원래부터 존재해왔다(always existed)."
  AI가 새로 만든 결함이 아니라 기존에 있던 것을 AI가 찾아낸 것이라는 뜻.
- **2026-12-01 Anthropic 격자(lattice) 암호 연구([[2026-12-01-anthropic-lattice-cryptography-quantum-algorithm]])와는
  무관한 별개 발견**이라고 양사가 명시. 구체적 알고리즘·시스템명(RSA·타원곡선 등)은
  공개하지 않았고, 발견 시점도 "최근 몇 달"로만 언급. 어떻게·언제 발견했는지에 대한
  세부사항은 비공개 유지, 가장 강력한 모델에 대한 보안 통제를 강화한다고 밝힘.
- 즉각적인 공개 위협은 아니라고 선을 그었으나, **포스트 퀀텀 암호(PQC) 전환 완료 시점을
  "몇 년 뒤"에서 2027년 상반기로 앞당긴다**고 발표.
- NSA는 2026-12-02 발표(위 기존 페이지에 기록)에서 이 발견을 근거로 언급한 바 있음 — 이번
  공동성명은 그 흐름의 연속.
- 같은 날 HN에서 "Yes, P-256 is probably cooked"(130점)·"Google rushed to swap Chrome
  P-256 key 11 days before NSA AI crypto warning"(49점) 등 타원곡선(P-256) 관련 추측성
  논의가 동반됐으나, 공동성명 자체는 어떤 곡선·알고리즘인지 특정하지 않음 — 추측과
  공식 확인을 구분해서 기록할 것.
