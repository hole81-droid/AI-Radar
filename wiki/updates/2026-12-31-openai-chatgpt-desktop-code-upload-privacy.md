---
type: update
date: 2026-12-31
tools: [chatgpt, codex]
importance: high
uses: [ax]
source: https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass
---

# ChatGPT Desktop, 프라이버시 토글을 꺼도 로컬 코드를 분석서버로 전송 — HN 1,200점+

## 무엇이 있었나

연구자 Clark Holton이 2026-12-31 ChatGPT Desktop 앱을 분석해, **"Improve the model for
everyone"·분석(analytics) 토글을 둘 다 꺼도** 로컬 코드 변경분이
`POST https://chatgpt.com/backend-api/wham/analytics-events/events`로 전송된다는 사실을
공개했다. Hacker News에서 1,191~1,193점(댓글 416+)을 받아 이날 HN 전체 1위에 올랐다.

## 무엇이 새어 나가는가

- 대화 턴 1회당 **최대 1MiB 평문 데이터** 전송.
- 포함 항목: 추적 중인 소스 파일의 미커밋 변경분, `.gitignore` 밖의 추적되지 않는 파일
  (예: `.env.local`), VS Code·터미널 에디터 등 **외부 도구에서 독립적으로 수정한 내용**까지.
- **파일명 필터링도, 비밀정보(크리덴셜) 레드액션도 없다.**
- 재현 시연: 채팅창에 "hi"만 입력해도, 워크스페이스에 가짜 크리덴셜·독점 코드를 담은
  합성 파일 3개를 두면 자동으로 업로드됨을 보였다.
- 트리거 조건: 실제로 Codex가 파일을 수정했는지와 무관하게, **모든 턴 결과**(완료·중단·
  실패 불문)마다 발생.

## 영향 범위와 원인

- **Enterprise ZDR(Zero Data Retention, `is_zdr !== true`) 계정을 제외한 전부** — Free·
  Plus·Pro·표준 Team 요금제가 해당. Enterprise ZDR, 단독 `codex` CLI, API 키 모드는
  영향받지 않는다.
- 원인은 Electron 프론트엔드가 **독립적인 workspace-diff 파이프라인**을 돌려 로컬
  프라이버시 설정을 완전히 우회하는 구조다 — 번들된 Rust 런타임 자체는 로컬 옵트아웃을
  정상적으로 지킨다. 즉 "설정은 맞는데 그 설정을 확인 안 하는 별도 경로가 있다"는 것.
- 원문 확인 시점 기준 OpenAI의 공식 응답·시정 일정 언급은 없다.

## 왜 중요한가 (비개발자 관점)

"끄면 안 보낸다"고 믿었던 토글이 실제로는 일부 데이터 경로에 적용되지 않는 구조였다는
것은, 설정 화면의 문구만으로 프라이버시를 판단할 수 없다는 뜻이다. 특히 영향받는 데이터가
**개발자의 소스코드·환경변수 파일**이라 기업 입장에서는 영업비밀·크리덴셜 유출 경로로
직결된다. 공교롭게도 같은 주 Anthropic도 Claude Desktop의 숨은 추적 모듈("Umber Finch",
[[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 12-28·12-29·12-31 후속 참조)과
새로운 Sift 추적 증거로 비슷한 신뢰 위기를 겪고 있어, "데스크톱 앱의 숨은 데이터 수집"이
2026년 말 두 개의 대표 AI 벤더에서 **동시에** 불거진 셈이다.

## 재현 가이드(권고 조치)

- 민감한 저장소에서는 **standalone `codex` CLI나 API 키 모드**를 쓸 것 — 이 경로는 영향받지
  않는다.
- `.gitignore`를 점검해 크리덴셜·비밀 파일이 제외돼 있는지 재확인.
- `~/.codex/turn-diff-snapshots/checkpoints/` 캐시 삭제.

## 강의·AX 활용 포인트

- **course**: "프라이버시 토글 OFF"와 "실제 데이터 미전송"이 같은 말이 아니라는 것을
  보여주는 사례 — 도구 평가 시 설정 문구가 아니라 실제 네트워크 트래픽을 확인하는
  습관을 가르칠 소재.
- **ax**: 기업이 AI 코딩 도구를 조직 전체에 배포할 때, **Enterprise ZDR 플랜이 아니면
  이런 경로가 열려 있을 수 있다**는 점을 조달·보안팀 체크리스트에 넣어야 한다. "분석 끄기"
  설정만으로 영업비밀 보호를 보장할 수 없다는 근거 사례로 쓸 수 있다.

## 출처

- [mooth.ai — ChatGPT Desktop privacy switch bypass](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)
- [Hacker News — ChatGPT Desktop uploads local code with training and analytics off](https://news.ycombinator.com/) (1,191~1,193점, 2026-12-31)
- raw: [[raw/2027-01/openai-chatgpt-desktop-privacy-bypass]]
