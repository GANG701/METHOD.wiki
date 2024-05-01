## CLI 활용

* 다양한 Git 전용 GUI 툴 존재.
* 사실상 모든 개발 환경(IDE, 코드에디터)에 git이 기본 포함돼 있다.
* 아무래도 CLI 툴이 오리지널이고, 개념을 익히기 가장 좋다.
 
## 버전 확인

```sh
$ git version
git version 2.39.3 (Apple Git-146)
```

## 난 누구인가? 설정

```sh
$ git config --global user.name "Daehyun Kim"
$ git config --global user.email 이메일@주소
```

* `--global`: 로그온 계정 전체 설정
* `--local`: 현재 저장소 지역 설정

## 실습 디렉터리 준비

```sh
$ mkdir hello-git
$ cd hello-git
```

## Git 저장소 초기화

```plain
$ git init
Initialized empty Git repository in /Users/dhk/hello-git
```

## 초기화 후 상태 확인

```sh
$ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

> 현재 브랜치는 main이며, 커밋 내역도 없고, 변경 내역도 없습니다.

## 빈 작업 공간에 새 파일 추가

```html
$ cat > index.html
<html>
<body>
<h1>Hello Git</h1>
</body>
</html>
^D
```

## 새 파일 추가 후 다시 상태 확인

```plain
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	index.html

nothing added to commit but untracked files present (use "git add" to track)
```

> git이 아직 모르는 index.html이 있다고 알려줍니다.

```mermaid
sequenceDiagram
    participant Working as 작업 디렉터리
    participant Index as 인덱스(스테이지)
    participant History as 저장소(히스토리)
   
    Working->>Working: index.html 새로 작성
```

## 인덱스(스테이지) 영역에 추가

```sh
$ git add index.html
```

> 조용히 스테이지 영역에 들어갑니다.

## 스테이지 된 상태 확인

```plain
$ git status
git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	new file:   index.html

```

```mermaid
sequenceDiagram
    participant Working as 작업 디렉터리
    participant Index as 인덱스(스테이지)
    participant History as 저장소(히스토리)

    Working->>Working: index.html 새로 작성   
    Working->>Index: git add index.html
```

> 새 파일 index.html이 커밋될 준비가 되었습니다.

## 첫 커밋

```plain
$ git commit -m "인덱스 페이지 추가"
[main 0621585] 인덱스 페이지 추가
 1 file changed, 5 insertions(+)
 create mode 100644 index.html
```

* 한 파일이 바뀌었고, 5줄이 추가됐습니다.

```mermaid
sequenceDiagram
    participant Working as 작업 디렉터리
    participant Index as 인덱스(스테이지)
    participant History as 저장소(히스토리)
 
    Working->>Working: index.html 새로 작성
    Working->>Index: git add index.html 
    Index->>History: git commit -m "인덱스 페이지 추가"
```

## 커밋 후 상태 확인

```plain
$ git status
On branch main
nothing to commit, working tree clean
```

> 커밋이 완료됐기에, 현재 작업 디렉터리와 히스토리 영역이 깨끗하게(clean) 일치합니다. 
> git이 모르는 변경 내역이 없습니다.

## 커밋 로그 확인

```plain
$ git log
commit 0621585ec18b50b991d18a2c578dddb63d4dde84 (HEAD -> main)
Author: 성명 <이메일@주소>
Date:   Wed May 1 16:11:37 2024 +0900

    인덱스 페이지 추가
```

> 언제 누가 뭐라고 적으며 커밋(commit)했는지 보입니다.

## 커밋 아이디

* 고유 SHA1값 (160bit, 20바이트, 16진수 표현 40글자)
* Git시스템 전반에 ID로 활용
* 0621585ec18b50b991d18a2c578dddb63d4dde84
* 앞 몇 글자만 따서 쓰는 편(앞 6~8자리쯤) -> 0621585

## main.css 파일 하나 더 추가

```sh
$ cat > main.css
```

```css
h1 {
  background-color: black;
  color: white;
}
^D
```

## index.html에 main.css 추가

```html
$ cat > index.html

<html>
<head>
  <link rel="stylesheet" type="text/css" href="main.css">
</head>
<body>
<h1>Hello Git</h1>
</body>
</html>
^D
```

## 현재 작업 디렉터리의 상태는?

```plain
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	main.css

no changes added to commit (use "git add" and/or "git commit -a")
```

```mermaid
sequenceDiagram
    participant Working as 작업 디렉터리
    participant Index as 인덱스(스테이지)
    participant History as 저장소(히스토리)
 
    Working->>Working: index.html변경됨 modified
    Working->>Working: main.css 새로 생김
```

> git이 index.html 변경 내역은 감지했지만, 아직 스테이지 영역에 들어가지는 않았습니다. 
> main.css 파일이 생겼지만, git은 이를 어찌할 줄 모르는 상태입니다.


## 현재 작업 디렉터리가 달라진 점

```sh
$ git diff
diff --git a/index.html b/index.html
index b7c1897..840984d 100644
```
```diff
--- a/index.html
+++ b/index.html
@@ -1,4 +1,7 @@
 <html>
+<head>
+  <link rel="stylesheet" type="text/css" href="main.css">
+</head>
 <body>
 <h1>Hello Git</h1>
 </body>
```

> 어떤 파일이 라인 단위로 어떻게 바뀌었는지 알 수 있습니다.

## 변경분 스테이징!

```sh
$ git add index.html main.css
```

> 조용히 index.html의 변경분과, 새로운 main.css 파일이 스테이징 영역에 들어갑니다.

## 현재 상태는?

```plain
git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   index.html
	new file:   main.css
```

```mermaid
sequenceDiagram
    participant Working as 작업 디렉터리
    participant Index as 인덱스(스테이지)
    participant History as 저장소(히스토리)

    Working->>Working: index.html변경됨 modified
    Working->>Working: main.css 새로 생김
    Working->>Index: git add index.html (modified)
    Working->>Index: git add main.css (new file)
```

> index.html은 변경됐고, main.css는 새로운 파일입니다.

## 두번째 커밋

```plain
$ git commit -m "스타일시트 추가"
[main 756741f] 스타일시트 추가
 2 files changed, 7 insertions(+)
 create mode 100644 main.css 
```

> 이번 커밋에는 파일 2개가 바뀌었고, 7줄이 추가됐습니다.


```mermaid
sequenceDiagram
    participant Working as 작업 디렉터리
    participant Index as 인덱스(스테이지)
    participant History as 저장소(히스토리)
 
    Working->>Working: index.html변경됨 modified
    Working->>Working: main.css 새로 생김
    Working->>Index: git add index.html (modified)
    Working->>Index: git add main.css (new file)
    Index->>History: git commit -m "스타일시트 추가" 
```

