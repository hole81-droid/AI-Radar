---
type: update
date: 2026-12-17
tools: [claude]
importance: high
uses: [ax]
source: https://www.anthropic.com/conjectures
---

# Anthropic, "Claude Conjectures" 공개 — AI가 만든 생물학 가설 카탈로그 + 최대 $100M 그랜트

## 무엇이 있었나

Anthropic 생물학팀이 2026-12-17 **Claude Conjectures**를 공개했다. Claude 에이전트가
공개 유전체·단백질 데이터를 분석해 만들어낸 "증거로 뒷받침되지만 아직 실험으로 검증되지
않은" 생물학 가설 수백 건을 모은 공개 카탈로그다.

- 가설은 다양한 생물종·질문에 걸쳐 있고, 일부는 기존 유전학 원칙에 도전하거나 새로운
  의료 도구 후보를 제시하는 수준이다.
- Anthropic 자체 실험실에서 4개 가설에 대한 예비 증거(preliminary evidence)를 확보했다고
  밝혔다.
- 외부 연구자의 실험 검증을 유도하기 위해 **프로젝트당 현금 $120K + Claude 크레딧 $100K**,
  총 **최대 $100M** 규모의 그랜트를 함께 발표했다.
- 과정에서 쓰인 오픈소스 도구 2종(단백질 비교 알고리즘 **VIA-align**, 유전체 DB 커넥터
  **mgdb**)도 함께 공개했다.
- 투명성 원칙으로 "검증 결과가 가설을 반증하더라도(null finding) 공개한다"고 명시했다.

## 왜 중요한가

- "AI가 연구자 대신 가설을 생성하는 공동연구자"라는 포지셔닝을 구체적 그랜트 프로그램과
  함께 내놓은 사례 — Anthropic의 기존 과학 연구 행보([[anthropic-claude-drug-development]]
  신약개발, [[anthropic-claude-black-hole-physics-22-agents]] 이론물리)가 "자체 수행"
  중심이었다면, 이번엔 **외부 연구자에게 가설을 나눠주고 검증을 외주하는** 구조다.
- 같은 주(12-16·17) Anthropic 소속 수학자 Alpöge의 수학 증명 주장이 "검증 안 된 결과를
  비과학적으로 공개한다"는 학계 비판을 받은 것과 대비된다 —
  [[2026-11-20-anthropic-alpoge-riemann-hypothesis-claim]] 참조. Claude Conjectures는
  "검증 전 가설"임을 처음부터 명시하고 null finding까지 공개하겠다고 선언해, 같은
  "AI가 만든 미검증 과학적 주장"이라도 투명성 설계가 다르다는 대조점을 보여준다.

## 활용 포인트

- **ax**: 바이오텍·제약 기업은 자사 연구 파이프라인에 없는 가설을 외부에서 "무료로"
  받아 검증하는 모델로 읽을 수 있다 — 그랜트($120K+$100K 크레딧)가 실질적 연구비
  보조로 작동.

## 12-24 후속 — 공개 카탈로그 중 8건에 자체 특허 출원, "Red Alert" 논란

270개 가설 중 **8건(약 3%)**에 대해 Anthropic 본인이 **가특허(provisional patent)를
출원**한 사실이 확인됐다 — 자체 검증한 4개 가설 중 **FRIDGE·Ebg** 두 건이 특허출원과
연결된 것으로 논문 공시에 나타났다. 투자자 Bill Gurley는 이를 **"Red Alert"**로
표현했다 — Anthropic에 비용을 지불하며 Claude를 쓰는 생명과학 기업 입장에서,
Anthropic이 같은 생물학 영역에서 자체 IP를 쌓고 있다는 것은 이해상충 리스크라는
지적이다. 그랜트 신청 약관에는 "Anthropic이 독립적으로 동일·유사 연구를 수행할 수
있으며 신청자는 이에 이의를 제기하지 않는다"는 조항도 포함돼 있었다. 아직 특허가
**등록된 것은 없음**(전부 출원 단계).

> ⚠️ **상충**: 12-17 공개 당시 "null finding도 공개하는 투명성"을 원칙으로 내세웠으나,
> 같은 카탈로그의 일부 항목에 대해 **비공개로 특허를 동시에 출원**하고 있었다는 사실은
> "완전한 오픈사이언스" 포지셔닝과 긴장 관계에 있다. 두 사실 모두 사실관계로 확인되며,
> "투명성 원칙"과 "자체 IP 확보"가 병행되고 있다는 점을 함께 기록해 둔다.

## 12-28 후속 — "연구 탈취" 바이럴 의혹의 배경으로 재소환, 그러나 문서화된 사례는 없음

12-24 후속의 그랜트 약관("Anthropic이 독립적으로 동일·유사 연구를 수행할 수 있으며
신청자는 이에 이의를 제기하지 않는다")이, 12-28 X발 바이럴 주장("Anthropic이 전 세계
연구자의 연구를 훔치고 계정을 정지한다", #DeClaude)의 근거로 다시 인용됐다. 다만 이
바이럴 주장 자체는 **구체적으로 문서화된 사례를 제시하지 못했고**, Anthropic은 적어도
한 연구자에게 "당신의 대화 기록이 이 추측에 쓰이지 않았음을 확신한다"고 반박했다 —
확인되는 사실은 그랜트 약관 조항뿐이며, "탈취·계정정지" 주장은 미확인이다. 상세:
[[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 12-28 후속 절.

## 출처

- [Anthropic — Claude Conjectures](https://www.anthropic.com/conjectures)
- [Hacker News (392점)](https://news.ycombinator.com/item?id=50938868)
- 대조: [[2026-11-20-anthropic-alpoge-riemann-hypothesis-claim]]
- 12-24 후속: [Yahoo Finance — "Red Alert" per Gurley](https://finance.yahoo.com/technology/ai/articles/life-science-company-paying-anthropic-155310138.html), raw: [[raw/2026-12/anthropic-claude-conjectures-patent-filings]]
- 12-28 후속: [howtogeek — Anthropic is accused of copying research and banning the people behind it](https://www.howtogeek.com/claude-is-accused-of-copying-research-and-banning-the-people-behind-it/) · [explainx.ai — Anthropic Claude Research Claim: What Is Verified](https://explainx.ai/blog/anthropic-claude-unpublished-research-emails-steinegger-claim-claimed-vs-verified-december-2026)
