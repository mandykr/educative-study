# Educative Study

Educative 기반 기술 스터디 공개 포트폴리오. 사용자 자신의 설명, 자작 그림, AI와의 문답, 기술 검증 및 오개념 정정 과정을 기록한다. Educative 공식 교재의 복제본이 아니다.

## 운영 구조

| 역할 | 책임 | 권장 실행 환경 |
|---|---|---|
| Study | 범위 합의, 설명, 심층 문답, 평가, GitHub 기록 저장 | Chat Thinking High |
| Publishing | GitHub 기록/그림 조회, 기술 재검증, Notion 발행, 상태 갱신 | Work / Astra |
| Review | 이전 기록 기반 복습, 날짜별 평가 기록 저장 | Chat |

GitHub는 운영 지침과 공개용 학습 과정의 정본, Notion은 완성된 기술 지식의 정본이다.

## 파일 구성

| 파일 | 역할 |
|---|---|
| [AGENTS.md](AGENTS.md) | 에이전트 진입점 및 필수 규칙 |
| [study-protocol.md](study-protocol.md) | 학습 절차, 범위, 질문 예산, 종료 및 기록 저장 |
| [personas.md](personas.md) | 대화 및 평가 역할 |
| [evaluation-rubric.md](evaluation-rubric.md) | 이해도 및 종료 보고 기준 |
| [study-record-template.md](study-record-template.md) | 실제 문답, 원본 그림 및 평가 기록 |
| [metadata-template.yaml](metadata-template.yaml) | 학습/기록/발행 상태 스키마 |
| [publishing-protocol.md](publishing-protocol.md) | GitHub 기록 → Notion 발행 절차 |
| [notion-template.md](notion-template.md) | 최종 기술 문서 작성 기준 |
| [project-instructions.md](project-instructions.md) | ChatGPT 프로젝트 진입점 설정 |
| [courses/](courses/) | Course / Chapter / Topic별 공개 학습 기록 |

## 저장소 구조

```text
courses/
  <course-slug>/
    <chapter-slug>/
      <topic-slug>/          # Chapter가 학습 단원 자체이면 생략
        metadata.yaml
        study-record.md
        images/
        reviews/
        sessions/           # 분할 세션이 있을 때만
```

단원별 실제 학습이 종료되면 기록과 원본 그림을 생성한다. 가짜 학습 기록은 만들지 않는다. [상세 경로 규칙](courses/README.md).

## ChatGPT Web / Desktop

1. GitHub 연결이 이 저장소를 읽고 쓸 수 있는지 확인한다.
2. [project-instructions.md](project-instructions.md)의 구분선 아래 내용을 Educative 프로젝트 설정에 등록한다.
3. 새 세션은 main의 최신 지침을 직접 조회하고 커밋을 고정한다. 진행 중인 세션은 시작 버전을 유지한다. 프로젝트 파일 자체가 자동 동기화되는 방식은 아니다.
4. Study 종료 시 생성된 GitHub 기록 경로/커밋을 Work / Astra에 전달한다. 실제 원본 그림 업로드·조회와 Notion 이미지 발행 지원은 사용하는 환경에서 검증한다.

## 실행 명령

### Study

```text
스터디 시작
Course:
Chapter:
Topic:
```

사용자 설명과 심층 문답 후 `스터디 종료`로 평가 및 GitHub 기록 저장을 수행한다.

### Publishing

```text
스터디 정리 시작
Course:
Chapter:
Topic:
(Study Agent가 반환한 기록 경로 및 커밋 SHA)
```

기록 커밋과 학습 당시 정책 SHA를 구분하고, Notion 발행과 GitHub 상태 갱신을 각각 검증한다. 실제로 확인하지 못한 항목은 명시한다.

### Review

```text
복습 시작
Course:
Chapter:
Topic:
```

기존 기록의 취약점을 재검증하고 날짜별 복습 기록을 보존한다.

### Codex

레포를 clone해 폴더를 열고 AGENTS.md와 참조 정책을 적용한다. GitHub/Notion 연결은 환경에 맞게 설정한다.

## 공개 정책

Public 포트폴리오에는 공개 적합한 자신의 기술 설명, 문답, 평가 및 자작 그림을 저장한다. 사내 비공개 정보, 개인정보, 인증 정보, 유료 교재 전문·이미지, 비공개 링크를 커밋하지 않는다. Notion 링크는 공개 승인을 받은 경우에만 metadata에 기록한다. 원본을 확보하지 못했거나 누락된 기록을 성공으로 표시하지 않는다.

현재 운영 버전: v1.1. Personas 및 Evaluation Rubric의 v1.0 정의는 변경 없이 사용한다.
