# kr-lab-patent-spec

> 개인 작업물(실험 단계)입니다. 실제 명세서 작업에서 효과를 확인한 뒤 공개 여부를 정합니다.

대학·연구소 연구실에서 **변리사에게 넘기기 전 특허 명세서 초안(발명설명서)** 을 쓰고 검토하는 Agent Skill입니다. Claude Code, Codex 등 `SKILL.md`를 읽는 에이전트에서 쓸 수 있습니다.

변리사 실무용 스킬(청구항·출원 서류·HLZ)은 이미 공개되어 있습니다. 이 스킬은 그보다 앞 단계, 연구실 학생·연구원이 초안을 다듬고 지도교수 검토를 받는 과정을 다룹니다.

## 할 수 있는 일

| 작업 | 결과 |
|-|-|
| 선행문헌 검색과 **전문 대조** | 명세서의 선행문헌 서술을 문헌 전문과 비교해 확인/수정/틀림 판정, 구성요소별 공지 여부표, 추가 인용 문헌 |
| 논리 흐름 점검 | 문제 → 목적 → 구성 → 효과 → 차별점 1:1 대응표 |
| 지도교수 관점 피드백 | 필수/권장 지적, 내부 모순, 독립항 핵심 결합 후보 |
| 팩트 체크 | 용어·서지·수치 확인, 수치 재계산 |
| 표현 간결화 | 범위를 흐리는 표현·강조 부사 정리(원문/수정안/이유 표) |
| Word 수정본 | 원본은 그대로 두고 변경 추적 + 이유 메모가 달린 새 버전 |
| 버전 관리 | `v<큰>.<중간>.<작은>` 규칙과 변경 이력 |
| 특허 모드 윤문(선택) | [humanize-korean (im-not-ai)](https://github.com/epoko77-ai/im-not-ai)을 용어·범위를 해치지 않게 제한해서 사용 |

## 설치

`kr-lab-patent-spec/` 폴더 전체를 에이전트의 스킬 경로에 복사합니다.

- Claude Code: `~/.claude/skills/kr-lab-patent-spec/` 또는 프로젝트의 `.claude/skills/kr-lab-patent-spec/`
- Claude 웹앱: 폴더를 zip으로 묶어 스킬 업로드
- 연구실 고유 양식이 있으면 `references/style-guide.md`의 양식 부분을 바꿔 씁니다.

요청 예:
- "이 명세서 v1.9.0을 검토해서 피드백 문서와 원문 위치 메모를 만들어줘."
- "인용한 선행문헌을 전문으로 대조해줘. 초록만 본 건 따로 표시해줘."
- "용어를 바꾸고 v1.10.1로 저장해줘. 바꾼 곳은 변경 추적으로."

## 함께 쓰면 좋은 도구 (공개 저장소)

| 용도 | 도구 |
|-|-|
| 변리사 단계(청구항, 출원 서류, DOCX→HLZ, 블록도) | [lsj4232/KR_PATENT_SKILL](https://github.com/lsj4232/KR_PATENT_SKILL) |
| KIPRIS 검색 MCP | [nuri428/mcp_kipris](https://github.com/nuri428/mcp_kipris), [chrisryugj/korean-patent-mcp](https://github.com/chrisryugj/korean-patent-mcp) |
| EPO OPS 검색·전문 MCP | [navisbio/ops-patent-search-mcp](https://github.com/navisbio/ops-patent-search-mcp) |
| USPTO·Google Patents MCP | [riemannzeta/patent_mcp_server](https://github.com/riemannzeta/patent_mcp_server), [openpharma-org/patents-mcp](https://github.com/openpharma-org/patents-mcp) |
| 한국어 윤문 | [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) |

## 주의

- 작성 보조 도구입니다. 특허성·신규성·진보성 판단과 출원 서류 작성은 변리사가 합니다.
- **출원 전 발명 내용을 공개 저장소, 이슈, 예시 파일에 올리지 마세요.** 공개되면 신규성을 잃을 수 있습니다.
- 소속 기관의 직무발명 규정과 양식 사용 조건을 확인하세요.

## English

An agent skill for Korean university/institute labs that draft and review patent specifications before handing them to a patent attorney: full-text prior-art cross-checking, problem-purpose-means-effect consistency, advisor-style feedback, fact-checking, Word tracked-change revisions, semantic versioning of drafts, and an optional patent-safe mode for Korean prose polishing. Not legal advice.

## License

MIT © 2026 Chanwoo Jeong (정찬우)
