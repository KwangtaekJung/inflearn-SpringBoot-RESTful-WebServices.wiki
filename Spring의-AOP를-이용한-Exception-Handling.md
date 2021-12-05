

### 참고
- [(Spring Boot)오류 처리에 대해](https://supawer0728.github.io/2019/04/04/spring-error-handling/) => 좋은 블로그!!!
  - 주요 내용 요약
  ```
  - ErrorController에 대한 추가 설명
  ErrorController가 호출되기까지의 흐름을 설명하자면 다음과 같다.

    - 서블릿 컨테이너(ex: 톰캣)에서 등록된 서블릿에서 요청을 처리하다가
    - 오류가 발생했는데  
    - 해당 서블릿에서 처리하지 못하고
    - 서블릿 컨테이너까지 오류가 전파되었을 때, 서블릿 컨테이너가 오류를 처리하기 위해 특정 경로(server.error.path)로 해당 요청처리를 위임할 때 사용된다.

  - spring-mvc Exception 기반으로 오류 처리
  앞의 추가 설명에서 봤듯이 ErrorController가 동작하는 것은 요청을 처리해야할 Servlet에서 오류가 발생했으나 해당 Servlet에서 오류를 처리하지 않아서 Servlet 
  Container까지 오류가 전파되었을 때(ServletException으로 래핑된다), Servlet Container가 ErrorController를 호출한다. 이 때, 필자가 테스트한 Servlet 
  Container(Tomcat 9.0.17)에서는 아래와 같은 로그를 남긴다

  2019-04-04 18:31:27.915 ERROR 21947 --- [nio-8080-exec-1] o.a.c.c.C.[.[.[/].[dispatcherServlet]    : Servlet.service() for servlet [dispatcherServlet] 
  in context with path [] threw exception [Request processing failed; nested exception is java.lang.IllegalStateException: test] with root cause

  해당 로그는 Servlet Container에서 남기고 있는 것으로, 개발자가 사용자화 하기 어려운 부분이다.
  logging framework(log4j, logback) 등으로 해당 로그를 남기지 않거나 할 수는 있지만,
  로그 내요을 변경하거나 하기는 어렵다는 것이다.

  Spring에서는 Handler(Controller의 @RequestMapping이 걸린 메서드)에서 처리하다 Exception이 발생한 경우, 이를 Servlet Container까지 전파하지 않고, 직접 
  Exception 별로 처리를 할 수 있도록 해준다. Spring에서 Exception 기반으로 오류를 처리하는 방법을 알아보자.

  - @ExceptionHandler
    - Spring에서는 발생한 Exception을 기반으로 오류를 처리할 수 있도록 @ExceptionHandler를 제공한다.
  ```