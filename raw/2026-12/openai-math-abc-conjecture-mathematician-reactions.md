# OpenAI abc 추측 등 수학 난제 "증명" — 수학자 반응·검증 현황 (수집 메모, 12-13 후속분)

- 1차 소스: https://github.com/openai/math (저장소 README) — 748개 원고, 379개 패밀리,
  약 42%가 Lean 형식화. 내부 미공개 모델이 평균 ChatGPT Pro 추론 연산 3시간/건으로 생성,
  약 4,000개 문제를 테스트.
- abc 추측 프리프린트: https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf
  (저장소 내 폴더명 날짜 2026-12-11)
- 수집: WebFetch(저장소 README) + WebSearch(2차 보도 다수, 1차 대조)

## 수학자 반응 (2차 보도 교차확인)

- MIT 수학자 **Andrew Sutherland**가 독립적으로 Lean 증명을 검증 — 확장 리만 가설(ERH)
  증명과 abc 증명 대부분을 통과시킴. 단, **외부 수학계 전체의 공식 검토는 아직 없음** —
  "제출된 증명"이지 "인정된 증명"은 아니라는 경고가 따라붙음.
- **Abhishek Saha**(수학 교수, X): "이 OpenAI 증명은 초인적 AI가 만든 사이키델릭한 꿈처럼
  읽힌다 — 인간이 알아볼 수 있는 수학과 거의 닮지 않았다."
- **Hector Pasten**(칠레 가톨릭대): Schanuel 추측 증명을 "특히 흥미롭다"고 평가 —
  "우리는 접근법조차 몰랐는데, OpenAI의 증명은 매우 짧다."
- 종합 평가: 수학계 반응은 안도가 아니라 "불안(unsettled)"에 가까움. Lean 증명은 형식
  명제가 공리로부터 따라온다는 것만 확인하며, 그 형식 명제가 통상 서술되는 추측과 실제로
  같은지는 여전히 수학자가 검토해야 함.

## 맥락

- 11-20 Anthropic Alpöge의 리만 가설 "증명" 주장([[2026-11-20-anthropic-alpoge-riemann-hypothesis-claim]])에
  이은 두 번째 라운드 — 12-07 Alpöge가 abc 추측·Vojta 추측도 별도 발표했고, 12-11 OpenAI가
  abc·Schanuel·확장 리만가설 3종을 공개해 "AI 수학 난제 증명" 경쟁이 가열.
- 선례(9월 OpenAI Navier-Stokes 주장)와 마찬가지로 완전한 독립 검증에는 수년이 걸릴
  전망 — 형식 검증(Lean) 통과 ≠ 수학계 공인.
