---
type: use-case
date: 2026-12-26
tools: [claude]
mechanism: [vibe-coding]
domain: personal-productivity
task: 채팅으로 설명한 미니 앱을 설치형 앱으로 전환해 반복 사무 업무 7종을 자동화
outcome: 설치형 앱 7종(Writingly·Inbox Manager·Media Studio·Claude Cal·Usage Optimizer·Sift·Vitals) 팀 상시 사용 (일화, 정량 미확인)
model: 미확인
cost: 미확인
permissions: 설치 시 로컬 파일 접근·커넥터 권한을 사용자가 개별 승인(신뢰 등급 게이팅)
maturity: production
evidence: anecdotal
importance: medium
uses: [course]
source: https://www.youtube.com/shorts/K7mQDBvy7xg
---

# Ben AI, Claude "Install as app"로 사내 미니 앱 7종을 일상 도구로 전환

> **공식**: Claude(Install as app, vibe-coding)로 채팅에서 만든 아티팩트를 설치형 앱으로
> 전환해 반복 사무 업무 7종을 수행 → 팀이 매일 쓰는 상시 도구로 정착 (일화, 정량 미확인)

## 무엇을 자동화했나

Anthropic이 2026-11-24 공식 출시한 **"Install as app"** 기능 — 채팅에서 설명한 앱을
Claude가 라이브 아티팩트로 만든 뒤, Claude 데스크톱 앱(Mac·Windows)에서 "Install as app"을
누르면 독립 아이콘·창을 갖는 상시 앱으로 전환되는 구조 — 를 활용해 Ben AI 채널이 팀이
실제로 매일 쓰는 미니 앱 7종을 공개했다: **Writingly**(글쓰기 보조), **Inbox Manager**(메일
정리), **Media Studio**(미디어 제작), **Claude Cal**(캘린더), **Usage Optimizer**(사용량
최적화), **Sift**(정보 선별), **Vitals**(상태 모니터링).

## 어떻게 구성했나 (아키텍처)

1. 채팅에서 원하는 앱을 자연어로 설명 → Claude가 아티팩트(웹앱)로 즉시 생성
2. 아티팩트의 공유/설치 메뉴에서 "Install as app" 실행 → 별도 아이콘·창을 가진 영속 앱으로
   전환, 아티팩트를 수정하면 설치된 앱도 자동 갱신
3. 설치된 앱은 사용자의 Claude 계정을 그대로 쓰며(별도 API 키·로그인 불필요), 커넥터
   (connectors)와 로컬 파일 읽기/쓰기·프로그램 실행까지 확장 가능 — 단 조직 외부인이
   기여한 아티팩트는 기본적으로 전체 컴퓨터 접근이 차단되는 신뢰 게이트가 있다
4. Team·Enterprise 관리자는 기능을 조직 전체에 기본값으로 켜지 않고 명시적으로 승인해야
   사용 가능 — 공유 설치형 앱이 조직의 승인되지 않은 자동화 경로가 되는 것을 막는 설계

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | 미확인 |
| 비용 | 미확인(Claude 구독 내 포함, 별도 과금 언급 없음) |
| 권한 | 설치 시 로컬 파일 접근·프로그램 실행 권한은 신뢰 등급(조직 내부 기여 여부)에 따라 게이팅, 관리자가 조직 차원 ON/OFF 결정 |
| 성숙도 | production (기능 자체는 2026-11-24 정식 출시, 베타 상태 — macOS·Windows만 지원, 로그인·온라인 필수, ZDR·HIPAA 미지원) |

## 성과와 수치

정량 성과 수치는 공개되지 않았다. Ben AI 채널은 "팀이 매일 쓰는 7개 앱"이라고만
소개했고(일화), HN 반응은 31점·댓글 3개로 크지 않았다 — 댓글 중 한 명은 "조직 외부
기여자가 만든 아티팩트를 설치하는 구조 자체가 소프트웨어 공급망 리스크"라고 지적했다.

## 재현 가이드

- **난이도**: 하
- **준비물**: Claude 유료 플랜(Mac·Windows 데스크톱 앱), 설치하려는 반복 업무의 명확한
  설명
