# CLAUDE.md — Codyssey 저장소 작업 규칙

## 프로젝트 개요
- 이 저장소는 Codyssey 과제를 **하나의 모노레포**로 관리한다.
- 과제마다 저장소를 새로 만들지 않는다.
- 주 사용 언어는 Java. 빌드 도구는 과제별로 독립적으로 둔다.

## 폴더 구조
```
codyssey/
├── CLAUDE.md
├── README.md
├── .gitignore
├── prep_course/                  # 연수과정
│   ├── week1/
│   │   ├── codyssey_1_1/
│   │   └── ...
│   └── week2/
│       ├── codyssey_2_1/
│       └── ...
├── main_course/                  # 본과정
│   ├── mission01_change_log_agent/
│   ├── mission02_ad_video/
│   └── ...
└── seminar/                      # 세미나
    └── seminar_c_social_content/
```

- 최상위는 과정 단위: 연수과정 `prep_course/`, 본과정 `main_course/`, 세미나 `seminar/`.
- 연수과정: `prep_course/week{N}/codyssey_{주차}_{번호}` (주차 → 세부 과제).
- 본과정: `main_course/mission{두 자리 번호}_{짧은 영어 주제}` (예: `mission04_xxx`).
- 세미나: `seminar/seminar_{영문 한 글자}_{짧은 영어 주제}` (예: `seminar_c_social_content`).
- `_common` 이 붙은 폴더는 통합 전 공통 저장소에 먼저 올렸던 결과물이다.
- 새 과제를 시작할 때 해당 상위 폴더가 없으면 먼저 만든다.
- 폴더 이름은 소문자, 숫자, 언더스코어만 사용한다. 공백·한글 금지.

## 과제 폴더 규칙
- 각 과제 폴더(`codyssey_N_M/`, `missionNN_*/`)는 **독립적으로 빌드·실행 가능**해야 한다.
- 각 과제 폴더에는 반드시 `README.md`를 둔다. 내용:
  - 과제 목표 (한두 줄)
  - 실행 방법
  - 구현한 핵심 내용
  - 막혔던 점 / 배운 점 (간단히)
- 다른 과제 폴더의 코드를 직접 참조(import)하지 않는다. 필요하면 복사한다.

## Git 브랜치 전략
- `main`: 항상 정상 동작하는 상태만 유지.
- 과제 단위로 브랜치를 만든다: 연수 `codyssey_{주차}_{번호}` (예: `codyssey_1_1`), 본과정 `mission{NN}` (예: `mission04`).
- 작업 완료 후 PR을 만들어 `main`에 머지한다 (squash merge 권장).
- 머지 후 작업 브랜치는 삭제한다.

## 커밋 메시지 규칙
형식: `type(scope): 설명`

- type: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
- scope: 과제 번호 (연수 예: `1_1`, 본과정 예: `m04`)
- 설명은 한 줄, 한국어 가능, 마침표 없음.

예시:
- `feat(1_1): 입력값 검증 로직 구현`
- `fix(1_2): 배열 인덱스 범위 오류 수정`
- `docs(1_1): README 실행 방법 추가`
- `chore: 루트 .gitignore 정리`

원칙:
- 커밋 하나는 하나의 논리적 변경만 담는다.
- 의미 없는 메시지("update", "수정", "asdf") 금지.
- 한 커밋에 여러 과제 폴더를 섞지 않는다.

## 개인 공통 규칙 (arthere-commit-push 스킬, 위 규칙과 함께 적용)
- 커밋, 푸시, PR 어디에도 AI 작업 흔적(`Co-Authored-By`, "Generated with" 등)을 남기지 않는다.
- 커밋 전에 작성자(`git config user.name` / `user.email`)를 확인하고, 다르면 사용자에게 알린다.
- 커밋마다 메시지 후보 5개를 제시하고, 사용자가 번호로 고르면 그대로 쓴다.
- 푸시는 사용자가 "푸시해줘"라고 할 때만 한다.
- 브랜치 이름과 커밋 형식은 이 문서의 규칙을 따른다 (스킬의 `feature/...`, `type: 내용` 형식은 ArtHere 전용).

## PR 양식
- 제목: `[codyssey_{주차}_{번호}] 한 줄 요약` (본과정은 `[mission{NN}] 한 줄 요약`)
- 본문은 `.github/pull_request_template.md`의 항목을 그대로 쓰고 내용을 채운다. 빈 항목을 남기지 않는다(없으면 "없음").
  - 작업 내용: 한 일을 3~5줄로.
  - 이유 / 접근 방식: 왜 이렇게 했는지.
  - 확인 방법: 실제로 확인한 항목만 `[x]`로 체크한다.
  - 참고: 알려진 한계, 리뷰어가 볼 점.
- AI 관련 문구나 "Generated with" 줄은 넣지 않는다.
- 머지는 사용자가 GitHub에서 직접 한다.

## .gitignore
루트에 하나만 두고 아래를 포함한다.
```
# Java / Build
*.class
build/
out/
target/
.gradle/

# IDE
.idea/
*.iml
.vscode/
.DS_Store

# 민감정보
.env
*.pem
application-local.*
```

## 작업 흐름 (Claude Code가 따를 순서)
1. 새 과제 요청이 오면 주차 폴더/과제 폴더 존재 여부를 확인하고, 없으면 생성한다.
2. `git checkout -b codyssey_{주차}_{번호}` 로 브랜치를 만든다.
3. 구현 → 논리 단위로 나눠 커밋한다 (위 커밋 규칙 준수).
4. 과제 폴더의 `README.md`를 작성/갱신한다.
5. 푸시: `git push -u origin codyssey_{주차}_{번호}`
6. PR은 아래 "PR 양식"대로 제목과 본문을 모두 채워서 올린다.
7. 사용자가 머지를 확인하면 `main`으로 돌아가 pull 하고 작업 브랜치를 삭제한다.

## 하지 말 것
- 사용자 확인 없이 `main`에 직접 푸시하지 않는다.
- `git push --force`, `git reset --hard` 같은 파괴적 명령은 사용자 승인 없이 실행하지 않는다.
- 존재하지 않는 API·라이브러리를 추측해서 쓰지 않는다. 확신이 없으면 먼저 물어본다.
- 빌드 산출물, IDE 설정, 비밀 값을 커밋하지 않는다.

## 응답 스타일
- 한국어로, 간결하게 답한다.
- 작업 완료 시 변경한 파일과 다음 할 일만 짧게 요약한다.
