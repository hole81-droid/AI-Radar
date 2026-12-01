# TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents

- arXiv: https://arxiv.org/abs/2610.22732 (2026-10 제출)
- GitHub: https://github.com/microsoft/TokenEconomizer
- MS Research 블로그: https://www.microsoft.com/en-us/research/blog/tokeneconomizer-learning-from-experience-to-make-ai-coding-agents-more-efficient/
- 포착: Papers with Code trending (paperswithcode.co), 2026-12-02 확인(당시 age ~53일)

## 핵심 내용 (WebFetch abstract + WebSearch 요약, 2026-12-02 수집)

### 방법
코딩 에이전트의 **외부 블랙박스 컨트롤러**. 에이전트 자체를 바꾸지 않고, 완료된 실행
궤적(trace)에서 학습해 환경별(repo별) 비용 정책을 계속 다듬는다. 세 가지 개입:
1. 어떤 운영 마이크로스킬을 주입할지
2. 지속적으로 쓰이지 않는 도구를 가지치기(prune)할지
3. 비생산적인 실패 루프에 언제 개입할지

### 평가
Claude Code·Codex·GitHub Copilot CLI 3개 코딩 에이전트 × 프런티어 모델 조합, 4개 벤치마크·
579개 과제, 30개 레포지토리 조합.

### 결과(정량)
- 평균 토큰 비용 **18.4~30.9% 절감**, 과제 성공률은 비슷하게 유지
- 모든 테스트된 레포×에이전트×모델 조합에서 비용 절감 — 범위 5.2~40.1%
- 특화 도메인(순차 웹개발·보안감사)에서도 6.4~21.2% 절감
- 학습한 정책은 로컬에 남음(사용자 머신 바깥으로 안 나감)

## 메모
- GitHub 공개(재현 가능) + 3개 실제 코딩 에이전트(Claude Code 포함) 대상 실측이라 "업무 적용
  Case"로 페이지화하기 좋은 조건(코드 존재·정량 수치·우리 도구 포함).
