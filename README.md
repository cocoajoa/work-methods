# Work Methods

AI와 협업할 때 반복되는 판단 및 작업 방법을 재사용 가능한 Agent Skills로 정리한 한국어 컬렉션입니다.

| Skill | 목적 |
|---|---|
| reader-first-writing | 독자와 문서 목적 중심 작성 |
| problem-framing | 목적과 해결책 분리, 문제 재정의 |
| information-design | 정보 관계에 맞는 구조 및 표현 선택 |
| evidence-driven-research | 원자료 검증과 근거 중심 종합 |
| critical-review | 독립적 판단 및 전제·구조·실효성 검토 |
| collaborative-design | 대화를 통한 요구사항 구체화 및 협업 설계 |

## 설치

각 Skill 디렉터리를 사용하는 에이전트의 Skill 검색 경로에 복사합니다. 예: Claude Code 프로젝트의 `.claude/skills/`, Codex 프로젝트의 `.agents/skills/`. 실제 지원 경로와 자동 발견 여부는 사용하는 버전의 문서를 확인하세요.

공통 판단 원칙은 `AGENTS.md`에 있습니다. Claude Code에서는 필요한 내용을 `CLAUDE.md`에 병합할 수 있습니다. 기존 프로젝트 지침을 덮어쓰지 마세요.

## 설계 원칙

개별 작업의 수정 범위, 승인 여부, 피드백 반영 요청은 해당 작업의 요구로 취급합니다. 독립적 판단은 공통 원칙으로, 반복 적용 가능한 방법은 Skill로 분리합니다. 질문의 개수보다 질문이 발견하는 판단 기준을 중시합니다.

## 선택적 연동

아래 Skill은 해당 작업에서 기존 전문 방법을 재사용하기 위한 선택적 도구다. 설치하지 않아도 기본 Skill은 사용할 수 있다.

| 외부 Skill | 활용하는 Skill | 용도 |
|---|---|---|
| [grill-me / grilling](https://github.com/mattpocock/skills) | collaborative-design | 설계 질문과 의사결정 탐색 |
| [mastery-of-mermaid](https://github.com/flatrick/agent-skills/tree/main/mastery-of-mermaid) | information-design | Mermaid 유형별 작성법, 예제, 문법 및 렌더링 검증 |

필요한 경우 별도로 설치한다.

```bash
npx skills add mattpocock/skills --skill grill-me
npx skills add flatrick/agent-skills --skill mastery-of-mermaid
```

## 검증 상태

Skill 파일 형식 및 구성은 검사했습니다. 실제 에이전트에서 호출 정확도나 성과 개선을 측정한 것은 아닙니다. `evals.md`는 이후 회귀 검증에 사용할 사례입니다. 원본 개인 대화 및 프로젝트 정보는 포함하지 않습니다.

