기존: IMemberService.java, MemberService.java  
변경: MemberService.java, MemberService**Impl**.java
  
이름을 맞춰줘야 ???에서 인식할 수 있다.  
+  
root-context, servlet-context에서 **component-scan**할 부분을 정확히 나눠줘야 중복도 안생기고 매핑이 잘 됨.  
## 에러: 500에러(Internal Server), 빈 생성/자동주입 실패 에러 뜸.
