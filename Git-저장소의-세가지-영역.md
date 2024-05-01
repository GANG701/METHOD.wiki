## 작업 공간 

* Working Tree, Working Directory
* 평소 개발하는 소스코드가 위치한 프로젝트 루트 디렉터리

```sh
➜ tree
.
├── README.md
├── index.html
└── main.css

1 directory, 3 files
```

### 인덱스와 히스토리는..

* 작업 디렉터리 내에 `.git` 디렉터리 안에 잘 관리 보관됨.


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

## 커밋 이력이 남는 과정

```mermaid
graph LR
    subgraph Worktree
        wt[작업 디렉터리]
    end

    subgraph Stage
        st[인덱스(스테이지)]
    end

    subgraph 저장소(히스토리)
        c1[커밋 1]
        c2[커밋 2]
        c3[커밋 3]
        c1 --> c2 --> c3
    end

    wt --추적할 파일--> st
    st --커밋--> c3
```
