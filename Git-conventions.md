## Commit 메시지
영문으로 작성하는 것을 기본으로 한다

첫번째 라인에는 주요 기능 변화를 기술하며 명령문 형식으로 작성
> Eat some great meal

두번째 라인부터 상세 기능 변화를 평문으로 작성하며 첫번째와 두번째 라인은 한줄을 띄워서 작성


## Branching
크게 stable, master(working), feature/issue, hotfix 브랜치로 분리

stable - master와 hotfix로부터 merge

master - feature/issue로부터 merge

feature/issue - master(working)로부터 checkout. 브랜치명은 feature-(issue id), issue-(issue id) 형식으로 생성

hotfix - stable로부터 checkout. 브랜치명은 hotfix-(issue id) 형식으로 생성

자세한 내용은 [Git branching Conventions](https://gist.github.com/digitaljhelms/4287848)를 참고


## PR
Pull Request를 날리면 팀원 중 한명은 꼭 코드리뷰와 승인 필요