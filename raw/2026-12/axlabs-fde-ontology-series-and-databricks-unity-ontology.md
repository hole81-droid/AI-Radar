# AX LABS FDE·온톨로지 연재 10편 + Latent Space Databricks Unity Ontology

## AX LABS 블로그 (전부 2026-12-19 게시, theaxlabs.com/blog)

1. [FDE의 원형은 팔란티어의 '델타'였다](https://theaxlabs.com/blog/palantir-delta-fde-origin) —
   FDE는 팔란티어가 2010년대 초 "델타"로 만든 직무. 개발자="한 기능, 많은 고객" vs
   델타="한 고객, 많은 기능".
2. [공고는 7,300건, 제대로 하는 사람은 2,000명](https://theaxlabs.com/blog/fde-boom-2026-numbers) —
   미국 FDE 채용공고 2024년 약 200건 → 2026년 9개월간 약 7,300건. 서치펌 추산 꾸준한
   성과를 내는 FDE는 전 세계 약 2,000명.
3. [OpenAI와 앤트로픽은 왜 AI 구현 회사를 따로 세웠나](https://theaxlabs.com/blog/openai-anthropic-deployment-companies) —
   OpenAI Deployment Company($40억+), Anthropic "Ode"(블랙스톤 등과 $15억).
4. [메타도 FDE를 뽑는다](https://theaxlabs.com/blog/big-tech-fde-meta-google-aws) —
   2026-11 메타 엔터프라이즈 AI FDE 공고, 구글클라우드·AWS·앤트로픽·MS도 FDE 조직 확대.
5. [팔란티어 온톨로지는 데이터가 아니라 '결정'을 모델링한다](https://theaxlabs.com/blog/palantir-ontology-decisions-not-data) —
   객체·링크(명사)+액션(동사)+로직+보안 4요소 + "결정 이력".
6. [에이전트에게 실행 권한을 줄 때 온톨로지가 필요한 이유](https://theaxlabs.com/blog/ontology-agent-control-plane) —
   답변→실행 단계 전환 시 "누가 허락했고 무엇을 바꿨고 믿어도 되는가"에 온톨로지가
   통제장치 역할.
7. [MCP는 연결이고 온톨로지는 의미다 — 시맨틱 레이어 표준 경쟁](https://theaxlabs.com/blog/semantic-layer-osi-ontology) —
   세일즈포스·스노우플레이크·dbt Labs의 OSI(2025-09 시작, 아파치재단 인큐베이팅).
   "시맨틱 난립"(부서마다 "고객 이탈" 계산법이 다름) 문제. 기업 준비사항: 핵심지표
   10개 정의서, 부서간 용어 통합, 정의변경 승인자 지정.
8. [FDE를 만든 팔란티어가 FDE를 에이전트로 만들었다](https://theaxlabs.com/blog/palantir-ai-fde-agent) —
   "AI FDE"가 데이터 통합·온톨로지 편집·함수 작성·거버넌스·앱 제작을 자연어로 처리,
   결과는 검토용 브랜치(사람 승인 필요). 사람 FDE에게 남는 일: 모호한 요청 재정의,
   현장관찰로 숨은 과제 발굴, 커스텀→재사용 제품기능 전환, 장기 운영 책임.
9. ['○○ 업계의 팔란티어'가 되려는 회사들이 빠지는 함정](https://theaxlabs.com/blog/palantirization-fde-trap) —
   a16z "팔란티어화" 경고, 포레스터 "보조 바퀴" 분석.
10. [한국형 FDE는 SI 파견과 무엇이 다른가](https://theaxlabs.com/blog/korea-fde-vs-si-dispatch) —
    LG CNS·크래프톤·메가존클라우드·마키나락스 등 국내 사례, "SI 파견과 무엇이 다르냐"는
    업계 질문, RFP 체크포인트 제안.

## Latent Space — Databricks Unity Ontology (2026-12-18)

- 원문: https://latent.space/p/databricks-unity-ontology/
- Databricks가 "Genie Ontology"를 "Unity Ontology"로 개명·오픈소스화(Unity Catalog OSS
  브랜치). 엔터프라이즈 에이전트 Genie의 컨텍스트 레이어.
- "컨텍스트 레이어 전쟁" — 경쟁사: Snowflake, Palantir, Microsoft, NVIDIA. 프론티어
  모델이 점점 호환 가능해지며 컨텍스트 레이어가 차별화 요소가 될 것이라는 논지.
- Databricks $236B 밸류, $40억 전략자금 조성(Genie·Unity Ontology 투자용).
- Palantir vs Databricks 비교: 팔란티어="디지털 트윈"(비즈니스 운영 완전 복제) vs
  Databricks="자체 업데이트되는 지식베이스"(동적 컨텍스트 학습).
- "OntoRank" — Google PageRank 차용, 조직 내 참조빈도+직급 권위성 반영해 정보 순위화.
- Genie 담당 Ken Wong: "다른 에이전트들은 사용자 발언과 시스템 데이터 표현 간 번역을
  이해하는 데 뛰어나지 못하다."
- 역설: Unity Ontology를 MCP로 모든 에이전트에 열되, "Genie가 거버넌스를 더 잘 지킨다"는
  주장으로 플랫폼 록인 유지 전략.
- Databricks 연매출 $80억+(전년대비 70%성장).
