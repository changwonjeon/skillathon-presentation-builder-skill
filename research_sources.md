# Codex 초보자를 위한 소개자료 - 자료 정리

## 자료 사용 원칙

- 발표 본문은 OpenAI 공식 문서와 Help Center를 기준으로 작성한다.
- 외부 이미지, 영상, 비공식 로고, 캡처 이미지는 이번 PPTX에 직접 삽입하지 않는다.
- 시각화는 편집 가능한 도형, 흐름도, 체크리스트, 타임라인으로 구성한다.
- 저작권 또는 라이선스 확인이 어려운 자료는 `주의 필요`로 분리한다.

## 사용 자료

| 자료명 또는 설명 | 출처 URL | 자료 유형 | 저작권 또는 라이선스 확인 결과 | 사용 방식 | 위험도 |
| --- | --- | --- | --- | --- | --- |
| Codex with ChatGPT plan Help Center 문서 | https://help.openai.com/en/articles/11369540-codex-in-chatgpt | 공식 Help Center 문서 | OpenAI 공식 문서. 긴 원문 복사 없이 요약과 링크만 사용. | Codex 정의, 사용 가능한 표면, ChatGPT 계정 연결, GitHub 연결 설명에 사용. | 낮음 |
| Codex web 공식 문서 | https://developers.openai.com/codex/cloud | 공식 개발자 문서 | OpenAI 공식 문서. 긴 원문 복사 없이 요약과 링크만 사용. | Codex가 코드를 읽고 수정하고 실행할 수 있다는 설명, cloud task와 GitHub 연결 설명에 사용. | 낮음 |
| Codex CLI 공식 문서 | https://developers.openai.com/codex/cli | 공식 개발자 문서 | OpenAI 공식 문서. 긴 원문 복사 없이 요약과 링크만 사용. | 로컬 터미널에서 Codex를 실행하고 선택한 디렉터리에서 작업한다는 설명에 사용. | 낮음 |
| Agent Skills 공식 문서 | https://developers.openai.com/codex/skills | 공식 개발자 문서 | OpenAI 공식 문서. 긴 원문 복사 없이 요약과 링크만 사용. | Skill이 반복 가능한 워크플로우를 패키징하는 방식과 SKILL.md 역할 설명에 사용. | 낮음 |

## 주의 필요 자료

| 자료명 또는 설명 | 출처 URL | 사유 | 처리 |
| --- | --- | --- | --- |
| 비공식 Codex 로고, 블로그 캡처, 유튜브 썸네일 | 여러 웹 출처 | 저작권 또는 공식성 확인 필요. | 이번 PPTX에는 삽입하지 않음. 필요하면 사용자가 직접 라이선스를 확인한 뒤 추가. |
| AI 생성 이미지 | 해당 없음 | Skill guardrail에 따라 AI 생성 이미지 여부를 명시해야 함. | 이번 PPTX에는 사용하지 않음. |

## 발표에 반영한 핵심 사실

- Codex는 코드를 작성, 검토, 배포하는 일을 돕는 OpenAI의 코딩 에이전트다.
- Codex는 ChatGPT 계정으로 사용할 수 있고, Codex app, CLI, IDE extension, web 같은 표면에서 접근할 수 있다.
- Codex web은 GitHub 계정 연결을 통해 저장소 작업과 PR 생성을 돕는다.
- Codex CLI는 로컬 터미널에서 실행되며, 선택한 디렉터리에서 파일을 읽고 바꾸고 명령을 실행할 수 있다.
- Skill은 Codex가 특정 업무 절차를 안정적으로 따르도록 하는 재사용 가능한 지침, 참고자료, 선택적 스크립트 묶음이다.
