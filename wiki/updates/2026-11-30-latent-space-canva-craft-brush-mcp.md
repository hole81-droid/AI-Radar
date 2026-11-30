---
type: update
date: 2026-11-30
tools: []
importance: low
uses: [ax]
source: https://latent.space/p/canva/
---

# Canva의 AI 전략 — 자체 이미지 모델 Craft·Brush, 영상은 MCP로 외부 모델 연결

Latent Space가 Canva의 AI 연구 총괄 Stef Corazza를 인터뷰했다(11-30).

- **규모**: 2025년 말 MAU 2억 6천만, 기업가치 약 $330억(기사 표현으로 Figma의 3배 이상).
- **Craft**: 2025년 말부터 처음부터 학습한 이미지 생성·편집 모델. 장면 그래프로 레이아웃을 먼저 계획한 뒤 확산으로 그린다. 9항목 디자인 루브릭이 학습에 피드백된다. DesignArena 이미지 리더보드에서 4위로 데뷔해 현재 12위, 이미지당 약 3센트(OpenAI 선두 모델은 $0.053).
- **Brush**: 텍스트·레이아웃 편집용 비전-언어 모델. 미공개 오픈웨이트 모델 기반이며 Canva AI Pro 티어에 제공.
- **평가**: 평가는 모델 개발의 일부이자 "끊임없는 피드백 루프". 편집기 안의 세밀한 사용자 선호 데이터를 쓴다.
- **영상·MCP**: 영상 모델은 만들지 않고 Seedance 2.5 같은 외부 모델을 MCP로 연결한다. Canva MCP는 GA이며 자사 제품과 같은 기능을 API·MCP로 연다.

AX 시사점: 앱 사업자가 "자체 모델 + 외부 모델 연결(MCP) + 사용자 선호 데이터"를 조합하는 방어 전략의 사례. 순위가 4위→12위로 밀린 점은 모델 단독 경쟁의 소모가 빠름을 보여준다. 관련: [[raw/2026-11/simon-code-driven-illustrations]].

## 출처

- [How Canva Competes in the AI Era](https://latent.space/p/canva/) ([[raw/2026-12/latent-space-canva-craft-brush]])
