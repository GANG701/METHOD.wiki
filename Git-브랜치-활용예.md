## develop 브랜치

```mermaid
gitGraph
       commit id: "67be768"
       commit id: "4e69de0" tag: "v1.0"
       branch develop
       commit id: "90f17d3"
       commit id: "e874fcb"
       commit id: "aed901d"
       checkout main
       commit id: "07c1737" tag: "v1.0.1"
       commit id: "28e4be1" tag: "v1.0.2"
```

> 두번째 커밋에서 파생(checkout)된 develop 브랜치에 나름의 커밋이 쌓이고 있습니다.

## 브랜치 병합 merge

```mermaid
gitGraph
       commit id: "67be768"
       commit id: "4e69de0" tag: "v1.0"
       branch develop
       commit id: "90f17d3"
       commit id: "e874fcb"
       commit id: "aed901d"
       checkout main
       commit id: "07c1737" tag: "v1.0.1"
       commit id: "28e4be1" tag: "v1.0.2"
       merge develop tag: "v1.1"
       commit id: "62cea59"
       commit id: "93db9c5"
```

> 기능 개발이 완료되어 main 브랜치에 병합(merge)하였습니다.

## 기능별 브랜치

```mermaid
gitGraph
       commit id: "1"
       commit id: "2"
       branch nice_feature
       checkout nice_feature
       commit id: "3"
       checkout main
       commit id: "4"
       checkout nice_feature
       branch very_nice_feature
       checkout very_nice_feature
       commit id: "5"
       checkout main
       commit id: "6"
       checkout nice_feature
       commit id: "7"
       checkout main
       merge nice_feature id: "customID" tag: "customTag" type: REVERSE
       checkout very_nice_feature
       commit id: "8"
       checkout main
       commit id: "9"
```

## 더 다양하게 할 수도...

```mermaid
gitGraph
        commit
        branch hotfix
        checkout hotfix
        commit
        branch develop
        checkout develop
        commit id:"ash" tag:"abc"
        branch featureB
        checkout featureB
        commit type:HIGHLIGHT
        checkout main
        checkout hotfix
        commit type:NORMAL
        checkout develop
        commit type:REVERSE
        checkout featureB
        commit
        checkout main
        merge hotfix
        checkout featureB
        commit
        checkout develop
        branch featureA
        commit
        checkout develop
        merge hotfix
        checkout featureA
        commit
        checkout featureB
        commit
        checkout develop
        merge featureA
        branch release
        checkout release
        commit
        checkout main
        commit
        checkout release
        merge main
        checkout develop
        merge release
```
