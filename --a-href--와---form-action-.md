```<a href>```와 ```<form action>```의 기능이 둘다 컨트롤러 메소드도 호출할 수 있을것이라 생각.     
## 그러나 ```<a href>```은 **405에러**가 뜸   
(405에러: 표기해놓은 전송방식 get/post가 아닌 다른 방식으로 전송됐을 때 나는 오류)   
기존 코드  
```
<a href="/프로젝트명/member/findAll">
```

해결  
프로젝트명 대신 '.'붙이고 /url해야됨   
```
<a href="./member/findAll">
```
## 그리고 ```<a href>```는 get방식임
매핑한 메소드에서 받을 때 method="get"으로 설정하거나, 아예 안쓰면 default인 get으로 설정됨.  