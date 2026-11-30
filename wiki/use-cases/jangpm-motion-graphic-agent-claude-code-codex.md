---
type: use-case
date: 2026-11-29
tools: [claude-code, codex]
mechanism: [skills, prd-driven]
domain: content-creation
task: 레퍼런스 영상을 참조해 모션그래픽 영상을 제작하는 에이전트를 공유(스토리보드 승인 포함)
outcome: 에이전트 GitHub 무료 공개, 레퍼런스 카탈로그 제공 (정량 성과 미확인)
model: 미확인
cost: 미확인
permissions: 미확인
maturity: pilot
evidence: claimed
importance: medium
uses: [course]
source: https://www.youtube.com/watch?v=HkYAmoVL0Qg
---

> **공식**: Claude Code·Codex로 에이전트 패키지(레퍼런스 참조+스토리보드 승인)를 활용해 모션그래픽 영상 제작을 수행 → 오픈소스 무료 공개, 시연 2건(채널 홍보 영상·리만 가설 콜라주)

## 무엇을 자동화했나

모션그래픽 영상 제작. "프롬프트를 주는 대신 에이전트를 통째로 준다"는 접근이다. 장피엠(Jangpm) 11-29 영상 설명과 목차 기준이며 영상 본문은 확인하지 못했다.

## 어떻게 구성했나 (아키텍처)

- 잘 만든 모션그래픽 영상을 **레퍼런스로 참조**해 연출을 다양화.
- 하네스에 넣은 장치 두 가지(영상 목차 07:48): 레퍼런스 참조와 **스토리보드 승인** 단계(설명란 "더 멋진 결과의 비결").
- 사람이 가설을 세우고 에이전트와 실험하며 에이전트를 개선하는 방법을 공유.
- 자료: [GitHub motion-graphic-video](https://github.com/byungjunjang/motion-graphic-video), [레퍼런스 카탈로그](https://motion-reference-catalog.vercel.app/).

## 벤치마크 데이터

모델·비용·권한 미확인, 성숙도 pilot(개인 제작·공개), 정량 성과 미확인.

## 성과와 수치

수치 없음. 설명란상 무료 공개와 시연 2건뿐이다. `claimed`.

## 재현 가이드

- 난이도: 중
- 준비물: Claude Code 또는 Codex, 저장소 클론, 참조할 영상
- 핵심 단계: ① 저장소 설치 ② 레퍼런스 선택 ③ 스토리보드 단계에서 승인 ④ 결과를 보고 에이전트 지침 개선

## 강의·AX 활용 포인트

슬라이드 에이전트([[jangpm-slide-master-claude-code-codex]])에 이은 같은 저자의 "에이전트 배포" 사례. 생성 전에 사람이 스토리보드를 승인하는 휴먼인더루프 설계를 가르치기 좋다.

## 출처

- [장피엠 영상](https://www.youtube.com/watch?v=HkYAmoVL0Qg) (11-29, 설명란 기준)
