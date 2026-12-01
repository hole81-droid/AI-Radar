# Letting Models Manage Their Own Context: Where We Stand

- arXiv: https://arxiv.org/abs/2611.34147 (2026-11-25)
- 저자: Alessio Devoto, Avinash Vem, Tara Safavi, Sanjay Kariyappa, Yu-Hsuan Tseng, Paul Furgale,
  Ricardo Silveira Cabral (NVIDIA)
- 포착: Papers with Code trending (paperswithcode.co), 2026-12-02 확인(당시 age 6일)

## 핵심 내용 (WebSearch 요약, 2026-12-02 수집)

### 비교 대상
- **모델 주도 컨텍스트 관리**: 모델 자신이 컨텍스트 API를 통해 언제·무엇을 압축(compact)할지
  직접 결정
- **하네스 주도 컨텍스트 관리**: 에이전트 하네스가 컨텍스트 창이 차면 트리거해서 대신 압축

### 실험 환경
NVIDIA의 오픈소스 에이전트 하네스 **NOOA**에 모델이 직접 컨텍스트를 제어하는 기능을 넣고,
문서 리서치·머신러닝 엔지니어링 두 과제에서 8K~512K 토큰 범위의 여러 컨텍스트 예산으로 비교.

### 결과
모델에게 컨텍스트 제어권을 주면 정확도가 개선되고 입력 토큰도 줄어드는 경우가 많다
(특히 예산이 빡빡할 때). 다만 효과는 **모델마다 크게 다르다** — API를 얼마나 자주 쓰는지,
얼마나 적극적으로 압축하는지, 언제 압축을 시작하는지가 모델별로 달라 일률적인 이득이
아니다.

## 메모
- NOOA가 오픈소스 하네스라 재현 가능. "하네스가 컨텍스트를 관리해줘야 하는가, 모델에게
  맡겨야 하는가"는 Claude Code/Codex 등 실제 코딩 에이전트의 compaction 설계와도
  직결되는 질문.
