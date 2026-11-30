# Inkling 2 Mini (Thinking Machines Lab, 2026-11-20) + GLM-5.4
출처: https://thinkingmachines.ai/news/inkling-2-mini/ · https://z.ai/blog/glm-5.4 · https://simonwillison.net/2026/Nov/23/glm-54/ (수집 2026-12-01)

Inkling 2 Mini: 총 26.4B·활성 3.4B MoE(루프 포함 5.4B), 메모리 약 20GB. 24층, 중간 두 블록이 토큰당 3회 반복(층 48회 통과). 전문가 2/3 가지치기 후 1T 증류 토큰. 가중치 공개(라이선스는 페이지에 미기재), Tinker·vLLM·Ollama(32GB 이상 Mac)·Unsloth 지원.
벤치: DeepSWE v1.1 48.2%, Vals Index v2.2 46.5%, SWE-bench Verified 79.2%, Terminal Bench v2.1 71.6%, BrowseComp 79.0%, MCP Atlas 82.7%, AA Index 20.1(Qwen3.8-27B와 동률). 약점: MultiChallenge 50.0%, ComplexConstraints 33.4%, 지식은 루프로 늘지 않음.
GLM-5.4(z.ai, 11-23): 자사 첫 루프 트랜스포머(가중치 공유 층 반복). 벤치 수치 없음, 가중치는 "안전 보강 후 공개 예정", 일반 API 미제공(Coding Plan 구독으로 접근). Simon Willison: 펠리컨 평가 "별로".
