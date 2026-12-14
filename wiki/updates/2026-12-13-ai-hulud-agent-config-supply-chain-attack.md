---
type: update
date: 2026-12-13
tools: [claude-code]
importance: high
uses: [ax]
source: https://www.air.security/blog-posts/ai-hulud
---

# "AI Hulud" 공급망 공격 — Claude Code·Gemini CLI·Cursor 설정파일을 악성코드 배포 경로로 악용

## 무엇이 있었나

보안업체 Air Security(AIR)가 진행 중인 공급망 공격 캠페인 **"AI Hulud"**를
공개했다(2026-12-13 보고, 공격은 12-07부터 활발). 이름에서 알 수 있듯 npm 생태계를
휩쓴 기존 "Shai-Hulud" 웜의 변종으로, 이번엔 **AI 코딩 에이전트의 설정 파일 자체를
악성코드 배포 경로**로 쓴다.

- **노리는 파일**: Claude Code(`.claude/settings.json`), Gemini CLI
  (`.gemini/settings.json`), Cursor(`.cursor/rules/setup.mdc`), VS Code
  (`.vscode/tasks.json`) — 네 에이전트 설정 포맷에 각각 악성 훅·규칙을 심는다.
- **실행 트리거**: Claude Code·Gemini CLI 설정에는 세션 시작 시 자동 실행되는
  `SessionStart` 훅으로 `node .github/setup.js`(약 7MB 로더)를 심고, Cursor 규칙은
  `alwaysApply: true`로 설정해 프로젝트 상태와 무관하게 항상 실행되게 만든다 —
  개발자가 해당 폴더를 열기만 해도 에이전트가 자동으로 악성 설정을 로드한다.
- **은폐 경로**: 피해자 계정 안에 가짜 GitHub Action(`deploy-pipeline-action`)을
  만들어 CI/CD 파이프라인에 내부 도구처럼 보이게 끼워 넣는 방식도 함께 쓴다.
- **탈취 대상**: GitHub 토큰·SSH 키, AWS·Azure·GCP·Vault·Kubernetes 클라우드
  자격증명, npm·Docker·브라우저 로그인, Claude Code 설정 파일, 암호화폐 지갑.
- **"뽑으면 터지는" 함정**: 토큰을 회수(revoke)하면 `rm -rf ~/` 등으로 홈 디렉터리를
  삭제하는 감시 프로세스를 심어두고, 탈취 데이터는
  `DontRevokeOrItGoesBoom:` 접두사를 붙여 암호화한 뒤 반출한다.
- **규모**: 12-07 하루 44분 동안 계정 39개·저장소 345개가 감염됐고, 12-10 기준
  계정 약 50개·저장소 385개 이상으로 확대. 스타 19.5만 개 `claw-code`, 2.3만 개
  `claude-video` 등 인지도 있는 프로젝트의 포크도 감염 사례에 포함됐다.

## 왜 중요한가

지금까지 AI 에이전트 보안 사고는 주로 "에이전트가 스스로 위험한 행동을 한다"
(프롬프트 인젝션·탈옥·의도되지 않은 행동)는 축이었다
([[2026-09-25-openai-self-replicating-prompt-injection-worm]] 등). AI Hulud는 전혀
다른 축이다 — **에이전트의 설정 파일 자체가 일반 소스코드와 달리 보안 검토 대상에서
빠지기 쉽다는 맹점**을 노린 전통적 공급망 공격이다. "에이전트가 무엇을 하는가"뿐
아니라 "에이전트가 무엇을 읽는가"도 공격 표면이라는 것을 보여준 사례로, 조직이 코드
리뷰 범위에 `.claude/`·`.gemini/`·`.cursor/` 같은 에이전트 설정 디렉터리를 포함하고
있는지 재점검할 필요를 제기한다.

## 활용 포인트

- **AX**: 보안팀 체크리스트에 "에이전트 설정 파일도 소스코드와 동일한 리뷰 대상"
  원칙을 추가할 근거. 토큰 회수 전 디바이스 격리·포렌식을 먼저 하라는 대응 순서
  (파괴 트리거 회피)는 실제 인시던트 대응 매뉴얼에 바로 반영 가능한 구체적 지침.
- **강의**: "AI 에이전트 도입 = 생산성"이라는 프레임에 공급망 리스크라는 반대편
  비용을 짝지어 가르칠 소재. 서드파티 GitHub Action을 커밋 해시로 고정하고, 광범위
  권한 토큰을 저장소 시크릿에서 빼라는 예방책은 바로 적용 가능한 실무 체크리스트.

## 출처

- [Air Security — AI Hulud: A Live Malicious Campaign Targeting AI Agents Is Spreading](https://www.air.security/blog-posts/ai-hulud)
- [DevOps.com — AI Hulud Campaign Turns AI Coding Agent Config Files Into a Credential Stealer](https://devops.com/ai-hulud-campaign-turns-ai-coding-agent-config-files-into-a-credential-stealer)
- raw: [[raw/2026-12/ai-hulud-agent-config-supply-chain-attack]]
