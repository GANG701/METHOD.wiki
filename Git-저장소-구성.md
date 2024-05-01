## 작업트리와 저장소

```mermaid
stateDiagram-v2
  state "작업 트리 Work Tree" as TREE
  state "Local Repository" as LOCAL
  state "Remote Repository" as REMOTE
  TREE --> Index : git add
  Index --> LOCAL : git commit
  LOCAL --> TREE : git reset
  LOCAL --> REMOTE : git push
  REMOTE --> LOCAL : git pull
```