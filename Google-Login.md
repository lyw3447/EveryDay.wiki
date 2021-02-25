## 1. 구글 서비스 등록 (api 만들기)

서비스 등록 순서를 정리하자면 크게 아래와 같다.

**메뉴 -> API 및 서비스 -> 사용자 인증 정보 -> 사용자 인증 정보 만들기 -> OAuth 클라이언트 ID**

먼저 [console.developers.google.com](https://console.developers.google.com/) 에 들어간다.

* 애플리케이션 유형은 웹페이지를 만드는 중이기 때문에 ‘웹 애플리케이션’으로 설정했다.

* 이름은 현재 진행중인 프로젝트 이름으로 정했다. (21W_EveryDay)

* 승인된 자바스크립트 원본에는 별다른 URL을 추가해주지 않았다. localhost를 등록해주었다. http://localhost:8080

* 승인된 리디렉션 URl는 구글 인증 후(사용자가 권한 부여 흐름을 완료한 후) API 서버가 사용자를 리디렉션 하는 위치이다. 즉, access token을 발급받기 위해 사용할 Authentication Code을 전달해주는 경로가 된다. 구글 로그인이 되면 해당 url로 이동한다. 그래서 localhost와, heroku의 url을 전부 등록해주었다. 

http://localhost:8080/myapp/login/oauth2callback -> local test용

http://herokuapp.com/myapp/login/oauth2callback -> heroku deploy


그리고 웹 애플리케이션의 클라이언트 ID에가서 **'클라이언트 ID’** 와 **‘클라이언트 보안 비밀’** 을 확인해야한다. 나중에 Login controller의 /oauth2callback 에서 사용하기 때문이다.



## 2. pom.xml

[pom.xml](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/pom.xml)

<img width="503" alt="스크린샷 2021-02-23 오후 3 31 27" src="https://user-images.githubusercontent.com/43979679/108809449-34976200-75ec-11eb-8b6c-0ce62d0c062c.png">

먼저 구글 로그인에 필요한 library를 추가한다.
* lombok
 
* jaxb-api

* jackson-core

* jackson-databind

* jackson-annotations

_ Jackson: Java Object를 JSON으로 변환하거나 JSON을 Java Object로 변환하는데 사용할 수 있는 Java 라이브러리_


여기서 세 가지 jackson의 버전이 모두 같아야 하기 때문에 pom.xml 상단 부분에서 아래와 같이 버전 설정을 해주어 통일시켰다.

<img width="485" alt="스크린샷 2021-02-23 오후 3 34 15" src="https://user-images.githubusercontent.com/43979679/108809612-99eb5300-75ec-11eb-94f6-d5ec1ca1c6fd.png"> --> jackson


## 3. login.jsp

[login.jsp](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/src/main/webapp/WEB-INF/views/login.jsp)

1. 먼저 google login 버튼을 추가한다.

<img width="447" alt="스크린샷 2021-02-23 오후 3 40 00" src="https://user-images.githubusercontent.com/43979679/108809986-678e2580-75ed-11eb-967f-6d7258ae3ddf.png">


2. <script></script> 작성

<img width="1043" alt="스크린샷 2021-02-23 오후 3 53 53" src="https://user-images.githubusercontent.com/43979679/108810832-580fdc00-75ef-11eb-9b4b-78937e287533.png">


구글로그인 버튼이 눌려지면 **onClickGoogleLogin** 이 실행되는데 여기에 아래와 같이 입력한다.

`window.location.replace("https://accounts.google.com/o/oauth2/v2/auth?client_id=CLIENT_ID를_입력&redirect_uri=RIDIRECT_URI_입력&response_type=code&scope=email%20profile%20openid&access_type=offline");`

* **CLIENT_ID** 의 경우 이전에 구글 개발자 페이지에서 발급받은 ID를 입력하면 된다.

* **RIDIRECT_URI** 의 경우, 이 프로젝트에서는 **http://localhost:8080/myapp/login/oauth2callback** 로 설정했는데, 이것은 즉 구글 로그인이 되면서 Login controller에서 /login/oauth2callback 로 request mapping된 함수가 실행된다.


## 4. GoogleOAuthRequest, Response.java 생성

[GoogleOAuthRequest.java](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/src/main/java/com/mycompany/myapp/member/GoogleOAuthRequest.java)

[GoogleOAuthResponse.java](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/src/main/java/com/mycompany/myapp/member/GoogleOAuthResponse.java)

<img width="275" alt="스크린샷 2021-02-23 오후 4 21 09" src="https://user-images.githubusercontent.com/43979679/108812835-2862d300-75f3-11eb-9905-926235f616a5.png">

<img width="332" alt="스크린샷 2021-02-23 오후 4 22 52" src="https://user-images.githubusercontent.com/43979679/108812961-64963380-75f3-11eb-8e0e-fcdd007692bf.png">

두 class에서 위와 같이 token 생성에 관련된 정보를 담을 변수를 만을어준다.



## 5. LoginController.java

[LoginController.java](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/src/main/java/com/mycompany/myapp/LoginController.java) 

<img width="659" alt="스크린샷 2021-02-23 오후 4 04 38" src="https://user-images.githubusercontent.com/43979679/108811577-d7ea7600-75f0-11eb-9c71-03a6283eac1c.png">

<img width="876" alt="스크린샷 2021-02-23 오후 3 58 10" src="https://user-images.githubusercontent.com/43979679/108811085-f00dc580-75ef-11eb-8463-f0af1addf3d3.png"> --> **/login/oauth2callback**

위의 사진 속 코드에서는 Google OAuth Access Token을 발급받아 사용자의 정보를 **userInfo** 에 저장해준다.

<img width="479" alt="스크린샷 2021-02-23 오후 4 06 59" src="https://user-images.githubusercontent.com/43979679/108811751-2b5cc400-75f1-11eb-9b99-1b65c5c86c50.png">

여기에선 사용자의 정보를 가지고 member db table에 email, username, userid 를 저장해준뒤 **loginvo** 를 통해 로그인을 해주어 main/csee 로 url로 넘겨주게 된다.


## 최종 결과

<img width="355" alt="스크린샷 2021-02-05 오후 4 44 39" src="https://user-images.githubusercontent.com/43979679/107004312-709b8c00-67d1-11eb-8600-69233b7b590a.png">

<img width="300" alt="스크린샷 2021-02-23 오후 4 10 47" src="https://user-images.githubusercontent.com/43979679/108812085-d1103300-75f1-11eb-81e2-740c3888487f.png">

<img width="1000" alt="스크린샷 2021-02-23 오후 4 12 33" src="https://user-images.githubusercontent.com/43979679/108812144-f309b580-75f1-11eb-8120-41fdfd4df758.png">

## 참고 사이트

* https://gdtbgl93.tistory.com/182

* https://nect2r.tistory.com/9 

두번째 블로그는 위의 블로그와 내용이 비슷하지만, controller에서 에러가 나는 부분이 있어 조금씩 이 블로그를 보고 변경했다.

### 코드 참고

[전체적인 코드 참고](https://m.blog.naver.com/PostView.nhn?blogId=sam_sist&logNo=220969414214&proxyReferer=https:%2F%2Fwww.google.com%2F)

[구글 로그인&로그아웃 js](https://woojjang.tistory.com/15)

### 개념 참고

[scope](https://www.daleseo.com/google-oauth/)

[developers.google.com](https://developers.google.com/identity/protocols/oauth2/web-server#creatingclient)