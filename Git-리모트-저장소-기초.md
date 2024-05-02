## 리모트 저장소

* 저장소 히스토리가 원격 어딘가에 존재
* GitHub, GitLab, BitBucket 등 서비스 이용.
* 사실상 Microsoft의 GitHub가 원조이자 산업 표준

## 리모트저장소 관련 기본 명령어

```mermaid
sequenceDiagram
    participant Local as 로컬저장소
    participant GitHub as GitHub 리모트저장소

    Local->>GitHub: git clone - 최초로 저장소 내려받기
    GitHub->>Local: git pull - 리모트 저장소에 최신 내역을 내 로컬 저장소에 가져와서 반영하기
    Local->>GitHub: git push - 내 로컬 저장소에 업데이트된 내역을 리모트 저장소에 보내기
```

## 작업 공간, 로컬 저장소, 그리고 리모트 저장소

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

## 개발자ABC, 리모트 저장소

```mermaid
sequenceDiagram
    participant LocalA as 개발자A 로컬저장소
    participant GitHub as GitHub 리모트저장소
    participant LocalB as 개발자B 로컬저장소
    participant LocalC as 개발자C 로컬저장소

    LocalA->>GitHub: git push
    GitHub->>LocalC: git pull
    GitHub->>LocalB: git pull
    LocalB->>GitHub: git push
    GitHub->>LocalA: git pull
    LocalC-->>GitHub: git push
```

* 보통은 리모트 저장소가 **공동 작업의 기준점** 역할
* 리모트 저장소에 업데이트 된 소스를 기준으로 자동화 테스트, 빌드, 배포 등의 작업을 자동으로 연결해 놓는 편.
* 그럼 누군가 저장소에 push하면, 자동으로 빌드, 테스트, 배포가 상시 진행된다.
