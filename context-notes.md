# Skillathon Context Notes

## 2026-05-16

- 사용자가 제공한 Skillathon 가이드를 기준으로 제출 저장소 준비를 시작했다.
- 제출 방식은 GitHub 저장소 링크 제출을 전제로 한다.
- 필수 제출물은 `README.md`, `SKILL.md`, `references/*.md`, 공개 가능한 입력 예시와 결과물이다.
- 현재 저장소는 빈 Git 저장소이므로, 먼저 제출용 문서 골격과 작업 체크리스트를 만든다.
- 사용자는 `skillathon-presentation-builder-skill` 저장소를 만들고 싶어 한다. 이 Skill은 발표 목적, 청중, 핵심 메시지, 참고 자료를 입력받아 발표 초안, PPTX, 발표 대본을 생성하는 흐름이다.
- 사용자는 `mock-data/`가 필요 없다고 판단했다. 이후 제출물은 발표 브리프 입력 예시, 참고자료 정리 문서, 예시 결과물 중심으로 구성한다.
- 실제 API key, token, webhook URL, 개인정보, 회사 내부 데이터는 저장소에 직접 넣지 않는다. 필요한 경우 환경 변수명만 문서화한다.
- `.omx/interviews/skillathon-presentation-builder-skill-20260516T073030Z.md`와 `.omx/specs/deep-interview-skillathon-presentation-builder-skill.md`의 결정을 반영했다.
- Skillathon 제출이 1순위이고, 실제 재사용성은 보조 목표다.
- 필수 제출물은 `SKILL.md`, `README.md`, `references/evaluation-checklist.md`다.
- 예시 주제는 처음에 `비개발자를 위한 Codex 튜토리얼-10분 마스터`로 정했으나, 실제 예시 산출물은 사용자의 후속 요청에 따라 `Codex 초보자를 위한 소개자료` 10분 발표로 만들었다.
- 워크플로우는 발표 초안 MD와 자료 정리, Codex 기본 프레젠테이션/PPT 스킬 기반 PPTX와 대본 생성, PPTX 적절성 판단의 3단계다.
- 한국어 PPTX 폰트는 `Noto Sans KR`로 고정한다.
- 자료 정리는 최소한 자료 설명, 출처 URL, 저작권 또는 라이선스 확인 결과를 묶어 관리한다.
- AI 생성 이미지나 저작권 위험 자료는 `주의 필요`로 분리한다.
- PPTX 평가는 시간 대비 분량, 청중에 맞는 용어, 핵심 메시지와 발표 목적의 부합을 필수 기준으로 둔다.
- GitHub 원격 저장소 후보는 `https://github.com/changwonjeon/skillathon-presentation-builder-skill`로 정했고, 로컬 `origin`은 해당 URL에 연결했다.
- 사용자가 저장소의 `SKILL.md`를 사용해 `Codex 초보자를 위한 소개자료` 10분 분량 예시 산출물을 만들라고 요청했다.
- 예시 발표는 Codex 초보자 대상이며, 공식 OpenAI 문서 기반으로 Codex의 역할, 사용 표면, GitHub 연결, 로컬 CLI, Skill 개념, 첫 실행 흐름을 설명한다.
- PPTX에는 외부 이미지나 비공식 로고를 넣지 않고, 저작권 위험을 낮추기 위해 편집 가능한 도형과 텍스트 중심으로 만든다.
- `presentation_outline.md`, `research_sources.md`, `speaker_script.md`, `presentation.pptx`, `review_notes.md`를 생성했다.
- PPTX는 8장, 10분 분량, `Noto Sans KR` 지정, 외부 미디어 없음, layout QA 오류 0개 기준으로 검증했다.
