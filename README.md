# Educative Study

Educative 기반 기술 스터디 공통 지침 저장소. 사용자 주도의 설명, 심층 문답, 기술 검증, 시각화, Notion 지식 자산화를 위한 운영 프로토콜이다.

## 파일 구성

| 파일 | 역할 |
|---|---|
| [AGENTS.md](AGENTS.md) | Codex 및 기타 에이전트용 진입점·필수 규칙 |
| [study-protocol.md](study-protocol.md) | 학습 절차·범위·질문 예산·종료 조건 |
| [personas.md](personas.md) | 질문 및 검증 역할 |
| [evaluation-rubric.md](evaluation-rubric.md) | 이해도 및 종료 보고 기준 |
| [notion-template.md](notion-template.md) | 최종 기술 문서 및 다이어그램 작성 규칙 |
| [project-instructions.md](project-instructions.md) | ChatGPT 프로젝트에 적용할 공통 지침 |

## 사용 방법

### ChatGPT Web / Desktop

1. ChatGPT 설정 > 플러그인에서 GitHub가 연결되어 있고 이 저장소를 조회할 수 있는지 확인한다.
2. [project-instructions.md](project-instructions.md)의 구분선 아래 내용을 Educative 프로젝트 설정의 지침에 입력한다.
3. 단원별 신규 세션에서 아래 시작 문구를 사용한다. 세션 시작 시 GitHub main의 정책 파일 5개를 직접 조회하고 적용 버전을 표시한다.
4. 정책을 변경하면 다음 세션에서 최신 버전을 조회한다. 진행 중인 세션은 시작 시 적용한 버전을 유지한다.
5. GitHub 접근이 불가능한 경우 사용자가 승인한 사본만 대체 지침으로 사용한다. 프로젝트 파일의 자동 동기화는 지원되지 않으므로 별도의 파일 업로드는 필수가 아니다.

### Codex

레포를 로컬에 clone하고 Codex에서 해당 폴더를 연다. 루트 AGENTS.md와 참조 파일을 기준으로 단원별 세션을 시작한다. Notion 연결 및 이미지 업로드는 사용 환경의 권한과 지원 기능에 맞게 설정한다.

### 세션 시작 문구

```text
Educative 스터디를 시작하자.
Course:
Chapter:
Topic:
(목차 또는 자료 첨부)
공통 지침에 따라 학습 범위, 페르소나, 종료 조건부터 결정해줘.
```

## 운영

- 학습: 일반 Chat Thinking 모드를 기본으로 사용하고 복잡한 검증은 더 높은 추론 강도를 선택한다. Work는 필요 시 결과물 생성에 사용한다. 모델 가용성에 따라 조정한다.
- 그림: Excalidraw 등으로 직접 그려 이미지로 첨부한다.
- Notion: 최종 검증된 지식과 복습 정보를 저장한다.
- Git: 공통 지침만 버전 관리한다. 공개 저장소에 개인 학습 기록, 교재 전문, 자격 증명 등을 저장하지 않는다.

현재 버전: v1.0 (초기 운영안). 첫 2~3개 단원에 적용한 뒤 질문 예산 및 문서 템플릿을 사용자와 검토한다. Skill 패키지 및 자체 앱은 필요성이 확인될 때 추가한다.
