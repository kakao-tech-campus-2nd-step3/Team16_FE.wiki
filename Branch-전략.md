### 브랜치 관리 전략

Git Flow를 사용하여 브랜치를 관리합니다.

(사진)

모든 브랜치는 Pull Request에 리뷰를 진행한 후 merge를 진행합니다.

- Master : 배포 시, 사용합니다.
- Develop : 완전히 개발이 끝난 부분에 대해서만 Merge를 진행합니다.
- Weekly : 기능 개발을 진행할 때 사용합니다.
- Hot-Fix : 배포를 진행한 후 발생한 버그를 수정해야 할 때 사용합니다.

### 머지 전략

모든 브랜치에 대해 squash merge