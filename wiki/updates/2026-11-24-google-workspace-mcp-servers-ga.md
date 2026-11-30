---
type: update
date: 2026-11-24
tools: [gemini, claude-code]
importance: medium
uses: [ax, course]
source: https://techstackups.com/articles/google-workspace-ai-agents-mcp/
---

# Google Workspace MCP 서버 8종 GA — 단, Gmail은 "보내기"가 막혀 있다

## 무엇이 바뀌었나

Google이 11-24 Workspace의 공식 MCP 서버 8종(과 gwscli)을 정식 출시했다. 아래는 TechStackups(11-26)가 Google의 도구 목록·쿼터 문서를 읽고 정리한 것으로, 직접 실험한 결과가 아니다.

- **되는 것**: Docs·Slides·Tasks는 REST API와 거의 동등. Sheets 값·수식·서식·차트, Calendar 일정 CRUD·시간 제안, Chat 메시지 송신, Drive 검색·읽기·생성·복사, Gmail 검색·스레드 읽기·초안·라벨.
- **안 되는 것**: Gmail 전송·답장·전달·초안 수정은 "partner-only", 첨부 초안은 미지원. Drive 이동·이름변경·공유·댓글 불가, Sheets 신규 생성 불가.
- **쿼터**: 표준 등급은 제품·프로젝트별 일 5,000 요청, Gmail `search_threads`·`list_drafts`는 호출당 10으로 계산돼 하루 약 500회 검색. 유료 Scaled 등급은 2027-04-01 시작(가격 미공개), 2027-02-01부터는 REST를 직접 부르는 에이전트도 표준 쿼터를 적용받는다.
- Anthropic의 Google Workspace 커넥터는 전송·답장·전달을 광고하지만 Google이 파트너 접근 기준을 밝히지 않았다.

## 왜 중요한가

"메일 비서 에이전트"를 만들려는 조직은 초안까지는 되지만 발송은 사람이 눌러야 한다는 설계 제약을 안고 시작한다. 발송 단계에 사람 승인이 구조적으로 강제되는 셈이다. 쿼터 규칙이 2027년부터 바뀌므로 지금 구축하는 자동화의 운영비를 다시 계산해야 한다.

## 출처

- [TechStackups — Google Will Make AI Agents Use Its MCP Servers](https://techstackups.com/articles/google-workspace-ai-agents-mcp/) (HN 426점) ([[raw/2026-11/google-workspace-mcp-ga]])
