# Dario Amodei — "We Must Pace the Frontier, Part 2"

- 원문: https://darioamodei.com/post/we-must-pace-the-frontier-part-2
- 발행: 2026-12-01 (Dario Amodei 개인 도메인)
- 보강 보도: https://techxplore.com/news/2026-12-anthropic-delays-latest-ai-safety.html

## 핵심 내용 (WebFetch 요약, 2026-12-02 수집)

### 모델 학습 지연 발표
Anthropic이 차세대 모델의 사전학습(pretraining)을 최소 6주 지연한다(11월 예정 → 1월).
목적은 모델 가중치 보안 강화 및 정렬(alignment) 품질 개선. Amodei는 "프론티어 기업들이
보통 몇 달 차이로 따라붙는 업계 특성상 매우 상당한(very substantial)" 지연이라고 표현.
특정 보안 사고 때문이 아니라 "스스로 더 높은 안전 기준을 지키기 위한" 결정이라고 설명.

### 업계 페이싱(pacing) 법제화 5원칙
1. **위험 평가 요구** — 내부·외부 모델 리스크 평가 의무화, 중대 사고 공시
2. **테스트·감사** — 정부/제3자의 강제 테스트, 안전하지 않은 출시 차단 권한
3. **임베디드 평가자** — 독립 모니터에게 직원급 접근권 부여(기존 09-12 계획의 1단계 연장)
4. **RSI(재귀적 자기개선) 속도 제한** — 신모델을 곧바로 후속 모델 개발에 쓰지 못하도록
   60~90일 대기기간 제안
5. **능력 임계값** — 안전성 개선이 동반되지 않으면 특정 임계값을 넘는 모델의 학습·배포를 차단

### 수치
- RSI 대기기간 제안: 60~90일
- Anthropic 자체 실험 중인 RSI 대기기간: 14일
- 발견·수정한 보안 취약점: 18,000건+
- capabilities 팀에서 안전 업무로 재배치된 인력: 100명+

### 09-12 계획과의 관계
09-12 1차 선언(3단계 감속 계획, [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]])의
후속편. 이번 글은 구체적 법제 언어, 수치화된 안전장치, 자사의 자발적 이행(14일 RSI 실험)을
업계 전체 페이싱 메커니즘의 증거로 제시한다.

## 참고: OpenAI의 같은 흐름
같은 주(11-30) OpenAI도 "People must remain in control of the future"(Altman·Brockman)를
발표 — [[2026-11-30-openai-superintelligence-ceiling-proposal]] 참조. 두 회사가 비슷한 시기에
각자 안전 담론을 공식화한 것으로 보이나, OpenAI 문서는 Anthropic을 직접 언급하지 않음(조율
증거는 없음, 09-19 반독점 소송 쟁점과 구분할 것).
