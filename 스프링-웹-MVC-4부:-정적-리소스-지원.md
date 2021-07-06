## 32. 스프링 웹 MVC 4부: 정적 리소스 지원
### 정적 리소스 맵핑 “ /** ”
- 기본 리소스 위치
  - classpath:/static
  - classpath:/public
  - classpath:/resources/
  - classpath:/META-INF/resources
  - 예) “/hello.html” => /static/hello.html
  - spring.mvc.static-path-pattern: 맵핑 설정 변경 가능
  - spring.mvc.static-locations: 리소스 찾을 위치 변경 가능
    > 기본 리소스 정보를 변경하는 것은 추천하지 않음.  
    > 기존 것은 유지하면서 새로운 것을 추가하는 아래 형태(addResourceHandlers)를 추천함.  
- Last-Modified 헤더를 보고 304 응답을 보냄.
  > 서버에서는 클라이언트에서 보낸 If-Modified-Since 이후 변경되었으면 새로운 리소르를 보내고 200 응답하고  
  > 아니면 리소스를 새로 보내지 않고 304 응답 처리함.  
- ResourceHttpRequestHandler가 처리함.
  - WebMvcConfigurer의 addRersourceHandlers로 커스터마이징 할 수 있음  
    ```java
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
      registry.addResourceHandler("/m/**")
        .addResourceLocations("classpath:/m/")
        .setCachePeriod(20) ;
    }
    ```
