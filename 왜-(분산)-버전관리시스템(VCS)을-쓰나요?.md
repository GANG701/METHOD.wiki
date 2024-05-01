## 소스코드의 특징

* 없어지면 안됩니다.
* 코드를 수시로 더하고 빼고 바꾸고
* 여럿이 (동시에) 작업
* 언제 누가 (어디서) 무엇을 어떻게 왜 바꿨는가?
* 어떻게 바꿨는가?

## 버전 관리 시스템이 하는 일

* 주로 (텍스트) 파일들을 누가 언제 어떻게 바꿨는지 기록해 보관하고 
* 기록한 내용을 쉽게 확인하고
* 특정 시간(버전)으로 되돌리거나
* 여럿이 함께 동시에 작업하고 공유하기 편리한 시스템

## 가장 간단한(?) 버전관리

* git-기초.PDF
* git-기초_최종본.PDF
* git-기초_진짜최종본.PDF
* git-기초_진짜진짜진짜진짜진짜마지막최종본.PDF

## VCS 중 왜 git?

* 가볍고 빠르고 효과적
* "분산" 버전 관리 시스템
* 사실상 산업 표준
* 거의 모든 작업을 로컬에서 (오프라인으로) 할 수 있음
* 강력한 브랜치 관리 기능

## "분산" 버전 관리 시스템

```mermaid
sequenceDiagram
    participant LocalA as 개발자A 로컬저장소
    participant GitHub as GitHub 리모트저장소
    participant LocalB as 개발자B 로컬저장소

    LocalA->>GitHub: git push
    GitHub->>LocalB: git pull
    LocalB->>GitHub: git push
    GitHub->>LocalA: git pull
```

* 각각의 저장소가 완전체

## "분산" 버전관리시스템의 가치

* 네트워크 오프라인 작업 OK
* 로컬에 빠르고 가볍게 작업
* 혼자만의 실험 브랜치 진행
* 다른 사람에게 공유하기 전에 커밋을 정리정돈

