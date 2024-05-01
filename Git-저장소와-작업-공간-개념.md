## 작업 공간, 인덱스, 그리고 저장소

```mermaid
timeline
    title Git 작업 공간
    작업 디렉터리 : 파일 편집
               : 파일 추가
               : 파일 삭제
    인덱스(스테이지) : 커밋할 준비된 파일
    저장소(히스토리) : 커밋된 기록들
```

## 작업 공간, 로컬 저장소, 그리고 원격 저장소

```mermaid
stateDiagram-v2
  state "작업 디렉터리" as DIR
  state "Local Repository" as LOCAL
  state "Remote Repository" as REMOTE
  DIR --> Index : git add
  Index --> LOCAL : git commit
  LOCAL --> DIR : git reset
  LOCAL --> REMOTE : git push
  REMOTE --> LOCAL : git pull
```