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

해결방법은 

-> **필드주입/세터주입으로 바꾼다** : 간편하지만 임시방편. 👎

-> **로직 수정**: 복잡하지만 안전. 👍

> https://yaboong.github.io/spring/2019/08/29/why-field-injection-is-bad/