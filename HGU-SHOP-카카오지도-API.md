HGU SHOP 리스트를 카카오지도에 표시해보았다.


## 0. API Key 발급

[API key 발급하기](https://apis.map.kakao.com/web/guide/) 를 통해 카카오맵을 사용하기 위한 API 키를 발급받는다.


## 1. Controller 생성

[소스코드](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/src/main/java/com/mycompany/myapp/HGUShopController.java)


## 2. hgushop.jsp 생성

[소스코드](https://github.com/lyw3447/EveryDay/blob/master/21W_EveryDay/src/main/webapp/WEB-INF/views/hgushop.jsp)


## 3. 화면에 지도를 띄우도록 합니다.

<img width="600" alt="스크린샷 2021-02-18 오후 7 22 11" src="https://user-images.githubusercontent.com/49421260/108342500-39d86380-721e-11eb-8885-eb9c5f395df5.png">


## 4. 화면에 표기할 HGUshop의 위치를 배열로 만듭니다.

<img width="500" alt="스크린샷 2021-02-18 오후 7 22 11" src="https://user-images.githubusercontent.com/49421260/108343083-e286c300-721e-11eb-8a13-e98103655f95.png">


## 3. 만든 배열을 사용하여 그 위치에 마커를 띄웁니다.

<img width="600" alt="스크린샷 2021-02-18 오후 7 22 11" src="https://user-images.githubusercontent.com/49421260/108343193-02b68200-721f-11eb-885f-b42f681b3c1a.png">


## 4. 마커 위에, 카테고리별로 배경색상을 다르게한 인포윈도우를 띄웁니다.

<img width="600" alt="스크린샷 2021-02-18 오후 7 22 11" src="https://user-images.githubusercontent.com/49421260/108343277-1b269c80-721f-11eb-932a-2d88c1f5c3c5.png">

## 실행 결과

![스크린샷 2021-02-18 오후 7 51 49](https://user-images.githubusercontent.com/43979679/108346468-bf5e1280-7222-11eb-9be0-76e71d992a17.png)

<img width="600" alt="스크린샷 2021-02-18 오후 7 52 17" src="https://user-images.githubusercontent.com/43979679/108346524-d13fb580-7222-11eb-9f19-401c088ce45e.png">


### hgushop.jsp 생성 (카카오지도를 화면에 띄우는 것을 구현)



++ 추가적으로 HGUshop의 위치를 db에 저장하여 위치를 db로부터 불러오는 것을 구현해보고자 합니다.
