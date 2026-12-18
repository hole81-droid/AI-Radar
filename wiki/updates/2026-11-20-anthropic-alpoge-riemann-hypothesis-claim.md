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

## 12-11·12-12 후속 — OpenAI도 abc·Schanuel·확장 리만가설 "증명" 주장 — 양사 경쟁 구도로 확대

두 가지가 거의 동시에 겹쳤다.

1. **Levent Alpöge(Anthropic), 12-07 별도 발표**: 동료와 함께 Claude를 활용해 **abc 추측
   (abc conjecture)·Vojta 추측** 및 관련 결과들을 증명했다고 발표 — 11-20 리만 가설
   주장과는 별개의 후속 작업이다.
2. **OpenAI, 12-11 반격**: 공개 GitHub 저장소 `openai/math`에 **abc 추측(모든 수체에
   대해)·Schanuel 추측·확장 리만 가설(일반 리만 가설 포함)**을 증명했다는 논문 12편을
   업로드(저장소 내 폴더명은 "The-abc-conjecture-December-11-2026"). 2026-12-12 HN
   프론트페이지(385점)에 올랐다. **동료 심사 전**이며, Lean 형식 검증은 "표제 주장을
   뒷받침"하는 수준(완전한 사람 검토는 아님).

두 거대 AI 랩이 **같은 두 주 사이에 서로 독립적으로** 수십 년간 풀리지 않은 정수론
난제들의 증명을 주장한 것이다. 11-20 당시 선례로 언급했던 OpenAI의 09월 Navier-Stokes
주장(자연어 결과와 Lean 증명 불일치 비판을 받음)과 마찬가지로, 이번에도 **독립 검증에는
수년이 걸릴 전망**이다. [[2026-11-20-anthropic-alpoge-riemann-hypothesis-claim]] 본문이
짚은 "형식 검증(Lean)이 신뢰 기반이 되는 흐름"이 두 회사 경쟁으로 한층 가속되는
모습이다 — 다만 **검증 전 주장이라는 점은 동일하게 유지**해야 한다.

## 12-13 후속 — MIT 수학자 독립 검증 통과, 수학계 반응은 "불안"

OpenAI의 abc 추측·Schanuel 추측·확장 리만가설(ERH) 증명 주장(12-11)에 대한 첫 독립
검증과 수학계 반응이 나왔다.

- **MIT 수학자 Andrew Sutherland**가 독립적으로 Lean 코드를 검증해 ERH 증명과 abc
  증명 대부분을 통과시켰다. 다만 이는 "제출된 증명"이지 "인정된 증명"은 아니다 —
  형식 검증 통과는 형식 명제가 공리로부터 논리적으로 따라온다는 것만 보장하며, 그
  형식 명제가 실제 추측과 같은 것인지는 수학계가 별도로 검토해야 한다.
- **Abhishek Saha**(수학 교수, X): "이 OpenAI 증명은 초인적 AI가 만든 사이키델릭한
  꿈처럼 읽힌다 — 인간이 알아볼 수 있는 수학과 거의 닮지 않았다."
- **Hector Pasten**(칠레 가톨릭대): Schanuel 추측 증명을 "특히 흥미롭다"고 평가 —
  "우리는 접근법조차 몰랐는데, OpenAI의 증명은 매우 짧다."
- 종합하면 수학계 반응은 "검증됐으니 안도"가 아니라 "그래서 더 불안하다"는 쪽에
  가깝다 — AI가 왜 그런 증명을 떠올렸는지 인간이 사후적으로도 이해하기 어렵다는
  점이 핵심.

MIT 연구자의 독립 검증이 그나마 빠르게 나왔다는 점에서 9월 Navier-Stokes 주장 때보다
검증 속도는 빨라졌지만, "수학계 전체의 공식 인정"까지는 여전히 수년이 걸릴 전망이라는
평가는 유지된다.

## 12-14·12-16~17 후속 — OpenAI "Beal 추측 증명" 주장 + Alpöge "비과학적 행태" 학계 반발

두 갈래 새 전개가 겹쳤다.

