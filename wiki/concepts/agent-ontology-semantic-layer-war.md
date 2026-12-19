---
type: concept
date: 2026-12-19
tools: []
importance: high
uses: [ax]
programs: [AI Agent Service 개발자 — Essence for PO]
source: https://theaxlabs.com/blog/semantic-layer-osi-ontology
---

# 에이전트 시맨틱 레이어·온톨로지 표준 경쟁 — "MCP는 연결, 온톨로지는 의미"

## 무엇인가

2026-12-18~19 이틀 사이 국내외에서 거의 동시에 떠오른 흐름: **에이전트가 기업 데이터에
"연결"되는 것과 그 데이터의 "뜻"을 아는 것은 다른 문제**라는 문제의식이, 서로 다른
진영에서 각자의 해법으로 구체화됐다.

- **팔란티어 — 온톨로지(Ontology)**: 데이터 모델이 아니라 **기업의 결정을 담는 구조**로
  설명한다. 객체·링크(명사) + 액션(동사) + 로직 + 보안의 네 요소에 "결정 이력"을 더한
  구조다. 에이전트가 답변 단계를 넘어 실행 단계로 가면 "누가 허락했고 무엇을 바꿨고
  믿어도 되는가"라는 질문이 생기는데, 온톨로지가 이 **에이전트 통제 장치(control
  plane)** 역할을 한다.
- **Databricks — Unity Ontology**: 기존 "Genie Ontology"를 이름 바꿔 오픈소스화했다.
  팔란티어식 "디지털 트윈"(비즈니스 운영의 완전 복제) 대신 **스스로 갱신되는 지식베이스**
  접근을 택했고, Google PageRank를 차용한 "OntoRank"로 조직 내 참조 빈도·직급 권위성을
  반영해 정보 순위를 매긴다. $236B 밸류에 $40억 전략자금을 조성해 투자 중. MCP로 모든
  에이전트가 접근 가능하게 열어두면서도 "거버넌스는 Genie가 더 잘 지킨다"는 전략 —
  **오픈소스화하되 플랫폼 록인은 유지**하는 역설적 포지션.
- **OSI(Open Semantic Interchange)**: 세일즈포스·스노우플레이크·dbt Labs가 2025-09
  시작해 아파치 재단에 인큐베이팅 중인 **벤더 중립 시맨틱 표준**. "영업팀과 재무팀이
  '고객 이탈'을 다르게 계산하는" 시맨틱 난립을 표준으로 막으려는 시도.
- 공통 주장: **"MCP는 연결이고 온톨로지/시맨틱 레이어는 의미다."** 에이전트가 여러
  시스템에 접근할 수 있어도, 같은 개념을 시스템마다 다르게 정의하면 결과를 신뢰할 수
  없다 — 사람은 맥락으로 눈치껏 맞추지만 에이전트는 그렇게 못 한다는 것이 공통 근거다.

## 배경 — FDE(Forward Deployed Engineer) 붐과 맞물린 흐름

이 표준 경쟁은 **FDE라는 직무의 붐**과 같은 뿌리에서 나왔다(AX LABS 2026-12-19 연재
10편). FDE는 팔란티어가 2010년대 초 "델타"라는 이름으로 만든 직무로, 개발자가
"한 기능, 많은 고객"을 맡는다면 FDE는 "한 고객, 많은 기능"을 맡는다.

- **숫자로 본 붐**: 미국 FDE 채용공고는 2024년 약 200건 → 2026년 9개월간 약 7,300건으로
  급증. 반면 한 서치펌은 꾸준히 성과를 내는 FDE를 전 세계 **약 2,000명**으로 본다 —
  공고 수와 실제 역량 사이의 간극이 크다.
- **빅테크 전원 참전**: 메타(2026-11 엔터프라이즈 AI FDE 공고)·구글클라우드·AWS·
  마이크로소프트가 전부 FDE 조직을 키운다. OpenAI는 40억 달러 이상을 들여 OpenAI
  Deployment Company를, Anthropic은 블랙스톤 등과 15억 달러 규모 "Ode"를 세웠다 —
  "AI 배포를 전담하는 자회사"가 양대 모델사의 공통 패턴이 됐다.
