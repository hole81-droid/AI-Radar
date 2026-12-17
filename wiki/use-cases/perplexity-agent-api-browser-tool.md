---
type: use-case
date: 2026-12-15
tools: []
mechanism: [browser-agent, cli-pipeline]
domain: dev-automation
task: 로그인·동적 UI 등 검색만으로는 안 되는 웹 작업(폼 채우기·다단계 클릭·페이지 전개 후 정보 추출)을 에이전트가 자동 수행
outcome: "자체 벤치마크 기준 정확도 75.1%를 과제당 $0.60에 달성(경쟁 하네스 대비 우위 주장)"
model: 미확인 (Perplexity Agent API 기본 모델, 별도 명시 없음)
cost: "별도 브라우저 요금 없음 — 기존 Agent API 샌드박스 요금에 포함, high/xhigh/ultra effort에서 기본 제공"
permissions: "에이전트 샌드박스 내 Chromium 실행, 모델에는 스크린샷 대신 구조화된 접근성 트리(accessibility tree) 제공"
maturity: production
evidence: claimed
importance: medium
uses: [course, ax]
source: https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api
---

> **공식**: Perplexity가 Agent API(browser-agent 방식)에 브라우저 도구를 추가해
> 로그인·동적 UI가 필요한 웹 작업까지 에이전트가 수행 → 자체 벤치마크 정확도
> 75.1%·과제당 $0.60(벤더 주장)

## 무엇을 자동화했나

Perplexity가 2026-12-15 Agent API에 **브라우저 도구**를 추가했다. 기존 검색·fetch
기능으로는 처리할 수 없는 — 로그인이 필요하거나, 버튼 클릭·드롭다운 선택 같은 사용자
동작이 있어야 다음 내용이 보이는 — 웹 작업을 에이전트가 직접 수행하게 한다. 폼 채우기,
파일 업로드/다운로드, 접힌 섹션 펼치기, 수십 페이지에 걸친 데이터 스크레이핑 등이
대상이다.

## 어떻게 구성했나 (아키텍처)

- 샌드박스 환경 안에서 Chromium을 직접 구동한다.
- 모델에는 스크린샷 대신 **구조화된 텍스트 뷰(접근성 트리)**를 기본 제공해 지연·모델
  호출 횟수를 줄인다 — 스크린샷은 필요할 때만 모델이 별도로 요청.
- "Code Mode"로 에이전트가 짧은 스크립트를 작성해 페이지를 탐색·조작하고 결과를
  읽어온다.
- 기본값은 high·xhigh·ultra effort 단계에서 활성화되며, 커스텀 요청에서 직접
  설정도 가능하다. 별도 과금 없이 기존 Agent API 샌드박스 요금에 포함.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | 미확인 |
| 비용 | 과제당 $0.60(벤더 자체 벤치마크, 경쟁 하네스는 더 낮은 점수로 비교) |
| 권한 | 샌드박스 내 Chromium, 별도 브라우저 요금 없음 |
| 성숙도 | production |

## 성과와 수치

**claimed** — Perplexity 자체 벤치마크에서 "자사 하네스가 75.1% 정확도를 과제당
$0.60에 달성"했다고 주장하나, 비교 대상 경쟁 하네스의 구체적 이름·점수는 공개
원문에서 제한적으로만 언급된다. 제3자 독립 검증은 아직 없다.

## 재현 가이드

- **난이도**: 중 (API 통합, effort 레벨 설정 이해 필요)
- **준비물**: Perplexity Agent API 접근권
- **핵심 단계**:
  1. Agent API 요청에서 high 이상 effort 레벨 선택(또는 커스텀 설정으로 브라우저 활성화)
  2. 에이전트가 접근성 트리 기반으로 페이지 탐색·상호작용하는 스크립트 작성
  3. 필요시에만 스크린샷 요청으로 폴백
  4. 다단계 웹 작업(로그인→탐색→추출) 결과 검증

## 강의·AX 활용 포인트

- **course**: "스크린샷 vs 접근성 트리" — 브라우저 자동화 에이전트의 입력 설계
  방식이 비용·속도에 미치는 영향을 가르치는 구체 사례.
- **ax**: 리서치·데이터 수집 업무에서 로그인이 필요한 사내 시스템·고객 포털 작업을
  검토할 때, 비용 기준점으로 참고할 수 있다(단 벤더 자체 수치).

## 출처

- [Perplexity — Introducing the Browser in the Agent API](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api)
- [Hacker News (98점)](https://news.ycombinator.com/item?id=50905922)
