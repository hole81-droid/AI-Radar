# Anthropic — "Expanding our safeguards on AI research"

- 원문: https://www.anthropic.com/news/expanding-safeguards-ai-research
- 발행: 2026-12-18
- 관련 HN: https://news.ycombinator.com/item?id=50960304 (733점)

## 핵심 내용 (WebFetch 요약, 2026-12-20 수집)

### 새 제한사항
다음 Opus 모델부터 **외부(비Anthropic) 사용자**의 LLM 사전학습 연구를 차단.
- 차단: LLM 사전학습 데이터, 토크나이저, 모델 아키텍처, 옵티마이저, 스케일링
- 제한적(향후 추가 가능): 강화학습(RL), 커널 작업
- 제외: 금융 모델, 추천 시스템, 사기 탐지 등 비-LLM AI 연구

### 도입 근거 (3가지)
1. 안전장치 우회한 "거부 거동 없는" 강력한 모델 확산 위험
2. 모델이 스스로를 개선하는 통제 불가능한 악순환
3. 지정학적 판단 — "미국 연구소는 중국 모델보다 겨우 6~12개월 앞서 있다", 알고리즘
   확산을 막기 어려움

### 구현 방식
- 차단된 작업은 자동으로 이전 Claude 모델로 폴백
- 특정 요청 거부가 아니라 **모델 학습 자체에 임베딩**된 전반적 역량 제한
- Anthropic 내부 연구 모델에는 이 제한이 적용되지 않음

## 관련 반발 — HN 스레드 3건 (2026-12-20 수집)

### "Tell HN: Opus 5.5 refuses to work on any 'biology-adjacent' code" (735점)
https://news.ycombinator.com/item?id=50968353
- 박사후연구원: 건강한 기증자 혈액 데이터 분석, 생물정보학 도구용 보조금 제안서,
  약물명 기반 영양계획 앱 — 전부 "[bio] 생물안전 보호장치가 세션을 차단했다"로 거부
- 직전 버전 Fable 5.2는 동일 요청 정상 처리
- 댓글: "생물제약 엔터프라이즈 계약 시장을 잠그려는 것 아니냐"는 추측, 연구자들
  OpenAI/Google/DeepSeek로 이탈 보고

### "Tell HN: Opus5.5 safeguards trigger when asking about Huawei GPU, local models" (752점)
https://news.ycombinator.com/item?id=50933107
- 하드웨어·로컬모델 관련 일반 질문에도 과잉 트리거, 자사 네트워크 보안 기초 질문·
  소유 소프트웨어 리버스엔지니어링도 거부 사례

### "Anthropic is becoming one of the greatest threats to scientific freedom" (1,672점)
https://news.ycombinator.com/item?id=50965083 (원 트윗: twitter.com/mark_k/status/2134189805395120497)
- 위 사례들을 묶어 "교회처럼 행동한다"(인쇄기 시대 검열 비유) 비판
- 반박: "생물무기 제작법 요청 차단은 합리적", 과학의 이중용도 특성상 완벽한 경계
  설정은 불가능

### "MIT + NO CLAUDE License (MITNC-1.0)" (1,452점)
https://news.ycombinator.com/item?id=50966598 · https://github.com/the-shop/mitnc
- 오픈소스팀(the-shop)이 MIT 라이선스에 "Anthropic, PBC·계열사·크롤러·모델훈련
  파이프라인 사용 금지" 조항 추가
- "외부 연구는 막고 내부는 자유롭다"는 비대칭에 대한 보이콧 성격
- OSI 오픈소스 정의 미충족 소스-이용가능 라이선스임을 스스로 명시
