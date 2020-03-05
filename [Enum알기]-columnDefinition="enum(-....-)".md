```
@Column(columnDefinition = "enum('ADMIN','PRO','STUDENT')") 
    /**columnDefinition 을 쓰면 MemberRole 엔티티의 roleEnum 이란 필드에는
     * ADMIN, PRO, STUDENT 중 하나만 쓸 수 있다. 
     * -> 엔티티는 MemberRoleEnum이란 enum 클래스로 알 수 있지만
     *    column(db쪽)은 이 새로운 자료형을 모르므로(엔티티로 지정안함-> 테이블없음-> 테이블에 따로 알려줘야함) 
     * 이렇게 정의해준다*/
```