- **핵심 단계**:
  1. 채팅으로 원하는 미니 앱을 구체적으로 설명(입력·출력·반복 주기를 명시할수록 결과가
     좋다)
  2. 아티팩트가 생성되면 핵심 기능을 먼저 테스트 — 설치 전에 로직을 고친다
  3. "Install as app"으로 전환, 필요한 경우만 로컬 파일·커넥터 권한을 추가 승인
  4. 조직 차원 배포 전에는 관리자 설정에서 기능이 켜져 있는지, 신뢰 게이트가 의도대로
     동작하는지 먼저 확인

## 12-30 후속 — "Inbox Manager" 단독 딥다이브: 긴급도 분류 + 내 말투로 답장 초안

Ben AI가 위 7종 중 **Inbox Manager**만 따로 떼어 별도 영상으로 공개했다("I built a Claude
app that only shows urgent emails", 2026-12-30). 기존 소개 영상이 7개 앱을 훑기만 했다면,
이번엔 메일 앱 하나의 구체적 동작 방식을 설명한다.

- **기능**: Gmail 연동. 사용자가 정한 규칙으로 받은편지함을 긴급도순으로 재정렬하고,
  **과거에 보낸 메일(사용자의 말투)을 학습해 답장 초안을 자동 작성**한다.
- **읽는 법**: "Install as app"이 단순 설치 메커니즘 소개에서, 반복 업무(메일 트리아지)를
  겨냥한 구체적 제품으로 좁혀지는 사례 — 아티팩트 하나가 범용 데모에서 특정 업무용
  도구로 구체화되는 과정을 보여준다.

## 12-29 후속 — "Writingly" 단독 딥다이브: Claude Haiku 기반 메뉴바 윤문 도구

Ben AI가 7종 중 **Writingly**도 "Inbox Manager"(위 12-30 후속)와 같은 패턴으로 따로
떼어 공개했다("Write better in any app with this free Claude app", 2026-12-29).

- **기능**: 메뉴바 상주 앱. Mail·Slack·Chrome·Notes 등 **임의의 앱에서 텍스트를
  선택**하면 윤문·동의어 찾기·문법 교정·단어 정의·요약을 수행한다.
- **모델이 명시됨**: 이 시리즈에서 드물게 **Claude Haiku** 사용이 영상 설명에 직접
  언급됐다 — 가벼운 텍스트 편집 작업에는 경량 모델을 쓴다는 설계 판단을 보여주는
  사례라, 이 페이지의 "모델: 미확인" 필드를 Writingly 한정으로는 구체화할 수 있다.
- **읽는 법**: "Install as app" 개요 → "Inbox Manager" 딥다이브 → "Writingly" 딥다이브로
  이어지는 시리즈가, 아티팩트 하나하나를 범용 데모에서 특정 반복 업무용 도구로
  구체화하는 같은 패턴을 반복하고 있다.

## 강의·AX 활용 포인트

- **course**: "아티팩트"와 "설치형 앱"의 차이(일회성 산출물 vs 영속적 재사용 도구)를
  설명하는 좋은 소재 — 같은 Claude 대화에서 나온 결과물도 "한 번 쓰고 버리는 것"과
  "매일 쓰는 도구로 승격하는 것"을 구분하게 해준다.
- **ax**: 조직 배포 시 "외부 기여 아티팩트의 전체 컴퓨터 접근 차단" 같은 신뢰 게이트
  설계는 비개발자가 만든 섀도 자동화가 조직 보안 경계를 넘지 않도록 하는 참고 사례다.

## 출처

- [Anthropic — Install as app 공식 변경로그](https://claude.com/changelog/install-claude-artifacts-as-apps) (2026-11-24)
- [Ben AI — "Claude can now turn any chat into a real app"](https://www.youtube.com/shorts/m2j3AWiz-58) (2026-12-26)
- [Ben AI — "7 free Claude apps my team uses every day"](https://www.youtube.com/shorts/S9sSdh7z_fQ) (2026-12-26)
- [Ben AI — "I built a Claude app that only shows urgent emails"](https://www.youtube.com/watch?v=YXKpXdTe_zg) (2026-12-30)
- [Ben AI — "Write better in any app with this free Claude app"](https://www.youtube.com/shorts/_5bwhXjA2PI) (2026-12-29)
- raw: [[raw/2027-01/benai-writingly-claude-haiku]]
