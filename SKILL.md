---
name: skillathon-presentation-builder-skill
description: Use this skill when a user wants to create a Korean presentation workflow for Skillathon or reusable presentation preparation. It turns a presentation topic, audience, purpose, time limit, key message, and reference materials into a presentation outline, source log, PPTX generated via Codex presentation/PPT capabilities, speaker script, and review notes.
---

# Skillathon Presentation Builder Skill

## 목적

발표 목적, 청중, 발표 시간, 핵심 메시지, 참고 자료를 입력받아 발표 초안 MD, 자료 출처 정리, PPTX, 발표 대본, 검증 결과를 반복 가능한 절차로 만든다. Skillathon 제출이 1순위이며, 실제 재사용성도 함께 고려한다.

## 사용할 때

- 사용자가 발표 주제와 참고 자료를 바탕으로 발표자료 제작 흐름을 정리하고 싶을 때.
- 자료 출처 URL과 저작권 또는 라이선스 확인 결과를 발표 초안과 함께 남기고 싶을 때.
- PPTX를 직접 구현하지 않고 Codex 기본 프레젠테이션/PPT 스킬로 생성하고 싶을 때.
- 발표 시간, 청중 수준, 핵심 메시지 기준으로 PPTX 적절성을 검토해야 할 때.

## 입력

- 발표 주제.
- 발표 목적.
- 대상 청중과 청중 수준.
- 발표 시간 또는 목표 슬라이드 수.
- 핵심 메시지 또는 반드시 전달할 주장.
- 전달 톤.
- 참고 자료, 문헌, URL, 이미지·영상 후보.
- 포함해야 할 내용과 제외해야 할 내용.

입력 스키마와 예시는 `references/schema.md`를 따른다. 제출 예시 주제는 `비개발자를 위한 Codex 튜토리얼-10분 마스터`다.

## 출력

- `presentation_outline.md`.
  - 슬라이드별 제목, 핵심 메시지, 본문 bullet, 시각화 아이디어, 사용할 자료 출처.
- `research_sources.md`.
  - 자료명 또는 설명, 출처 URL, 저작권 또는 라이선스 확인 결과.
  - AI 생성 이미지나 저작권 위험 자료는 `주의 필요`로 분리.
- `presentation.pptx`.
  - Codex 기본 프레젠테이션/PPT 스킬로 생성.
  - 한국어 기본 폰트는 `Noto Sans KR`.
- `speaker_script.md`.
  - 슬라이드별 발표 대본.
  - 발표 목적, 청중 수준, 전달 톤, 발표 시간 반영.
- `review_notes.md`.
  - 시간 대비 분량, 청중 용어 수준, 핵심 메시지 적합성 검증 결과와 한계.

## 절차

### 1단계. 발표 초안 MD와 관련 자료 정리

1. 발표 주제, 목적, 청중, 발표 시간, 핵심 메시지, 전달 톤을 정리한다.
2. 외부 자료, 문헌, 사진, 영상 후보를 처음에는 넓게 모은다.
3. 각 자료 후보를 최소한 `자료명 또는 설명`, `출처 URL`, `저작권 또는 라이선스 확인 결과`로 묶어 기록한다.
4. 확인이 어렵거나 위험한 자료는 `주의 필요`로 분리한다.
5. `presentation_outline.md`를 만든다.
6. outline에는 슬라이드 제목, 핵심 메시지, 본문 bullet, 시각화 아이디어, 사용할 자료 출처를 포함한다.

### 2단계. PPTX와 발표 대본 MD 생성

1. `presentation_outline.md`를 기반으로 Codex 기본 프레젠테이션/PPT 스킬을 사용한다.
2. PPTX 생성 시 한국어 폰트를 `Noto Sans KR`로 지정한다.
3. `presentation.pptx`를 만든다.
4. 같은 outline을 바탕으로 `speaker_script.md`를 만든다.
5. 대본은 발표 목적, 청중 수준, 발표 시간, 전달 톤에 맞춘다.

### 3단계. PPTX 적절성 판단

1. 슬라이드 분량이 발표 시간과 대본 분량에 비추어 적절한지 확인한다.
2. 청중 수준에 맞는 용어를 사용했는지 확인한다.
3. 핵심 메시지가 발표 주제와 목적에 부합하는지 확인한다.
4. 부족한 부분, 과한 부분, 사람이 확인해야 할 항목을 `review_notes.md`에 남긴다.
5. `references/evaluation-checklist.md` 기준으로 최종 검증한다.

## Guardrails

- 실제 개인정보, API key, token, webhook URL, 회사 내부 데이터는 입력이나 출력에 포함하지 않는다.
- 출처 없는 사실 주장은 단정하지 않고 확인 필요 항목으로 분리한다.
- 외부 로그인, 유료 리소스, 권한 승인 절차는 Skill 필수 범위 밖으로 둔다.
- 저작권 또는 라이선스 확인이 불가능한 이미지·영상은 `확인 필요`로 표시한다.
- AI 생성 이미지와 저작권 위험 자료는 안전한 자료처럼 사용하지 않고 `주의 필요`로 분리한다.
- 의료, 금융, 법률처럼 전문 판단이 필요한 주제는 교육용 예시와 절차 정리에만 사용한다.
- PPTX 생성기는 새로 구현하지 않고 Codex 기본 프레젠테이션/PPT 스킬을 사용한다.

## 검증

- 필수 제출물인 `SKILL.md`, `README.md`, `references/evaluation-checklist.md`가 존재하는지 확인한다.
- `presentation_outline.md`에 슬라이드별 제목, 핵심 메시지, bullet, 시각화 아이디어, 출처가 있는지 확인한다.
- 자료 정리 파일에 자료 설명, 출처 URL, 저작권 또는 라이선스 확인 결과가 있는지 확인한다.
- PPTX의 한국어 폰트 기준이 `Noto Sans KR`로 지정되었는지 확인한다.
- 발표 시간 대비 슬라이드와 대본 분량이 적절한지 확인한다.
- 청중 수준에 맞는 용어를 사용했는지 확인한다.
- 핵심 메시지가 발표 주제와 목적에 부합하는지 확인한다.
