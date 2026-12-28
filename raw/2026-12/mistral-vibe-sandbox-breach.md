# Mistral — Vibe Sandbox 보안 침해, 자격증명 교체 권고 (수집 메모)

- 1차 소스: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
  (WebFetch 403으로 직접 확인 불가 — techradar 등 2차 보도로 교차확인)
- 2차: https://www.techradar.com/pro/security/we-cannot-confirm-precisely-what-data-was-present-mistral-reveals-security-incident-hit-ai-vibe-sandboxes
- 수집: WebSearch

## 핵심 발견

- 신원 미상 제3자가 2026-11-03·11-04에 생성된 일부 Mistral Vibe 샌드박스(코딩 에이전트
  제품 [[2026-12-05-mistral-vibe-launch]]의 임시 실행 환경)에 접근.
- Mistral이 12-24부터 영향받은 고객에게 이메일 발송, 샌드박스에 저장된 비밀값·
  자격증명 교체/폐기 권고.
- 노출 가능 데이터: 어떤 데이터가 실제로 있었는지 Mistral도 정확히 확인 불가 — 사용
  방식에 따라 GitHub 저장소 소스코드, 업로드 파일, 세션 콘텐츠·기록 포함 가능.
- 대응: 침해는 수 시간 내 봉쇄, 탈취된 자격증명 무효화, 영향받은 샌드박스 환경 전체 폐기.
- 올해 들어 Mistral의 두 번째 공시된 침해.

## 처리

- [[2026-12-05-mistral-vibe-launch]]에 12-28 후속 절로 반영 (코딩 에이전트 샌드박스
  보안이라는 AX 관점 — 멀티테넌트 에이전트 실행 환경의 자격증명 격리 설계 중요성).
