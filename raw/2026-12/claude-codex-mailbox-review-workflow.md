# Claude Code Writes, Codex Reviews: A Two-Agent Workflow That Doesn't Fight — 수집 메모

원문: https://dev.to/michael_chuang_f9e5809d21/claude-code-writes-codex-reviews-a-two-agent-workflow-that-doesnt-fight-317c
(Michael Chuang, DEV Community, 2026-12-02)

## 핵심 내용 (WebFetch 수집, 2026-12-11)

- 역할 분리: Claude Code = 유일한 작성자(코드 작성·테스트 실행·인수인계 노트), Codex = 독립
  리뷰어(읽기전용, 코드를 직접 고치지 않고 판정만 반환), 사람 = 제품 결정·디바이스 테스트·
  계정 작업·최종 배포.
- 핸드오프: 깃 폴더 내부(버전관리 제외)의 경량 로컬 메일박스로 비동기 소통. 리뷰어 판정에
  커밋 콘텐츠 해시를 붙여 중복 방지. Claude Code는 다음 실행에서 "실패" 항목만 처리.
- FAIL 판정 3요소: 위치(파일·줄 번호) / 결함 유형(구현·명세·문서 중 무엇이 틀어졌는지) /
  통과 조건(다음 리뷰 통과 요건). 재검토는 변경 항목만, 불변 코드는 리뷰 스킵.
- 실측 사례: 티켓 1건을 3번 재작성한 재작업 사이클에서 전체 토큰의 약 60%가 재작업에 소모.
- 실제 발견 사례: 중국 전통 음력 규칙 앱에서 Codex가 비-버그 결함 3건 발견(버전 불일치,
  뒤집힌 논리적 주장, 추론 결과를 원자료처럼 표기).

## 활용

[[claude-codex-mailbox-review-workflow]] use-case 페이지로 반영(2026-12-11).
