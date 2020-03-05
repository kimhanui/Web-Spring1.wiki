# _Hot info_
## 가장 간단하게 spring security - 세션이 순수하게 time-out 됐을 때 alert 구현
### 특징 1.

![image](https://user-images.githubusercontent.com/30483337/70977207-cc4c1700-20f0-11ea-874f-a33bf55167f7.png)

### 특징 2.

`GenericFilterBean`을 상속받아 구현 : `public class SessionFilter extends GenericFilterBean`

> https://developer-jjun.tistory.com/40

<hr></hr>


## csrf 토큰 관리
```헤더에 csrf``` ```csrf 403 error``` ```ajax요청에서 토큰넘기기```
> https://reiphiel.tistory.com/entry/spring-security-csrf

## 커스터마이징
```User``` ```UserDetails``` ```UserDetailsService``` ```상속``` ```3총사 커스터마이징```    
```도메인 객체랑 별개로 만드는 CustomUserDetails```   
> https://4urdev.tistory.com/53

1.  User implements UserDetails, CredentialsContainer
2. 메소드도 User가 더 많다. UserDetails가 더 natural한 것 같음. ( 둘 중에 골라서 세션용 객체 커스터마이징 하는듯 )  
3. UserDetailsService 커스터마이징 -> joinMember, loadUserByUserName( 난 ByUserId로 커스터마이징 ) 구현

## 로그인인증 흐름

> mvc용이나 흐름 파악에 집중(코드) : https://osc131.tistory.com/88 

> AuthenticationProvider에서 UserDetailsService 이용함 (관계) : https://minwan1.github.io/2017/04/22/2017-04-22-spring-security-implement/  
<hr></hr>

🔽  로그인 처리 흐름 
![image](https://user-images.githubusercontent.com/30483337/69878790-3307bd00-1309-11ea-84ae-e003660208ae.png)  

<hr></hr>

🔽  회원가입은 컨트롤러에서 처리해도 로그인은 컨트롤러에서 안함. ( 따로 인증절차 ) 
![image](https://user-images.githubusercontent.com/30483337/69884555-55ef9c80-131c-11ea-8460-60ce1100ba8a.png)  

<hr></hr>

🔽  🔔 실질적 인증 로직 🔔 
1. 스프링은 크게 2가지인터페이스를 구현하여 인증/인가 처리를 도와준다. (AuthenticationProvider,UserDetailsService)
2. UserDetailsService 는 데이터베이스의 유저정보를 불러오는 역할을한다
3. AuthenticationProvider 는 UserDetailsService에서 리턴해준 유저정보와 사용자가 입력한 유저의 비밀번호를 매칭하여 로그인 인증처리를 한다 + 인가(권한 부여)
## 인증(Authentication)과 인가(Authorization)
> https://flyburi.com/584

![image](https://user-images.githubusercontent.com/30483337/69882967-6e0fed80-1315-11ea-9631-f6e10fae1150.png)

## UsernamePasswordAuthenticationToken 설명 😄 (편안)
```credential``` ```principal```  
```Authentication을 상속받은 UsernamePasswordAuthenticationToken```  
> https://brunch.co.kr/@sbcoba/12
<hr></hr>

![image](https://user-images.githubusercontent.com/30483337/69887276-7eca5e80-1329-11ea-9ca3-c5f2fcd565d7.png)
<hr></hr>

🔽  로그인 인증 후 credentials 비워두는 이유
> ex: ```return new UsernamePasswordAuthenticationToken(userInfo,null,authorities);```

![image](https://user-images.githubusercontent.com/30483337/69887347-db2d7e00-1329-11ea-8764-d83eab7dc162.png)

## 중복 로그인 방지
```중복 로그인 발생하면``` ```먼저 로그인한 세션이 끊어짐```
> https://yakolla.tistory.com/49

##  페이지 접근 권한 설정
```resource 허용``` ```유저별 제한```
> https://to-dy.tistory.com/75

- 앞에서부터 순서대로 적용됨.
- 세밀한 부분부터 제한하고 전체적으로 설정
- ![image](https://user-images.githubusercontent.com/30483337/69941333-252f8300-1527-11ea-831c-684ede338735.png)


```java
<http auto-config="true" use-expressions="true">
    <intercept-url pattern="/member/**" access="hasAnyRole('ROLE_MEMBER','ROLE_ADMIN')"/>
    <intercept-url pattern="/user/**" access="hasAnyRole('ROLE_USER','ROLE_MEMBER','ROLE_ADMIN')"/>
    <intercept-url pattern="/admin/**" access="hasRole('ROLE_ADMIN')"/>
    <intercept-url pattern="/**" access="permitAll"/>
</http>
```

## 로그인 후 세션처리 과정

> https://jang8584.tistory.com/251

<hr></hr>


🔽 브라우저(F12)에서 세션, 쿠키 확인하는 방법

spring security는 세션-쿠키방식으로 인증한다.

여기서는 전통적인 쿠키-세션 방식을 사용한다. (JWT이런거는 spring-security-oauth2를..)

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FdgyFEr%2FbtqugR8KZqH%2FOETI5m6FgKF4ygceBBYAKk%2Fimg.png)

<hr></hr>


🔽 인증 과정

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FGIrDz%2Fbtqufb8biD3%2FsveUVGBk7k9vNqgjG2UtR0%2Fimg.png)
> 빨간색 코딩 : https://sjh836.tistory.com/165

## difference of Filter, Handler
![](https://supawer0728.github.io/2018/04/04/spring-filter-interceptor/spring-request-lifecycle.jpg)