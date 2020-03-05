## Date를 지향해야하는 이유
요약: 단점이 명확하고 많다...
- **월(month) 계산기 0부터 시작(1월)**
- **오류에 둔감한 시간대 ID지정:**  
    ex) 시간대의 ID를 'Asia/Seoul'대신 'Seoul/Asia'로 잘못 지정.    
    ```
    @Test
    public void shouldSetGmtWhenWrongTimeZoneId(){
    TimeZone zone = TimeZone.getTimeZone("Seoul/Asia");
    assertThat(zone.getID()).isEqualTo("GMT");
    }
    ```
    but, 오류가 발생하지 않고 'GMT'가 ID인 시간대가 지정된 것처럼 테스트를 통과한다. 이런 특성 때문에 찾기 어려운 버그가 생길 수도 있다.
- 등등... (자세한 건 하단 링크)
## java.util.Date 와 LocalDate, LocalTime, LocalDateTime 다른점?

요약:
- 날짜와 시간 계산이 생각보다 어렵고 고려해야 할 것도 많으며 깊이 이해하기 위해서는 배경 지식도 많이 필요한 영역이다. 그런데 이 분야의 어려움은 별도로 치더라도 Calendar 클래스와 Date 클래스는 문제가 많다....(자세한건 링크 참고)

- 이런 문제점 때문에 JDK의 날짜, 시간 API를 대체하는 라이브러리가 많이 나와 있다. 대표적으로 다음과 같은 것들이 있다.
    - _**Joda-Time**_: http://www.joda.org/joda-time   (<- 가장 널리 쓰인다.)
    - Time and Money Code Library: http://timeandmoney.sourceforge.ne(DDD의 저자 Eric Evans가 참여한 것으로 유명하다)
    - CalendarDate: http://calendardate.sourceforge.net
    - date4j: http://www.date4j.net

- 2014년에 최종 배포되는 **JDK 8**에는 JSR-310이라는 표준 명세로 날짜와 시간에 대한 새로운 API가 추가되었다.(```java.time.*``` 패키지로 시작) 앞에서 설명한 **Joda-Time**에 가장 많은 영향을 받았고, 그 밖에 Time and Money 라이브러리나 ICU 등 여러 오픈소스 라이브러리를 참고했다고 한다.

- 의존성 관리:
    - 스프링 부트 1.5: Hibernate 5.0을 사용하고 있다. 따라서 hibernate-java8 모듈 의존성을 추가해 주면 된다. 
    - 스프링 부트 2.0: Hibernate 5.2를 사용하고 있다. 따라서 추가 설정 필요 없이 JPA 엔티티에 Java8 날짜와 시간을 그냥 쓰면 된다.

## 그래서....LocalDate, LocalTime, LocalDateTime 예제
```java
@Test // 예제 1, 2: 1일 후 구하기
public void shouldGetAfterOneDay() {
LocalDate theDay = IsoChronology.INSTANCE.date(1582, 10, 4);
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy.MM.dd");
assertThat(theDay.format(formatter)).isEqualTo("1582.10.04");

LocalDate nextDay = theDay.plusDays(1);
assertThat(nextDay.format(formatter)).isEqualTo("1582.10.05");
}

@Test // 예제 3, 4: 1시간 후 구하기
public void shouldGetAfterOneHour() {
ZoneId seoul = ZoneId.of("Asia/Seoul");
ZonedDateTime theTime = ZonedDateTime.of(1988, 5, 7, 23, 0, 0, 0, seoul);
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy.MM.dd HH:mm");
assertThat(theTime.format(formatter)).isEqualTo("1988.05.07 23:00");
ZoneRules seoulRules = seoul.getRules();
assertThat(seoulRules.isDaylightSavings(Instant.from(theTime))).isFalse();

ZonedDateTime after1Hour = theTime.plusHours(1);
assertThat(after1Hour.format(formatter)).isEqualTo("1988.05.08 01:00");
assertThat(seoulRules.isDaylightSavings(Instant.from(after1Hour))).isTrue();
}

출처: https://hamait.tistory.com/205 [HAMA 블로그]
```

## Date단점) 
> https://hamait.tistory.com/205      (여기 강추)


> https://www.popit.kr/java-8-datetime-%EC%99%80-jpahiberante-%EA%B7%B8%EB%A6%AC%EA%B3%A0-%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8/


> https://madplay.github.io/post/reasons-why-javas-date-and-calendar-was-bad

## @CreationTimestamp, @UpdateTimestamp
![image](https://user-images.githubusercontent.com/30483337/75626220-1f6e3a00-5c09-11ea-8f98-f3e1f380811e.png)
