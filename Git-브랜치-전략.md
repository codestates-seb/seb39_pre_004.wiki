## 브랜치 종류
- `main` : 배포 및 최종 출시 버전 브랜치
- `release` : 베타 배포용 테스트 브랜치 (main으로 merge)
- `dev` : 다음 버전 개발 브랜치 (release로 merge)
- `feat` : 기능 개발 브랜치 (dev에서 분기한 뒤 dev로 merge 후 해당 브랜치 삭제)

## 브랜치 네이밍 컨벤션
- `feat`/`이슈번호`-`기능명` _ex) feat/48-login-ui_
- `release`/`버전명` _ex) release/1_

## PR Convention
- PR 제목 : 이슈 제목과 동일하게 작성
- PR 내용 : 1. 작업내용 2. 주의사항
- 파트 별 팀원들에게 리뷰를 모두 받으면 직접 본인의 PR 머지 후 다시 쓰지 않을 브랜치는 삭제

## 참고 자료
- [우아한 형제들 기술 블로그](https://techblog.woowahan.com/2553/)
- [Git 브랜치 전략](https://tecoble.techcourse.co.kr/post/2021-07-15-git-branch/)
- [git flow 브랜치 규칙](https://iamcho2.github.io/2021/03/22/branch-rule-git-flow)