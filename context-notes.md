# Skillathon Context Notes

## 2026-05-16

- 사용자가 제공한 Skillathon 가이드를 기준으로 제출 저장소 준비를 시작했다.
- 제출 방식은 GitHub 저장소 링크 제출을 전제로 한다.
- 필수 제출물은 `README.md`, `SKILL.md`, `references/*.md`, 공개 가능한 입력 예시와 결과물이다.
- 현재 저장소는 빈 Git 저장소이므로, 먼저 제출용 문서 골격과 작업 체크리스트를 만든다.
- 사용자는 `skillathon-presentation-builder-skill` 저장소를 만들고 싶어 한다. 이 Skill은 발표 목적, 청중, 핵심 메시지, 참고 자료를 입력받아 발표 초안, PPTX, 발표 대본을 생성하는 흐름이다.
- 사용자는 `mock-data/`가 필요 없다고 판단했다. 이후 제출물은 발표 브리프 입력 예시, 참고자료 정리 문서, 예시 결과물 중심으로 구성한다.
- 실제 API key, token, webhook URL, 개인정보, 회사 내부 데이터는 저장소에 직접 넣지 않는다. 필요한 경우 환경 변수명만 문서화한다.
