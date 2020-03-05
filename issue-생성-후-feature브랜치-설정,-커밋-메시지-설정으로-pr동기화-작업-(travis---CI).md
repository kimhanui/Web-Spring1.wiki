## [원격저장소]  
Issue 생성, 이슈 번호 확인

## [깃배시]  
### 1. Issue에서 선언한 작업 위한 브랜치 생성   
브랜치 형식 : feature/(이슈넘버)-(작업내용)   
```$git branch feature/10-travis```  

### 2. 커밋하기  
```$git commit```    
( **i** 눌러서 밑에 --끼워넣기--뜨는거 확인후 )맨 위에 커밋메시지 작성   
+밑줄에 _**Resolves (이슈번호 ex-#23)**_  <-중요매우중요 
### 3. esc : w q로 종료   


## [pr날리기]
평소처럼 pr날리면되고,   
pr ```merge```하면 이 pr과 연관된 issue는 자동으로 ```closed```된다   


> 도움되는 포스팅 : https://www.huskyhoochu.com/issue-based-version-control-201/