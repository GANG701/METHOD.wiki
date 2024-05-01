## 작업 공간, 인덱스, 그리고 저장소

```mermaid
sequenceDiagram
    participant Working as 작업 디렉터리
    participant Index as 인덱스(스테이지)
    participant History as 저장소(히스토리)
   
    History->>Working: 프로젝트 복제 (clone)
    Working->>Index: 변경 내역 준비
    Index->>History: 커밋(commit) 기록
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