# 입력 스키마

## 발표 브리프

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `topic` | string | 예 | 발표 주제. |
| `purpose` | string | 예 | 발표 목적. |
| `audience` | string | 예 | 대상 청중. |
| `audience_level` | string | 예 | 청중의 지식 수준. |
| `duration_minutes` | number | 예 | 발표 시간. |
| `key_message` | string | 예 | 반드시 전달할 핵심 메시지. |
| `tone` | string | 아니오 | 전달 톤. 예시는 친근함, 교육적, 설득형. |
| `must_include` | array | 아니오 | 반드시 포함해야 할 내용. |
| `must_avoid` | array | 아니오 | 제외해야 할 내용. |
| `reference_materials` | array | 아니오 | 사용자가 제공한 참고 자료 목록. |

## 참고 자료 항목

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `title` | string | 예 | 자료명 또는 간단한 설명. |
| `source_url` | string | 예 | 출처 URL. |
| `material_type` | string | 예 | 문서, 웹페이지, 이미지, 영상, 논문, 보고서 등. |
| `copyright_or_license` | string | 예 | 저작권 또는 라이선스 확인 결과. 확인이 어려우면 `확인 필요`. |
| `usage_note` | string | 아니오 | 발표에서 사용할 방식 또는 주의 사항. |
| `risk_level` | string | 아니오 | `낮음`, `확인 필요`, `주의 필요` 중 하나. |

## 예시 입력

```yaml
topic: "비개발자를 위한 Codex 튜토리얼-10분 마스터"
purpose: "비개발자가 Codex로 문서 정리와 반복 업무 자동화를 시작할 수 있게 돕는다."
audience: "Codex를 처음 접하는 비개발자"
audience_level: "입문"
duration_minutes: 10
key_message: "Codex는 개발자만을 위한 도구가 아니라, 반복 업무를 절차화하고 검증하는 협업 도구다."
tone: "친근하고 실용적"
must_include:
  - "Skill 개념"
  - "반복 가능한 절차"
  - "검증 체크리스트"
must_avoid:
  - "복잡한 API 구현 설명"
  - "인증 토큰 또는 비밀값 예시"
reference_materials:
  - title: "Codex Skillathon 제출 가이드"
    source_url: "사용자가 제공한 Skillathon 가이드"
    material_type: "가이드"
    copyright_or_license: "사용자 제공 참고자료"
    usage_note: "제출 구조와 검증 기준에 반영"
    risk_level: "낮음"
```
