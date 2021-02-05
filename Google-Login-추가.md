## 1. 구글 서비스 등록 (api 만들기)

서비스 등록 순서를 정리하자면 크게 아래와 같다.

**메뉴 -> API 및 서비스 -> 사용자 인증 정보 -> 사용자 인증 정보 만들기 -> OAuth 클라이언트 ID**

먼저 [console.developers.google.com](https://console.developers.google.com/) 에 들어간다.

* 애플리케이션 유형은 웹페이지를 만드는 중이기 때문에 ‘웹 애플리케이션’으로 설정했다.

* 이름은 현재 진행중인 프로젝트 이름으로 정했다. (21W_EveryDay)

* 승인된 자바스크립트 원본에는 별다른 URL을 추가해주지 않았다. localhost를 등록해주었다. (http://localhost:8080)

* 승인된 리디렉션 URl는 구글 인증 후(사용자가 권한 부여 흐름을 완료한 후) API 서버가 사용자를 리디렉션 하는 위치라고 한다. (정보를 보낼 uri라고 한다. ) 그래서 localhost와, heroku전부 등록해주었다. 
(http://localhost:8080/myapp/login/oauth2callback) 

* /oauth2callback이란 페이지에서 구글 로그인을 했을 때의 페이지 이동을 나타내는데 이때의 값까지 포함한 링크도 승인된 리디렉션 URI에 포함해주었다.

이렇게 작성을 해주고

웹 애플리케이션의 클라이언트 ID에가서 **'클라이언트 ID’** 와 **‘클라이언트 보안 비밀’** 을 확인해야한다. 나중에 servlet-context.xml에 넣어주어야하기 때문이다.



## 2. pom.xml

[pom.xml](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/pom.xml)

<img width="426" alt="스크린샷 2021-02-05 오후 4 34 09" src="https://user-images.githubusercontent.com/43979679/107003346-f9192d00-67cf-11eb-9d57-27f7eb9b6efc.png">

먼저 구글 로그인에 필요한 library를 추가한다.


## 3. servlet-context.xml

[servlet-context.xml](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/src/main/webapp/WEB-INF/spring/appServlet/servlet-context.xml)

여기에선 google Class Bean 설정하는 곳으로, 크게 두 가지 정보를 추가해야 한다.

### googleConnectionFactory

<img width="599" alt="스크린샷 2021-02-05 오후 4 34 48" src="https://user-images.githubusercontent.com/43979679/107003400-10f0b100-67d0-11eb-8737-e1fb38a7ec46.png">

먼저 앞 단계에서 생성한 OAuth 클라이언트 ID와 클라이언트 보안 비밀을 입력해 주면 된다.

### googleOAuth2Parameters

<img width="601" alt="스크린샷 2021-02-05 오후 4 34 59" src="https://user-images.githubusercontent.com/43979679/107003416-177f2880-67d0-11eb-8622-77aac96aa14a.png">

그리고 다른 하나의  <beans:bean>에서는 두 <beans:property name=“ ”  value=“ ” />가 있는데, 윗 줄은 사진과 같이 <property name="scope" value="https://www.googleapis.com/auth/plus.me"/> 를 똑같이 입력해 주면 되고 아래 **redirectUri**에서는 추가해준 승인된 리디렉션 URI를 입력하면 된다. 

현재 이 웹서비스는 local에서와 Heroku에서도 실행시키기 때문에 heroku deploy를 할 때는 아래 heroku 주소를 입력해 주어야 한다.

**redirectUri** 의 value 대해 다시 설명하자면, 이 프로젝트의 경우 구글 로그인이 완료되면 LoginController를 통해 **/login/oauth2callback** 로 request mapping된 주소가 실행된다. 

즉 이 부분은 /login/login 을 통해 로그인이 실행되면 /login/loginOk를 통해 메인 페이지인 /main/csee가 실행되는 순서와 같이, 구글 로그인이 완료되었을 때 실행될 request mapping 주소를 입력해 주면 된다.


## 4. LoginController.java

[LoginController.java](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/src/main/java/com/mycompany/myapp/LoginController.java)

<img width="603" alt="스크린샷 2021-02-05 오후 4 46 08" src="https://user-images.githubusercontent.com/43979679/107004452-a6407500-67d1-11eb-8b73-1c10c163608a.png">

<img width="603" alt="스크린샷 2021-02-05 오후 4 46 16" src="https://user-images.githubusercontent.com/43979679/107004461-ab052900-67d1-11eb-898c-b6cb095ecb05.png">

* `OAuth2Operations oauthOperations = googleConnectionFactory.getOAuthOperations();
String url = oauthOperations.buildAuthorizeUrl(GrantType.AUTHORIZATION_CODE, googleOAuth2Parameters);`
를 통해 url이라는 변수에 구글 로그인을 하게하는 것을 저장한다.

* **model.addAttribute** 를 통해 url의 내용을 “google_url”의 이름으로 저장한다. => 이 코드가 있기에 login.jsp에서 ${google_url}을 클릭했을 때 구글 로그인이 가능하도록 한다.

* servlet-context.xml에 추가한 **redirectUri** 를 통해, 구글 로그인 이후에 API서버가 사용자를 리디렉션 하는 위치를 결정한다.

* http://localhost:8080/myapp/login/oauth2callback 위치에 리디렉션이 되며, LoginController.java에서 **/oauth2callback** 일 때 cseelist를 리턴해주기 때문에 결과적으로는 구글 로그인이 성공하면 cseelist페이지로 이동하게 된다.

* model.,addAttribute를 통해 cseeService.getCseeList()의 내용을 “list”의 이름으로 저장한다. => 이 코드가 있기에 cseelist페이지로 이동했을 때, db에 있는 정보들을 불러와서 게시글을 볼 수 있게 된다.



## 5. login.jsp

[login.jsp](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/src/main/webapp/WEB-INF/views/login.jsp)

<img width="604" alt="스크린샷 2021-02-05 오후 4 44 30" src="https://user-images.githubusercontent.com/43979679/107004292-6bd6d800-67d1-11eb-9d21-096ca29aa80a.png">

여기에서 <a href=”${google_url}”>Google Login</a> 은 구글 로그인 화면으로 이동 시키는 URL이다. 구글 로그인이 정상적으로 완료되면 /login/oauth2callback url이 실행된다. 


## 최종 결과

<img width="355" alt="스크린샷 2021-02-05 오후 4 44 39" src="https://user-images.githubusercontent.com/43979679/107004312-709b8c00-67d1-11eb-8600-69233b7b590a.png">


## 참고 사이트

### 코드 참고

[전체적인 코드 참고](https://m.blog.naver.com/PostView.nhn?blogId=sam_sist&logNo=220969414214&proxyReferer=https:%2F%2Fwww.google.com%2F)

[구글 로그인&로그아웃 js](https://woojjang.tistory.com/15)

### 개념 참고

[scope](https://www.daleseo.com/google-oauth/)

[developers.google.com](https://developers.google.com/identity/protocols/oauth2/web-server#creatingclient)