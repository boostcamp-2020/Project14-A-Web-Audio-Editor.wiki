## 🔥 Branch 전략
![브랜치전략v1 0 0](https://user-images.githubusercontent.com/32856129/99233323-6e5f0c80-2836-11eb-99c7-1e08c94a6009.jpg)
- **master** : 제품으로 출시될 수 있는 브랜치
- **develop** : 다음 배포를 위해 개발하는 브랜치이다
- **feature** : develop에서 파생하며, 한 기능 단위를 개발하는 브랜치
    - feature/[name(케밥케이스)]
    - feature/refactor-[name] : 버그 수정 및 리팩토링

* feature 브랜치는 develop 브랜치에만 pull request 한다.
* merge 된 feature 브랜치는 삭제한다. 
* PR Merge는 팀원 모두 리뷰 후, 승인 절차를 통해 데일리 스크럼 시간에 한다.