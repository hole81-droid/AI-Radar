---
type: use-case
date: 2026-12-01
tools: [claude-code]
mechanism: [subagents, cli-pipeline, cron-routines]
domain: dev-automation
task: 인디 게임 개발 — 기능 추가·상호 코드리뷰·플레이테스트·버그추적 전 과정
outcome: 하룻밤 처리 기능 2~3개에서 7~8개로 확대, 일일 PR 7~8개 병합(자기 보고)
model: Claude(Fable 5→Opus 5.5 단계적 전환) + ChatGPT Dots(음성)
cost: 미확인
permissions: 미확인
maturity: prototype
evidence: anecdotal
importance: low
uses: [course]
source: https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html
---

> **공식**: Claude Code로 subagents+cli-pipeline+cron-routines 방식 10~11개 에이전트
> 플릿을 활용해 인디 게임 개발 전 과정(기능·리뷰·테스트·버그추적)을 수행 → 하룻밤 처리
> 기능 2~3개→7~8개, 일일 PR 7~8개 병합(자기 보고)

## 무엇을 자동화했나

개인 개발자가 밤 한 시간씩 Claude Code와 게임 기능을 하나씩 추가하던 방식에서 출발해,
7단계를 거쳐 **10~11개 워커가 동시에 돌아가는 멀티 에이전트 플릿**으로 확장한 과정을
공개했다. 자동화 대상은 게임 기능 개발(병렬 처리), 상호 코드 리뷰, 게임플레이 테스트,
버그 추적·블로커 처리.

## 어떻게 구성했나 (아키텍처)

1. **단일 세션**(출발점) — 독립적·저속.
2. **Cook 도구** — Claude가 "완료"를 선언해도 미완성인 문제에 대응해, 완료 기준을
   만족할 때까지 자동 반복하는 명령줄 루프 도구를 직접 제작.
3. **Fable 5 모델 전환** — 두 모델이 서로 작업을 교차 검토하고 직접 플레이까지
   가능해져 병렬 작업 조율이 처음 가능해짐.
4. **분산 인프라** — Mac mini + Lima VM으로 24시간 연속 실행, tmux로 여러 에이전트
   세션 관리, 자체 제작 "Buzz" 서버로 에이전트 간 메시지 중계·모바일 접근.
5. **Opus 5.5 전환 + 포드 확장** — 비용 효율 개선 후 Mac mini 1대에 구형 노트북+
   NVIDIA Nano 여러 대를 추가, 워커 수 10~11개로 확장.
6. **Catbox** — 별도 프로젝트로 에이전트를 Slack에 연결, "JEV" 의사결정 레이어로
   불필요한 메시지를 필터링.
7. **ChatGPT Dots 통합** — 음성 모드+Slack 연결로 산책·이동 중에도 음성으로 스프린트
   계획 가능.

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | Claude(Fable 5→Opus 5.5) + ChatGPT Dots(음성 보조) |
| 비용 | 미확인 |
| 권한 설계 | 미확인 |
| 성숙도 | prototype(개인 프로젝트) |
| 근거 유형 | anecdotal(자기 보고, 대조군·정량 비교 없음) |

## 성과와 수치

- 하룻밤 처리 가능 기능 수: 2~3개 → 7~8개(자기 보고).
- 일일 PR 7~8개 병합 가능해짐.
- "코딩에 쓰던 밤 한 시간을 플레이테스팅으로 전환"했다고 서술.
- 모두 저자 1인의 자기 보고이며 전/후 정량 대조표나 제3자 검증은 없음.

## 재현 가이드

- **난이도**: 상. 자체 CLI 루프 도구(Cook)·메시지 중계 서버(Buzz)·Slack 연동(Catbox)을
  전부 직접 만들어야 하며, 저자도 블로그 시점엔 구체적 설정 공개 전이었다.
- **준비물**: Claude Code, 상시 가동 가능한 로컬 머신(Mac mini 등), tmux, 자체 제작
  메시지 중계 서버, (선택) Slack 워크스페이스.
- **핵심 단계**:
  1. 먼저 "완료 기준을 스스로 판단하지 못하는 문제"를 해결하는 루프 도구부터 만든다.
  2. 단일 머신에서 상시 실행 환경(24시간 가동)을 먼저 확보한다.
  3. 에이전트 간 통신 채널(메시지 중계)을 별도 레이어로 분리한다.
  4. 비용이 허용하는 수준까지 워커 수를 단계적으로 늘린다 — 처음부터 10개+로 시작하지
     않는다.

## 강의·AX 활용 포인트

- **강의**: "1인 개발자가 어디까지 혼자 멀티에이전트 인프라를 만들 수 있는가"를 보여주는
  극단적 사례 — Claude Code 활용 수업에서 "작은 자동화(Cook)에서 시작해 점진적으로
  확장"하는 설계 원칙 교재로 쓸 수 있다.
- **AX**: 기업 환경에선 Buzz·Catbox 같은 자체 인프라를 처음부터 만들 필요가 없고
  기성 오케스트레이션 도구로 대체 가능하다는 점을 비교 대상으로 언급할 수 있다 — 단,
  "완료 판정 루프"의 필요성 자체는 기업 환경에도 그대로 적용된다.

## 출처

- [RJ Corwin — From one Claude Code session to a team of agents](https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html)
- [Hacker News 토론](https://news.ycombinator.com/) (62점, 2026-12-01)
- [[raw/2026-12/rjcorwin-claude-code-agent-fleet-gamedev]]
