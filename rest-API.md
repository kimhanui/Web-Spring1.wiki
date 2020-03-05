# 동기
공지사항 게시판 crud 중 **ajax** (js)로 **controller에 요청을 보내고 응답까지** 받아 페이지에 이펙트를 주는 형태가 응답방식 구현방법 중 가장 깔끔하다고 생각했음. 

이는 REST API로 불리고 있으며 이를 적용하기 위해서 몇가지 가이드가 필요하므로 여기에 학습한 내용을 기록한다.  
(참고링크를 정리한 글에 불과하므로 더 자세한 내용은 링크를 참고.)


# 중심규칙
## 1.  URI는 정보의 자원을 표현해야 한다. (리소스명은 동사보다는 명사를 사용)
```GET /members/delete/1``` >>  ```DELETE /members/1```     

## 자원에 대한 행위는 HTTP Method(GET, POST, PUT, DELETE 등)로 표현

회원정보를 가져오는 uri
``` 
    GET /members/show/1     (x)
    GET /members/1          (o)
```

회원을 추가할 때
```
    GET /members/insert/2 (x)  - GET 메서드는 리소스 생성에 맞지 않습니다.
    POST /members/2       (o)
```

![image](https://user-images.githubusercontent.com/30483337/74100693-142d6e80-4b75-11ea-9564-1e2848206108.png)

# URI 설계시 주의점
1) 슬래시 구분자(/)는 계층 관계를 나타내는 데 사용
```    
    http://restapi.example.com/houses/apartments
    http://restapi.example.com/animals/mammals/whales
```

2) URI 마지막 문자로 슬래시(/)를 포함하지 않는다.

3) 하이픈(-)은 URI 가독성을 높이는데 사용
URI를 쉽게 읽고 해석하기 위해, 불가피하게 긴 URI경로를 사용하게 된다면 하이픈을 사용해 가독성을 높일 수 있습니다.

4) 밑줄(_)은 URI에 사용하지 않는다.
글꼴에 따라 다르긴 하지만 밑줄은 보기 어렵거나 밑줄 때문에 문자가 가려지기도 합니다. 이런 문제를 피하기 위해 밑줄 대신 하이픈(-)을 사용하는 것이 좋습니다.(가독성)

5) URI 경로에는 소문자가 적합하다.
# 참고 링크
https://meetup.toast.com/posts/92