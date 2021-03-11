https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html 
위 사이트를 참고하여 규칙을 정하였습니다.

**branches **
- master : 마스터 브랜치. 최종 릴리즈 될 내용을 pull request(PR)를 통해 머지한다.
- dev : 개발 브랜치. 자유롭게 merge가능 함. dev의 내용을 PR을 통해 master에 머지한다.
작업할 시 수시로 pull하여 최신상태를 유지한다. (conflict를 피하기 위함)
- feature : 기능 개발을 위해 생성되는 branch
- bugfix : 버그가 발견 될 시 브랜치 이름 앞에 bugfix- 라는 prefix를 붙혀 브랜치를 생성 한 후 작업한다.

