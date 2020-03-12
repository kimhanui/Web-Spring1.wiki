개발하다보면 여러 서비스들 간에 의존관계가 생기게 되는 경우가 있다. 
```
Description:

The dependencies of some of the beans in the application context form a cycle:

┌─────┐
|  springSecurityConfig defined in file [D:\Github\Sejong-track-2019\Project-Sejong-Track-Management\target\classes\kr\ac\sejong\config\SpringSecurityConfig.class]
↑     ↓
|  authProvider defined in file [D:\Github\Sejong-track-2019\Project-Sejong-Track-Management\target\classes\kr\ac\sejong\service\CustomAuthenticationProvider.class]
↑     ↓
|  customUserDetailsService defined in file [D:\Github\Sejong-track-2019\Project-Sejong-Track-Management\target\classes\kr\ac\sejong\service\CustomUserDetailsService.class]
└─────┘



Process finished with exit code 0

```
이런식으로 빈 순환 참조가 생기는 이유는 생성자 주입을 썼기 때문. `final 객체 + @RequiredArgsConstructor`

필드,세터 의존주입은 필드&세터 메소드를 이용하여  의존주입을 하게 된다. 그렇다면 전제가 무엇일까? 바로 해당 객체가 메모리에 적재된 후에 빈을 주입하게 되는 것이다. 그렇다면 생성자 의존주입은 어떨까? 생성자 의존주입은 객체를 생성자로 생성하는 시점에 필요한 빈들을 의존주입한다. 즉, 객체를 생성하는 동시에 빈을 주입하는 것 그리고 객체를 이미 생성한 이후에 빈을 주입하는 것의 차이가 되는 것이다.

출처: https://coding-start.tistory.com/250 [코딩스타트]

## <해결방법>

-> **필드주입/세터주입으로 바꾼다** : 간편하지만 임시방편. 👎

-> **로직 수정**: 복잡하지만 안전. 👍

> https://yaboong.github.io/spring/2019/08/29/why-field-injection-is-bad/