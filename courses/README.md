# Course별 학습 기록

이 디렉터리는 Educative 학습을 사용자의 설명, 자작 그림, AI와의 문답 및 검증 과정으로 기록하는 공개 포트폴리오다. Educative 공식 교재의 복제본이 아니다.

## 구조

```text
courses/
  <course-slug>/
    README.md                      # 선택: Course 소개/학습 단원 링크
    <chapter-slug>/
      <topic-slug>/                # Chapter 자체가 단원이면 생략
        metadata.yaml
        study-record.md
        images/
          01-topic-description.png
        reviews/
          YYYY-MM-DD.md
        sessions/                  # 여러 세션으로 분할할 때만
          YYYY-MM-DD-01.md
```

- 실제 Course / Chapter / Topic 명칭을 사용하고 슬러그는 소문자 kebab-case로 정규화한다. 확인되지 않은 목차를 만들지 않는다.
- 한 단원에 통합 기록 하나를 기본으로 한다. 여러 세션은 고유 ID로 기록하고 통합 기록에서 세션 및 이미지 상대 경로를 연결한다. 기존 기록을 덮어쓰지 않는다.
- 복습 파일은 날짜별로 추가하고 같은 날짜에 여러 번 복습하면 순번을 붙인다.
- 첫 학습 종료 시 실제 파일을 생성한다. 빈 폴더나 가짜 학습 기록/평가/이미지는 미리 만들지 않는다.
- 공개 적합성 검사를 통과한 기술 설명, 학습 문답, 정정 및 자작 그림만 올린다. 개인정보·비공개 업무·인증 정보·교재 전문/이미지는 제외한다.
- 학습 기록은 GitHub, 완성된 기술 지식 문서는 Notion에서 관리한다.

양식: [study-record-template.md](../study-record-template.md), [metadata-template.yaml](../metadata-template.yaml).
