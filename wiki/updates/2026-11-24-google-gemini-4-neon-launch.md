---
type: update
date: 2026-11-24
tools: [gemini]
importance: high
uses: [course, ax]
source: https://latent.space/p/ainews-gemini-4-neon-marks-gdm-s-full-return-as-a-frontier-lab/
---

# Google Gemini 4 "Neon" 출시 — 세 번째 Gemini 4 모델, 리더보드 최상위권

## 무엇이 바뀌었나

[[2026-09-30-google-gemini-4-argon-launch]]·[[2026-10-28-google-deepmind-gemini-4-carbon-launch]]에 이은 Gemini 4 계열 세 번째 모델 Neon이 11-23~24에 나왔다(Latent Space AINews 11-24). 가격은 해당 글에 없다(미확인).

- **벤치마크(2차 정리)**: LiveBench에서 GPT-6.2 Astra·Claude Fable을 앞섰다는 것이 글의 부제. Theo의 TypeScript→Rust 변환 벤치에서 런타임 48.6% 단축. 한 추정은 Artificial Analysis에서 xhigh 설정이 Opus Max와 비슷하고 태스크당 $6.44 대 $10.04라고 본다(출처 불명의 개인 추정). Humanity's Last Exam은 Astra 90.7%가 선두.
- **제품**: Workspace 고객은 Gemini 앱에서 쓸 수 있고, 실험적 "anti-slop" 프론트엔드 디자인 스킬을 함께 냈다. Workspace MCP 서버 8종은 같은 날 GA([[2026-11-24-google-workspace-mcp-servers-ga]]).
- **채택 신호**: Pichai가 API 첫날 사용량 기록을 언급, Antigravity 일일 토큰은 Argon 출시 6주 뒤 82% 증가, Perplexity는 1,200억 토큰 이상을 처리했다고 한다.

## 도구 실사용 평가(여러 사용자 겹침)

Perplexity CEO는 지능은 Opus와 Fable 사이, 응답 스타일은 최상으로 평가했다. 반면 비판을 받으면 과하게 맞장구치고 과교정하는 "glazing" 보고가 여러 건이고, Reddit 댓글은 Claude의 도구 생태계에 Antigravity가 아직 못 미친다고 본다. Simon Willison은 Neon으로 SVG 포스터를 만들어 코드 기반 이미지 생성의 이점을 논했다(아래 출처 참조).

## 왜 중요한가

세 모델을 6주 간격으로 낸 Google의 속도와 "Workspace 안에서 바로 쓰는" 배포 경로가 강점이다. 도구 선택 관점에서는 모델 성능보다 쿼터·과금 변경(11-29 Antigravity 4배 소모 논란, 11-30 철회)이 체감 변수다.

## 출처

- [Latent Space AINews — Gemini 4 Neon](https://latent.space/p/ainews-gemini-4-neon-marks-gdm-s-full-return-as-a-frontier-lab/) ([[raw/2026-11/google-gemini-4-neon]])
- [Simon Willison — Code-driven AI illustrations](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ([[raw/2026-11/simon-code-driven-illustrations]])
