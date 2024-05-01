## CLI 활용

* 다양한 Git 전용 GUI 툴 존재.
* 사실상 모든 개발 환경(IDE, 코드에디터)에 git이 기본 포함돼 있다.
* 아무래도 CLI 툴이 오리지널이고, 개념을 익히기 가장 좋다.
 
## 버전 확인

```sh
➜ git version
git version 2.39.3 (Apple Git-146)
```

## 난 누구인가? 설정

```sh
➜ git config --global user.name "Daehyun Kim"
➜ git config --global user.email 이메일@주소
```

* `--global`: 로그온 계정 전체 설정
* `--local`: 현재 저장소 지역 설정

## 실습 디렉터리 준비

```sh
➜ mkdir hello-git
➜ cd hello-git
```

## Git 저장소 초기화

```plain
➜ git init
Initialized empty Git repository in /Users/dhk/hello-git
```

## 초기화 후 상태 확인

```sh
➜ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

> 현재 브랜치는 main이며, 커밋 내역도 없고, 변경 내역도 없습니다.

## 빈 작업 공간에 새 파일 추가

```html
➜ cat > index.html
<html>
<body>
<h1>Hello Git</h1>
</body>
</html>
^D
```

## 새 파일 추가 후 다시 상태 확인

```plain
➜ git status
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
   
    Working->>Working: index.html 새로 작성 (미추적)
```

## 인덱스(스테이지) 영역에 추가

```sh
➜ git add index.html
```

> 조용히 스테이지 영역에 들어갑니다.

## 스테이지 된 상태 확인

```plain
➜ git status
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
➜ git commit -m "인덱스 페이지 추가"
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
➜ git status
On branch main
nothing to commit, working tree clean
```

> 커밋이 완료됐기에, 현재 작업 디렉터리와 히스토리 영역이 깨끗하게(clean) 일치합니다. 
> git이 모르는 변경 내역이 없습니다.

## 커밋 로그 확인

```plain
➜ git log
commit 0621585ec18b50b991d18a2c578dddb63d4dde84 (HEAD -> main)
Author: Daehyun Kim <이메일@주소>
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

```css
➜ cat > main.css
h1 {
  background-color: black;
  color: white;
}
^D
```

## index.html에 main.css 추가

```html
➜ cat > index.html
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
➜ git status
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
    Working->>Working: main.css 새로 생김 (untracked)
```

> git이 index.html 변경 내역은 감지했지만, 아직 스테이지 영역에 들어가지는 않았습니다. 
> main.css 파일이 생겼지만, git은 이를 어찌할 줄 모르는 상태입니다.


## 현재 작업 디렉터리가 달라진 점

```sh
➜ git diff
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

## 변경분 스테이지에 올리기!

```sh
➜ git add index.html main.css
```

> 조용히 index.html의 변경분과, 새로운 main.css 파일이 스테이징 영역에 들어갑니다.

## 현재 상태는?

```plain
➜ git status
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
➜ git commit -m "스타일시트 추가"
[main 756741f] 스타일시트 추가
 2 files changed, 7 insertions(+)
 create mode 100644 main.css 
```

> 이번 커밋에는 파일 2개가 바뀌었고, 7줄이 추가됐습니다. 
> main.css는 새로 생성됐군요.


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

> 무대에 올라간 변경분이 한꺼번에 사진(커밋) 찍힙니다.

## 변경 이력을 봅시다

```plain
➜ git log
commit 756741f76d18d1e1ae7836072341d079e09dabf5 (HEAD -> main)
Author: Daehyun Kim <hatemogi@gmail.com>
Date:   Wed May 1 16:38:17 2024 +0900

    스타일시트 추가

commit 0621585ec18b50b991d18a2c578dddb63d4dde84
Author: Daehyun Kim <hatemogi@gmail.com>
Date:   Wed May 1 16:11:37 2024 +0900

    인덱스 페이지 추가
```

> 커밋 이력 두 건이 있으며, 둘 다 Daehyun Kim이 작업했고, 각각 언제 남겼는지 메시지와 함께 기록이 남아있습니다.

### 커밋 그래프

```mermaid
gitGraph
   commit id: "0621585"
   commit id: "593459e" type: HIGHLIGHT tag: "HEAD"
```

## 현재 확정 최종본과 직전 커밋본 비교

```plain
➜ git diff HEAD^..HEAD
```

```diff
diff --git a/index.html b/index.html
index b7c1897..840984d 100644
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
diff --git a/main.css b/main.css
new file mode 100644
index 0000000..3c27d62
--- /dev/null
+++ b/main.css
@@ -0,0 +1,4 @@
+h1 {
+  background-color: black;
+  color: white;
+}
```

## 태그를 달아봅니다

```plain
➜ git tag v1.0
```

> 조용히 v1.0 태그가 남습니다.

## 커밋 이력

```plain
➜ git log --oneline
756741f (HEAD -> main, tag: v1.0) 스타일시트 추가
0621585 인덱스 페이지 추가
```

> main의 현재 커밋(756741f)에 v1.0 태그가 덧붙어있습니다. 

```mermaid
gitGraph
   commit id: "0621585"
   commit id: "593459e" type: HIGHLIGHT tag: "HEAD v1.0"
```

## 특정 커밋 버전으로 되돌리기

```plain
➜ git reset --hard HEAD^
HEAD is now at 0621585 인덱스 페이지 추가
```

> 현재 브랜치의 HEAD를 특정 커밋으로 이동시킵니다.
> 이 경우 HEAD^. 즉 HEAD 직전 커밋으로 이동시키면서 
> --hard옵션으로 작업디렉터리 내용도 바꾸어달라고 요청했습니다.

```mermaid
gitGraph
   commit id: "0621585" type: HIGHLIGHT tag: "HEAD"
   commit id: "593459e" tag: "v1.0"
```

## 현재 저장소 상태 확인

```plain
➜ git log --oneline
0621585 (HEAD -> main) 인덱스 페이지 추가
```

> 어? main.css작업 내역이 사라졌습니다.

## 걱정 말고 되살려 봅니다

```plain
➜ git reset --hard v1.0
HEAD is now at 756741f 스타일시트 추가
```

```mermaid
gitGraph
   commit id: "0621585"
   commit id: "593459e" type: HIGHLIGHT tag: "HEAD v1.0"
```


```plain
➜ git log --oneline
756741f (HEAD -> main, tag: v1.0) 스타일시트 추가
0621585 인덱스 페이지 추가
```

> 깔끔히 되살아 납니다!

## One more thing...

* https://hatemogi.github.io/git-intro-2024/

# 실습한 명령어 요약

| 명령어 | 하는일 |
| --- | --- |
| git init | 로컬 저장소 초기화 |
| git add | 특정 파일 인덱스 영역에 추가 |
| git commit | 인덱스 영역에 있는 변경분 확정(커밋)  |
| git status | 현재 작업공간, 인덱스, 히스토리 상태 개요  |
| git diff | 작업공간과 히스토리의 차이점, 스테이지와 차이점, 커밋간 차이점 등 확인  |
| git log | 커밋 이력 조회  |
| git tag | 특정 커밋에 태그 달기 |
| git reset | HEAD이동. 특정 커밋으로 이동 가능 |

