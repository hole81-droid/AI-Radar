# Advancing chip design with OpenAI models (OpenAI, 2026-11-18)
출처: https://openai.com/index/advancing-chip-design-with-our-models/ (수집 2026-12-01, WebFetch 요약)
- 2025년 초 GPT-o3 mini로 Jalapeño(자체 추론 칩) 설계 보조 시작. AMD와 SystemVerilog RTL 재작성. Synopsys와 "GPT-Synopsys" 학습 계획(미출시).
- 모델이 회로 로직·파이프라인·데이터 이동 변경 제안 → 시뮬레이션으로 동작 검증 → Synopsys 도구로 PPA 평가. Jalapeño 변경은 실리콘 bring-up에서 검증.
- Jalapeño: 벡터 유닛 셀 면적 약 -13%, 행렬 유닛 약 -10%, 곱셈기 재설계 셀 면적 약 -15%·지연 2→1사이클. AMD GPU IP 최대 14% PPA 개선(AMD는 "약 1년 진척을 5개월 미만에"), AMD CPU 주요 블록 한 자릿수 %.
- RISC-V(PicoRV32·Ibex) 벤치 9,881회 채점, GPT-6.2 Astra 최고(런당 약 112,000 토큰, 약 0.7/0.75). 한계: 소형 오픈소스 코어, 명세 설계는 일부 기능 생략 가능, 초기 결과.
