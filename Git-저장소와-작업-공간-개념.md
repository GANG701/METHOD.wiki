## 작업 공간, 인덱스, 그리고 저장소

```mermaid
journey
    title Git 작업 공간
    section 작업 디렉터리
      파일편집:1:개발자
      파일추가:1:개발자
      파일삭제:1:개발자
    section 인덱스(스테이지)
      커밋할 파일:1:개발자 
    section 저장소
      커밋단위로 기록과 함께:1:git
      브랜치 관리:1:git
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