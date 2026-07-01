# 📚 Git & HTML 학습 정리

> **학습일:** 2026.07.01(수)
>
> **과목:** Git & GitHub / HTML

---

# 📌 오늘 학습 목표

오늘은 GitHub를 활용한 협업 방법과 HTML 문서의 기본 구조를 학습하였다.

Git에서는 원격 저장소를 이용하여 브랜치를 생성하고, Push, Pull, Pull Request를 통해 협업하는 과정을 실습하였다.

HTML에서는 웹 페이지를 구성하는 기본 구조와 주요 태그의 역할을 학습하였다.

---

# Git & GitHub

## Git이란?

Git은 프로젝트의 변경 이력을 관리하는 **분산 버전 관리 시스템(Version Control System)** 이다.

프로젝트를 개발하면서 이전 버전으로 되돌아갈 수 있으며, 여러 사람이 동시에 같은 프로젝트를 수정하더라도 변경 사항을 효율적으로 관리할 수 있다.

### Git의 장점

- 변경 이력 관리
- 이전 버전 복구 가능
- 협업에 적합
- Branch를 통한 독립적인 개발 가능

---

## GitHub란?

GitHub는 Git 저장소를 온라인에서 관리하는 서비스이다.

GitHub를 이용하면

- 프로젝트 저장
- 팀 협업
- 코드 공유
- Pull Request를 통한 코드 리뷰

등을 수행할 수 있다.

---

# Repository

Repository는 프로젝트 파일과 Git의 모든 변경 이력을 저장하는 공간이다.

Repository는 두 종류가 있다.

### Local Repository

내 컴퓨터에 저장되는 저장소

### Remote Repository

GitHub와 같은 인터넷 저장소

---

## Repository 생성 과정

1. GitHub 로그인
2. New Repository 선택
3. 저장소 이름 입력
4. Public 선택
5. Create Repository

생성 후 Git 명령어를 이용하여 원격 저장소와 연결하였다.

---

# git push

git push는

로컬 저장소의 커밋을 GitHub로 업로드하는 명령어이다.

```bash
git push origin main
```

### 실행 과정

```
파일 수정

↓

git add

↓

git commit

↓

git push

↓

GitHub Repository
```

### 사용 목적

- 백업
- 협업
- 프로젝트 공유

---

# git pull

git pull은

GitHub에 있는 최신 변경 내용을 내 컴퓨터로 가져오는 명령어이다.

```bash
git pull origin main
```

### 사용 목적

- 다른 사람이 수정한 코드 반영
- 최신 프로젝트 유지
- Merge 이후 내용 동기화

---

# Clone

Clone은

GitHub Repository를 내 컴퓨터로 복사하는 기능이다.

```bash
git clone 저장소주소
```

Clone을 수행하면 GitHub Repository와 연결된 상태로 프로젝트를 내려받게 된다.

---

# Fork

Fork는

다른 사람의 Repository를 내 GitHub 계정으로 복사하는 기능이다.

원본 Repository에는 영향을 주지 않으며,

오픈소스 프로젝트에 기여할 때 많이 사용된다.

---

# Clone과 Fork 비교

| Clone | Fork |
|--------|------|
| 내 컴퓨터로 복사 | 내 GitHub 계정으로 복사 |
| 원본 저장소와 연결 | 독립적인 저장소 |
| 협업 프로젝트 | 오픈소스 기여 |

---

# Branch

Branch는

기존 프로젝트와 독립적으로 작업할 수 있는 기능이다.

하나의 프로젝트에서 여러 사람이 동시에 개발할 수 있도록 도와준다.

이번 실습에서는

- main
- left
- right
- docs

브랜치를 생성하였다.

각 브랜치에서 main.py를 서로 다르게 수정하여

브랜치마다 독립적인 작업 공간이라는 것을 확인하였다.

---

# Commit

Commit은

현재 작업 내용을 하나의 버전으로 저장하는 작업이다.

```bash
git commit -m "메시지"
```

Commit Message는

무엇을 수정했는지 간단하게 작성하는 것이 좋다.

예시

```text
Add README

Fix main.py

Update README
```

---

# Pull Request(PR)

Pull Request는

"내 브랜치의 변경 사항을 main 브랜치에 반영해주세요."

라고 요청하는 기능이다.

PR를 이용하면

- 코드 리뷰
- 협업
- 변경 내용 확인

등을 수행할 수 있다.

이번 실습에서는

docs 브랜치를 생성한 후

README를 수정하고

GitHub에서 Pull Request를 생성하였다.

---

# Merge

Merge는

다른 브랜치의 작업 내용을 현재 브랜치에 합치는 과정이다.

이번 실습에서는

```
main

↓

docs 생성

↓

README 수정

↓

commit

↓

push

↓

Pull Request 생성

↓

Merge Pull Request

↓

git pull
```

순서대로 진행하였다.

Merge 이후 git log를 통해 Merge Commit이 생성되는 것도 확인하였다.

---

# git log

git log는

Repository의 Commit 이력을 확인하는 명령어이다.

```bash
git log --oneline
```

이번 실습에서는

Merge 이후

```
Merge pull request
```

Commit이 생성되는 것을 확인하였다.

---

# HTML

## HTML이란?

HTML(HyperText Markup Language)은

웹 페이지의 구조를 만드는 마크업 언어이다.

웹 브라우저는 HTML을 읽어 화면에 웹 페이지를 출력한다.

---

# HTML 기본 구조

```html
<!DOCTYPE html>
<html>

<head>

</head>

<body>

</body>

</html>
```

HTML 문서는 항상 위와 같은 기본 구조를 가진다.

---

# 각 태그의 역할

## <!DOCTYPE html>

HTML5 문서임을 선언한다.

---

## html

HTML 문서 전체를 감싸는 태그이다.

---

## head

웹 페이지에는 보이지 않는 정보를 저장한다.

예시

- title
- meta
- css
- javascript

---

## title

브라우저 탭에 표시되는 제목이다.

---

## body

실제 사용자에게 보여지는 내용을 작성한다.

예시

- 제목
- 이미지
- 버튼
- 링크
- 문단

---

# HTML 태그 예시

```html
<h1>Hello HTML</h1>

<p>반갑습니다.</p>

<a href="https://github.com">
GitHub
</a>
```

---

# 오늘 학습하면서 느낀 점

오늘은 GitHub를 활용하여

Branch 생성부터 Push, Pull, Pull Request, Merge까지 협업 과정을 직접 실습하였다.

특히 docs 브랜치를 생성하여 README를 수정하고 GitHub에서 Pull Request를 생성한 뒤 Merge를 진행하면서 실제 협업 과정이 어떻게 이루어지는지 이해할 수 있었다.

또한 HTML의 기본 구조와 각 태그의 역할을 학습하면서 앞으로 CSS와 JavaScript를 함께 배우면 웹 페이지를 더욱 다양하게 구성할 수 있다는 점을 알게 되었다.

앞으로는 Git을 활용하여 프로젝트를 체계적으로 관리하고, HTML을 기반으로 다양한 웹 페이지를 직접 만들어 보고 싶다.