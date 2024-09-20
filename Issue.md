## issue

> 이슈의 경우 “할 일” 을 리스트업 한 것과 같습니다. 
이는 누구나 만들 수 있습니다. 대체로 본인이 할 일을 인지하고 있다면 본인의 이슈를 직접 생성하기도 하고, 혹은 총괄자가 생성 후 assignee를 지정하기도 합니다.
> 

### 생성하기

- new issue를 클릭합니다.

![image.png](%E1%84%92%E1%85%A7%E1%86%B8%E1%84%8B%E1%85%A5%E1%86%B8%20%E1%84%80%E1%85%A1%E1%84%8B%E1%85%B5%E1%84%83%E1%85%B3%20731a583e07a34bd985ce6c19100bc35e/image.png)

- get start를 누르면 기존에 만들어둔 템플릿으로 작성이 가능합니다.

![image.png](%E1%84%92%E1%85%A7%E1%86%B8%E1%84%8B%E1%85%A5%E1%86%B8%20%E1%84%80%E1%85%A1%E1%84%8B%E1%85%B5%E1%84%83%E1%85%B3%20731a583e07a34bd985ce6c19100bc35e/image%201.png)

- 할일에 대한 title과 content를 작성한 후 Assignee와 Label을 설정합니다. 이후 submit하여 이슈를 생성합니다.

![image.png](%E1%84%92%E1%85%A7%E1%86%B8%E1%84%8B%E1%85%A5%E1%86%B8%20%E1%84%80%E1%85%A1%E1%84%8B%E1%85%B5%E1%84%83%E1%85%B3%20731a583e07a34bd985ce6c19100bc35e/image%202.png)

### 작업하기

작업은 무조건 이슈별로 브랜치를 파서 작업합니다. 

브랜치는 무조건 Weekly 브랜치에서 feature 브랜치를 파며, 브랜치명은 아래와 같습니다.

`tag/이슈번호-설명(영어)`

ex) `chore/1-environment-setting`

구체적인 절차는 아래와 같습니다. 

1. git switch Weekly : Weekly브랜치로 이동
2. git pull origin Weekly : Weekly 브랜치를 remote와 동일하게 변경
3. git switch -C 브랜치명 : Weekly브랜치에서 새로운 브랜치 분기(생성)
4. 작업 하기
5. git push origin 브랜치명 : 작업한 내용을 remote에 올림

