# skillathon-presentation-builder-skill

## 문제 정의

발표 준비자는 발표 목적, 청중, 발표 시간, 핵심 메시지, 참고 자료를 한 번에 정리하기 어렵고, 특히 사진·영상 자료의 출처와 저작권 확인 결과를 나중에 다시 찾는 데 시간을 많이 쓴다. 이 Skill은 발표 초안 작성, 자료 출처 정리, PPTX 생성 위임, 발표 대본 작성, 결과 검증을 반복 가능한 절차로 만든다.

## 대상 사용자

Skillathon 제출물을 만들면서 실제 발표자료 제작 흐름도 재사용하고 싶은 비개발자, 기획자, 교육 운영자, 커뮤니티 발표자.

## 우선순위

1. Skillathon 제출 기준을 충족한다.
2. 실제 발표 준비에 다시 사용할 수 있는 절차를 남긴다.
3. 커스텀 PPTX 생성기를 구현하지 않고 Codex 기본 프레젠테이션/PPT 스킬을 활용한다.

## 입력

- 발표 주제.
- 발표 목적.
- 대상 청중과 청중 수준.
- 발표 시간 또는 목표 슬라이드 수.
- 핵심 메시지 또는 반드시 전달할 주장.
- 전달 톤.
- 사용자가 제공한 참고 자료, URL, 이미지·영상 후보.
- 포함하거나 제외해야 할 내용.

예시 주제는 `Codex 초보자를 위한 소개자료` 10분 발표다.

## 출력

- `presentation_outline.md`.
  - 슬라이드별 발표자료 초안.
  - 슬라이드 제목, 핵심 메시지, 본문 bullet, 시각화 아이디어, 사용할 자료 출처 포함.
- `research_sources.md` 또는 같은 역할의 자료 정리 파일.
  - 자료명 또는 설명, 출처 URL, 저작권 또는 라이선스 확인 결과 포함.
  - AI 생성 이미지나 저작권 위험 자료는 `주의 필요`로 분리.
- `presentation.pptx`.
  - `presentation_outline.md`를 기반으로 Codex 기본 프레젠테이션/PPT 스킬로 생성.
  - 한국어 PPTX 기본 폰트는 `Noto Sans KR`로 지정.
- `speaker_script.md`.
  - 슬라이드별 발표 대본.
  - 발표 목적, 청중 수준, 발표 시간, 전달 톤 반영.
- `review_notes.md`.
  - 시간 대비 분량, 청중 용어 수준, 핵심 메시지 적합성 검증 결과와 한계 정리.

## 3단계 워크플로우

1. 발표 초안 MD와 관련 자료를 정리한다.
   - 발표 목적, 청중, 발표 시간, 핵심 메시지를 정리한다.
   - 관련 외부 자료, 문헌, 사진, 영상 후보를 넓게 모은다.
   - 최소한 자료 설명, 출처 URL, 저작권 또는 라이선스 확인 결과를 한 묶음으로 관리한다.
   - 확인이 어렵거나 위험한 자료는 `주의 필요`로 분리한다.
   - `presentation_outline.md`를 작성한다.
2. PPTX와 발표 대본 MD를 만든다.
   - `presentation_outline.md`를 Codex 기본 프레젠테이션/PPT 스킬에 넘긴다.
   - 한국어 폰트는 `Noto Sans KR`로 고정한다.
   - `presentation.pptx`와 `speaker_script.md`를 만든다.
3. PPTX 적절성을 판단한다.
   - 슬라이드 분량이 발표 시간과 대본 분량에 비추어 적절한지 확인한다.
   - 청중 수준에 맞는 용어를 사용했는지 확인한다.
   - 핵심 메시지가 발표 주제와 목적에 부합하는지 확인한다.
   - 검증 결과와 한계를 `review_notes.md` 또는 README 검증 결과에 남긴다.

## 저장소 구조

```text
.
├── README.md
├── SKILL.md
├── checklist.md
├── context-notes.md
└── references/
    ├── evaluation-checklist.md
    ├── execution-prompt.md
    └── schema.md
```

## 실행 방법

1. `references/schema.md`에 맞춰 발표 브리프를 준비한다.
2. `references/execution-prompt.md`의 프롬프트를 Codex에 입력한다.
3. Codex가 1단계 산출물인 `presentation_outline.md`와 자료 정리 파일을 만든다.
4. Codex 기본 프레젠테이션/PPT 스킬로 `presentation.pptx`를 만든다.
5. `speaker_script.md`와 `review_notes.md`를 만들고 `references/evaluation-checklist.md`로 검증한다.

## 검증 결과

현재 문서 반영 검증은 다음 기준으로 수행했다.

- `rg`로 핵심 결정 사항과 남은 자리표시자를 확인했다.
- `rg -n "(sk-[A-Za-z0-9]{10,}|Bearer [A-Za-z0-9._-]+|ghp_[A-Za-z0-9_]+|xox[baprs]-|AIza[0-9A-Za-z_-]+)" README.md SKILL.md checklist.md context-notes.md references`로 대표적인 비밀값 패턴을 확인했고, 실제 값은 발견되지 않았다.
- `git diff --check`로 Markdown 공백 오류를 확인했고 통과했다.

예시 주제 `Codex 초보자를 위한 소개자료`의 실제 산출물을 생성했다.

- `presentation_outline.md`.
- `research_sources.md`.
- `presentation.pptx`.
- `speaker_script.md`.
- `review_notes.md`.

추가 검증 결과는 `review_notes.md`에 정리했다.

## 한계와 다음 확장 아이디어

- 이 Skill은 커스텀 PPTX 생성기를 직접 구현하지 않는다.
- 외부 로그인, 유료 리소스, 권한 승인 절차가 필요한 자료는 필수 범위에서 제외한다.
- 저작권 확인이 불가능한 이미지나 영상은 안전한 자료로 간주하지 않고 `주의 필요`로 둔다.
- 다음 확장으로 예시 산출물, PPTX 렌더 검증, 자료 라이선스 확인 템플릿을 추가할 수 있다.

## 제출 링크에 포함할 정보

- GitHub 저장소 URL: `https://github.com/changwonjeon/skillathon-presentation-builder-skill`
- README 경로: `README.md`
- SKILL 경로: `SKILL.md`
- 검증 체크리스트 경로: `references/evaluation-checklist.md`
- 실행 프롬프트 경로: `references/execution-prompt.md`