- **팔란티어는 FDE 자체를 에이전트로 대체하기 시작했다**: "AI FDE"가 데이터 파이프라인
  생성·온톨로지 편집(객체·링크·액션)·업무로직 함수 작성·거버넌스 설정·앱 제작까지
  자연어 요청으로 처리한다. 다만 모든 변경은 **검토용 브랜치**로 올라가 사람이 확인해야
  반영된다(배포 전 미리보기·단위 테스트·자동 점검 포함). 사람 FDE에게 남는 일은 기술
  실행이 아니라 **모호한 요청을 실제 문제로 재정의하고, 무엇을 온톨로지에 담을지
  결정하는 전략적 판단**이다.
- **비판 — "팔란티어화의 함정"**: a16z는 "○○ 업계의 팔란티어"를 자처하는 회사들이
  빠지는 함정을 경고했고, 포레스터는 FDE를 "보조 바퀴"(일시적 지원이지 영구 의존
  대상이 아님)로 분석했다. 한국에서도 LG CNS·크래프톤·메가존클라우드·마키나락스 등이
  FDE를 뽑거나 조직을 바꾸는 중이며, 업계에서는 "SI 파견과 무엇이 다르냐"는 질문이
  나온다 — 국내 발주 기업이 RFP에 넣어야 할 항목(책임 범위, 지식 이전 계획, 종료 조건)이
  과제로 남는다.

## 기업이 지금 할 수 있는 것

표준이 정해지길 기다릴 필요는 없다 — AX LABS가 제시한 실무 체크리스트:

1. 매출·고객·이탈 등 **핵심 지표 10개의 정의서**를 먼저 쓴다(계산식·집계 기준 포함).
2. 부서별로 다르게 쓰는 용어를 통합한다(예: 영업의 "계약" = 재무의 "수주").
3. 정의가 바뀔 때 **누가 승인하고 반영하는지** 담당자를 지정한다.
4. 에이전트에게 실행 권한을 줄 계획이 있다면, "결정 이력"을 남길 구조(누가 언제 무엇을
   바꿨는지)를 데이터 설계 단계에서부터 넣는다 — 나중에 온톨로지·시맨틱 레이어를
   어느 벤더로 택하든 이식 가능하다.

## 강의·AX 활용 포인트

- **AX 전략**: "에이전트 도입 = 모델 선택"이 아니라 "데이터 의미 체계 설계"라는 점을
  보여주는 사례. 임원 대상 AX 교육에서 "우리는 MCP로 연결만 해놨지 의미 체계는
  없다"는 질문을 던지는 소재로 쓸 수 있다.
- **Agent 서비스 기획(PO) 교육**: 팔란티어 온톨로지의 "객체·링크·액션·결정 이력" 네 요소는
  에이전트 서비스의 권한·승인 맵을 설계할 때 그대로 체크리스트로 쓸 수 있다
  (`AI Agent Service 개발자 — Essence for PO` 과정의 "권한·승인 맵 작성" 산출물과 직결).
- **FDE 채용·운영**: 국내 기업이 FDE 직무를 신설할 때 "SI 파견과 무엇이 다른가"라는
  질문에 AX LABS의 RFP 체크리스트(책임 범위·지식 이전·종료 조건)를 그대로 준용할 수 있다.

## 출처

- [AX LABS — FDE·온톨로지 연재 10편 (2026-12-19)](https://theaxlabs.com/blog/palantir-delta-fde-origin) — 원형(팔란티어 델타)·2026 붐 숫자·빅테크 FDE·팔란티어 온톨로지·AI FDE 에이전트·OSI 시맨틱 표준·팔란티어화 함정·한국형 FDE·OpenAI 서울 채용까지 연계
- [theaxlabs.com/blog/palantir-ontology-decisions-not-data](https://theaxlabs.com/blog/palantir-ontology-decisions-not-data)
- [theaxlabs.com/blog/ontology-agent-control-plane](https://theaxlabs.com/blog/ontology-agent-control-plane)
- [theaxlabs.com/blog/semantic-layer-osi-ontology](https://theaxlabs.com/blog/semantic-layer-osi-ontology)
- [theaxlabs.com/blog/palantir-ai-fde-agent](https://theaxlabs.com/blog/palantir-ai-fde-agent)
- [theaxlabs.com/blog/palantirization-fde-trap](https://theaxlabs.com/blog/palantirization-fde-trap)
- [theaxlabs.com/blog/korea-fde-vs-si-dispatch](https://theaxlabs.com/blog/korea-fde-vs-si-dispatch)
- [Latent Space — Databricks Unity Ontology, "컨텍스트 레이어 전쟁" (2026-12-18)](https://latent.space/p/databricks-unity-ontology/)
