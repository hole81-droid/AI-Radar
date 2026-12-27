---
type: use-case
date: 2026-12-27
tools: [claude-code]
mechanism: [hooks]
domain: dev-automation
task: 병렬로 작업하는 Claude Code·GitHub Copilot 세션 간 설계 결정을 PR 이전에 실시간 공유
outcome: 미확인 (Show HN 1점·댓글 0, 공개 초기 단계라 정량 효과 보고 없음)
model: 미확인
cost: 미확인
permissions: 미확인
maturity: prototype
evidence: anecdotal
importance: low
uses: [course]
source: https://github.com/owulveryck/au-courant
---

> **공식**: Claude Code·GitHub Copilot로 hooks(에이전트 훅)를 활용해 동시에 작업하는
> 여러 에이전트 세션 간 설계 결정 공유를 수행 → 효과는 미확인(공개 초기 단계)

## 무엇을 자동화했나

여러 팀원이 각자 별도의 코딩 에이전트(Claude Code, GitHub Copilot 등)를 동시에 돌릴 때,
한 세션에서 내린 결정(예: 필드명 변경)이 다른 세션에 전달되는 시점은 보통 "PR을 올린
뒤"다. 그 사이 다른 세션은 이미 낡은 전제로 작업을 계속한다. au-courant(개발자
owulveryck, 2026-12-27 Show HN 공개)은 이 지연을 없애 **다른 세션이 여전히 작업 중인
동안** 결정을 전달하는 것을 목표로 한다.

## 어떻게 구성했나 (아키텍처)

- 에이전트 훅(hook)이 세션의 결정을 가로채 분류기(classifier)로 보낸다.
- 분류기는 닫힌 주제 목록(closed list of subjects) 중 하나로 결정을 분류한다.
- 분류된 결정은 **공유 로컬 튜플 스페이스(shared local tuple space)**에 기록된다.
- 다른 세션(Claude Code·Copilot)의 훅이 같은 튜플 스페이스를 구독해 새 결정이 생기면
  자동으로 전달받는다.
- 데모 실행에는 Go·tmux·로그인된 Claude Code가 필요하고, 일부 데모는 GitHub Copilot
  CLI도 함께 쓴다.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | 미확인 |
| 비용 | 미확인 |
| 권한 설계 | 미확인 (로컬 프로세스 간 공유 상태 — 권한 모델 자체가 아직 문서화되지 않음) |
| 성숙도 | prototype (2026-12-27 Show HN 공개, 데모 수준) |

## 성과와 수치

Show HN 게시물은 공개 당일 기준 **1점·댓글 0개**로 커뮤니티 검증이 거의 이뤄지지
않았다(evidence: anecdotal). 정량적 효과(충돌 감소율, 시간 절감 등)는 원문에 보고되지
않는다 — "미확인"이 정답이다.

## 재현 가이드

- **난이도**: 중 (Go·tmux·CLI 에이전트 로그인 설정 필요)
- **준비물**: Go 런타임, tmux, 로그인된 Claude Code(일부 데모는 GitHub Copilot CLI 포함)
- **핵심 단계**:
  1. 저장소 클론 후 로컬에서 Claude Code·Copilot CLI 세션을 각각 tmux 창에서 실행
  2. 공유 튜플 스페이스를 가리키는 훅을 두 세션에 설정
  3. 한 세션에서 설계 결정(예: 필드명 변경)을 유도하는 프롬프트 실행
  4. 다른 세션의 훅이 해당 결정을 수신해 반영하는지 확인

## 강의·AX 활용 포인트

- **강의**: "여러 에이전트가 동시에 같은 코드베이스를 건드릴 때 무엇이 깨지는가"를
  보여주는 멀티에이전트 조율(multi-agent coordination) 수업 소재로 쓸 수 있다 — 다만
  검증이 거의 안 된 프로토타입임을 먼저 명시해야 한다.
- **AX**: 아직 조직 도입을 뒷받침할 근거가 없다. "병렬 에이전트 작업의 조율 비용"이라는
  문제 자체는 실재하므로, 이 문제의식만 인용하고 도구 자체는 추천하지 않는 것이 안전하다.

## 출처

- [GitHub — owulveryck/au-courant](https://github.com/owulveryck/au-courant)
- [Show HN — Pass decisions between AI agent sessions (Claude Code and Copilot)](https://news.ycombinator.com/item?id=51077499)
