> 협업을 진행하면서 서로 지켜야할 규칙들을 기록합니다.

* ## 역할 분담


* ## 코드 컨벤션
  * ### HTML
  > 1.

  > 2.

  * ### CSS
  > 1.

  > 2.

* ## 커밋 컨벤션
  * 커밋 단위는 UI 구현 시에는 컴포넌트 단위, 기능 구현 시에는 구현 하나로 지정한다.

* ## Branch 컨벤션
  * Git flow에서 ```main```, ```develop```, ```feature branch```만 활용한다.
  * feature branch명은 ```feature-이슈번호```로 지정한다.

* ## Github 컨벤션
  * 모든 개발을 시작할 때에는 **Issue를 발행**하여 팀원들과 공유한다.
  * Pull Request를 생성할 때 더 자세한 리뷰가 필요하면 ```help wanted``` 라벨을 남겨놓는다.
  * Pull Request는 **최소 팀원 2명의 comment를 받고** merge 시킨다.
  * 본인의 Pull Request는 **반드시 본인이 merge** 시킨다.

* ## 파일 디렉토리 디자인 컨벤션
  * ### node_modules
  * ### package.json
  * ### package-lock.json
  * ### .gitignore
  * ### public
    * <b>index.html</b>
    * <b>data 폴더</b>
  * ### src
    * <b>App.js</b>
    * <b>index.js</b>
    * <b>assets 폴더</b>: 이미지, svg 파일 등
    * <b>components</b> 폴더: 여러 페이지에서 재사용되는 컴포넌트들을 저장하는 폴더
    * <b>pages</b> 폴더: 해당 페이지를 구성하는 컴포넌트들을 저장하는 폴더