1. **OpenAI, 12-14 Beal 추측(Beal's conjecture) 증명 주장**: 미공개 내부 모델이
   생성한 45쪽 매뉴스크립트와, 별도 논증을 쓰는 Lean 형식검증을 공개했다. Beal
   추측은 페르마의 마지막 정리를 일반화한 33년 미해결 난제로 미국수학회(AMS)가
   걸어둔 **$100만 상금**이 있다. Lean 증명은 페르마의 마지막 정리를 따름(corollary)
   으로도 도출한다. **외부 수학자 검증 전**이며, 상금 요건(정식 제출 절차)도
   충족하지 못한 상태다 — abc·Schanuel·확장 리만가설(12-11)에 이은 OpenAI의
   또 다른 난제 증명 주장이다.
2. **Alpöge(Anthropic)·"비과학적 행태" 학계 비판, 12-16~17**: 코네티컷대 수학교수
   Álvaro Lozano-Robledo가 "Condemn Alpöge and Anthropic's anti-scientific behavior"
   (HN 304점)를 발표했다. 쟁점은 증명의 진위가 아니라 **공유 방식** —
   Alpöge가 정리명·변수명을 무작위 문자열로 바꿔 **인간이 해독 불가능하게 난독화한
   Lean 코드 1,450만 줄**을 설명 없이 트윗으로만 공개했고, Claude 학습에 쓰인
   선행 수학자들의 공로를 인정하지 않았다고 지적한다. 요지는 "검증 안 된 주장"
   자체보다 **"검증 자체를 불가능하게 만드는 공개 방식"**이 과학 규범을 어긴다는
   것 — 지금까지 이 페이지가 추적해온 "검증에 수년 걸림" 문제와는 다른 차원의
   비판이다.

두 사건을 겹쳐 보면, 같은 주 Anthropic이 발표한 [[2026-12-17-anthropic-claude-conjectures-biology]]
(생물학 가설 카탈로그, "검증 전 가설"임을 명시하고 null finding까지 공개하겠다고
선언)과 뚜렷이 대비된다 — 같은 회사의 "AI가 만든 미검증 과학적 주장"이라도
투명성 설계에 따라 커뮤니티 반응이 정반대로 갈릴 수 있음을 보여준다.

## 12-18 후속 — MIT 수학자 Sutherland, "41개 외 추가 정리" 검증 페이지 공개 + Anthropic "Rattle" 언어로 맥락 확장

위 12-16~17 비판 이후, **MIT 수학자 Andrew Sutherland**(12-13 후속에서 독립 검증을
수행했던 바로 그 인물)가 `math.mit.edu/~drew/alpoge-anon-claude/further/`에 "Alpöge–
Anon–Claude가 내놓은 **41개 정리** 외의 추가 정리들"을 정리한 페이지를 공개했다(HN
177점, 12-16). 이는 최초 공개분의 규모가 "41개 정리"로 구체화됐다는 뜻이며, Sutherland가
계속 이 작업을 후속 검증하고 있음을 보여준다.

같은 주 Anthropic은 형식검증 가능 언어 **Rattle**을 공개했다([[2026-12-18-anthropic-rattle-verified-language]]) —
AnTT 증명 체계가 이번 논란에 쓰인 것과 같은 Lean/Mathlib 계열이며, "AI 산출물을 사람이
검증 가능한 방식으로 공개하는 법"이라는 같은 문제의식을 일반 프로그램 검증으로 확장한
것으로 읽을 수 있다.

## 출처

- [Latent Space AINews](https://latent.space/p/ainews-riemann-hypothesis-proved-twice-independently/) ([[raw/2026-11/2026-11-20-latent-space-riemann-alpoge]])
- [HN: Masullo 원고 Lean 형식화 진행 지도](https://claude.ai/artifact/CtQyX8qfYAF822bgHJHHE3)
- 12-11·12-12 후속: [OpenAI math 저장소 — abc conjecture 프리프린트](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) · [HN(385점)](https://news.ycombinator.com/item?id=50867875) · [startuphub.ai — OpenAI Claims abc, Schanuel and Extended Riemann Proofs](https://www.startuphub.ai/ai-news/ai-research/2026/openai-claims-schanuel-abc-extended-riemann-hypothesis)
- 12-13 후속: [OpenAI math 저장소 README](https://github.com/openai/math) · 2차 보도 교차확인(Sutherland 검증·Saha·Pasten 인용) — raw: [[raw/2026-12/openai-math-abc-conjecture-mathematician-reactions]]
- 12-14 후속: [OpenAI math 저장소 — Beal's conjecture 프리프린트](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf) · [HN — Beal's Conjecture Solved(175점)](https://news.ycombinator.com/item?id=50902382) · [HN(91점)](https://news.ycombinator.com/item?id=50905945)
- 12-16~17 후속: [proofsandprompts.com — Condemn Alpöge and Anthropic's anti-scientific behavior](https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/) · [HN(304점)](https://news.ycombinator.com/item?id=50930674)
- 12-18 후속: [math.mit.edu — Further theorems beyond the 41 dropped by Alpöge–Anon–Claude](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html) · [HN(177점)](https://news.ycombinator.com/item?id=50924467)
