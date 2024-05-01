## CLI 활용

* 다양한 Git 전용 GUI 툴 존재.
* 사실상 모든 개발 환경(IDE, 코드에디터)에 git이 기본 포함돼 있다.
* 아무래도 CLI 툴은 오리지널. 개념을 익히기 가장 좋다.
 
## 버전 확인

```sh
$ git version
git version 2.39.3 (Apple Git-146)
```

## 난 누구인가 설정 (최초 1회)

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

```sh
$ git init
```

## 초기화 후 상태 확인

```sh
$ git status
```

## 빈 작업공간에 새 파일 추가

```sh
$ cat
```

## 새 파일 추가 후 다시 상태 확인

```sh
$ git status
```

## 인덱스(스테이지) 영역에 추가

```sh
$ git add
```

## 스테이지 된 상태 확인

```sh
$ git status
```

## 첫 커밋

```sh
$ git commit -m "뭘 왜 어떻게 바꾸었어요."
```

## 커밋 후 상태 확인


## 커밋 로그 확인

## 커밋 아이디

* 고유 SHA1값 (160bit, 20바이트, 16진수 표현 40글자)
* Git시스템 전반에 ID로 활용
* 앞 몇글자만 따서 쓰는 편(앞 8자리)

## 안전하게 커밋된 파일

## 파일 하나 더 추가해볼까?
















```sh
$ git version
```

```sh
$ git version
```

```sh
$ git version
```

