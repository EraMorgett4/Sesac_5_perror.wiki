# Git & GitHub 협업 규칙

이 문서는 프로젝트 협업을 위한 Git 및 GitHub 사용 규칙을 정리한 가이드입니다.  
모든 팀원이 공통된 방식으로 협업할 수 있도록 아래 규칙을 참고해 주세요.

---

## 📑 목차

1. [Pull Request 리뷰 규칙](https://github.com/EraMorgett4/Sesac_5_perror/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98(Convention)#1%EF%B8%8F%E2%83%A3-pull-request-%EB%A6%AC%EB%B7%B0-%EA%B7%9C%EC%B9%99)  
2. [GitHub Projects를 활용한 이슈 관리](https://github.com/EraMorgett4/Sesac_5_perror/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98(Convention)#2%EF%B8%8F%E2%83%A3-%EC%9D%B4%EC%8A%88-%EA%B4%80%EB%A6%AC--github-projects)  
3. [디렉토리 구조 예시](https://github.com/EraMorgett4/Sesac_5_perror/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98(Convention)#3%EF%B8%8F%E2%83%A3-%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EA%B5%AC%EC%A1%B0-%EC%98%88%EC%8B%9C)  
4. [커밋 메시지 작성 규칙](https://github.com/EraMorgett4/Sesac_5_perror/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98(Convention)#4%EF%B8%8F%E2%83%A3-%EC%BB%A4%EB%B0%8B-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%9E%91%EC%84%B1-%EA%B7%9C%EC%B9%99--%ED%83%9C%EA%B7%B8)  
5. [작업 로그 관리](https://github.com/EraMorgett4/Sesac_5_perror/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98(Convention)#5%EF%B8%8F%E2%83%A3-%EC%9E%91%EC%97%85-%EB%A1%9C%EA%B7%B8-%EA%B4%80%EB%A6%AC-logmd)  
6. [기타 협업 팁](https://github.com/EraMorgett4/Sesac_5_perror/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98(Convention)#6%EF%B8%8F%E2%83%A3-%EA%B8%B0%ED%83%80-%ED%98%91%EC%97%85-%ED%8C%81)

---

## 1️⃣ Pull Request 리뷰 규칙

- Pull Request(이하 PR)는 반드시 **2명 이상의 리뷰어 승인**을 받은 후 merge합니다.
- 이는 코드 품질을 유지하고, 팀원 간의 상호 검토 문화를 형성하기 위함입니다.

**PR 작성 시 유의사항**
- 기능 단위 또는 의미 있는 단위로 PR을 생성합니다.
- 관련 이슈가 있을 경우 PR 본문에 연결합니다. 
- 리뷰 요청 시 GitHub 또는 팀즈를 통해 팀원에게 공유합니다.

---

## 2️⃣ 이슈 관리 : GitHub Projects

**🔖 작업 방식**

- GitHub의 **Projects** 기능을 활용해 칸반(Kanban) 형식으로 작업을 시각화하고 관리합니다.
- 모든 작업은 **이슈(issue)** 단위로 생성하며, 우선 작업 등록 → 이슈 생성 → 보드에 연결하는 순서를 따릅니다.

**🛠 사용 규칙**

- `Roadmap` 탭에서 프로젝트 보드를 생성하고 관리합니다.
- `Backlog` 칼럼에 모든 해야 할 일을 등록합니다.
- 이슈 생성 시 다음 항목을 함께 입력합니다:
  - **Assignee**: 담당자 지정
  - **Labels**: 태그 분류 (예: bug, feature 등)
  - **Title**: 명확한 작업명
  - **Description**: 구체적인 작업 내용

> ⚠️ 팀즈 알림이 오더라도 반드시 GitHub에서 직접 이슈를 확인하고 처리해 주세요.

---

## 3️⃣ 디렉토리 구조 예시
```bash
/project-root
│
├── data/           # 원본 및 전처리 데이터
├── notebooks/      # 분석 및 실험용 Jupyter 노트북
├── src/            # Python 기능 모듈
├── docs/           # 문서 (계획서, 회의록, 발표자료 등)
├── outputs/        # 모델 결과물, 시각화 이미지 등
└── README.md       # 프로젝트 소개 문서
```

---

## 4️⃣ 커밋 메시지 작성 규칙 : 태그

커밋 메시지는 다음과 같은 형식을 따릅니다:
`[태그] 작업 요약: 세부 설명 (선택 사항)`


**🏷️ 태그 종류**

| 태그 | 설명 | 예시 |
|------|------|------|
| [Add] | 새로운 기능 추가 | [Add] 사용자 위치 기반 필터 기능 구현 |
| [Fix] | 버그 수정 | [Fix] 마커 중복 표시 버그 수정 |
| [Refactor] | 리팩토링 (동작 변화 없음) | [Refactor] 전처리 코드 함수화 |
| [Style] | 코드 스타일 수정 | [Style] 들여쓰기 및 변수명 정리 |
| [Docs] | 문서 작성/수정 | [Docs] README에 프로젝트 소개 추가 |
| [Test] | 테스트 코드 추가/수정 | [Test] 모델 테스트 케이스 추가 |
| [Chore] | 기타 설정/환경 관련 작업 | [Chore] requirements.txt 업데이트 |
| [Remove] | 불필요한 코드/파일 제거 | [Remove] 사용되지 않는 모듈 제거 |

---

### 🌿 브랜치 네이밍 규칙

```
prefix/이름/작업내용
```

| prefix      | 설명      | 예시                             |
| ----------- | --------- | -------------------------------- |
| `feature/`  | 기능 개발 | `feature/sunwoo/kmeans-analysis` |
| `fix/`      | 버그 수정 | `fix/sunwoo/missing-data`        |
| `docs/`     | 문서 관련 | `docs/sunwoo/readme-update`      |
| `refactor/` | 구조 개선 | `refactor/sunwoo/preprocessing`  |
| `test/`     | 테스트    | `test/sunwoo/model-eval`         |
| `chore/`    | 설정 작업 | `chore/sunwoo/env-setup`         |

> 모든 작업은 `develop` 브랜치에서 분기하여 Pull Request(PR)로 병합합니다.

---

## 5️⃣ 작업 로그 관리 (`log.md`)

- 프로젝트의 작업 흐름과 기여도 추적을 위해 `log.md` 파일을 운영합니다.
- 각 커밋 내용 또는 완료 작업을 기반으로 간단한 내역을 남깁니다.
- 작성 시 커밋 메시지, 작업자 이름, 날짜를 포함해 정리합니다.

예시: `[Add] 음성 안내 기능 추가 - 홍길동 (2025.06.24)`

---

## 6️⃣ 기타 협업 팁

- **작업 전에는 반드시 최신 브랜치를 pull**합니다.  
  → 충돌을 방지하고 항상 최신 코드를 기반으로 작업하기 위함입니다.

- **작업 단위는 작게 나누고 커밋은 자주** 합니다.  
  → 의미 있는 변경마다 커밋을 남기면 협업 시 변경 이력을 쉽게 추적할 수 있습니다.

- **회의록 및 문서 정리는 Notion → Wiki로 이전할 예정**입니다.  
  → 프로젝트 종료 시점에 문서 이관을 일괄적으로 진행합니다.

---

📬 문의나 제안 사항은 GitHub Issue 또는 회의 시간에 자유롭게 남겨 주세요.