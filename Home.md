### [Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)

# 스프링 부트 개념과 활용
- 출저
  - https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81%EB%B6%80%ED%8A%B8
  - 백기선

### 섹션 0. 1부 소개  
- 강좌소개  
- 강사소개  
- 강좌 노트  

### 섹션 1. 2부 스프링 부트 시작하기
- 스프링 부트 소개  
- 스프링 부트 시작하기  
- 스프링 부트 프로젝트 생성기  
- 스프링 부트 프로젝트 구조  

### 섹션 2. 3부 스프링 부트 원리
- 의존성 관리 이해
  - https://docs.spring.io/spring-boot/docs/3.1.3/reference/html/using.html#using.build-systems.dependency-management
- 의존성 관리 응용
- 자동 설정 이해
  - 1단계: @ComponentScan
    - @ComponentScan과 동일 package에 아래 annotation이 붙은 객체를 Bean으로 등록해준다.
      - @Component
      - @Configuration, @Repository, @Service @Controller @RestController
  - 2단계: @EnableAutoConfiguration
    - spring-boot-autoconfigure 라이브러리 내 spring.factories에 정의되어 있는 configuration 파일들을 읽고 조건에 따라 Bean을 등록해준다.
- 자동 설정 만들기 1부: Starter와 AutoConfigure
  - xxx-spring-boot-autoconfigurer 모듈: 자동 설정
  - xxx-spring-boot-starter 모듈: 필요한 의존성 정의
- 자동 설정 만들기 2부: @ConfigurationProperties
  - 덮어 쓰기 방지하기
    - autoconfigure에 @ConditionalOnMissingBean으로 선언되어 있어야 한다.
    - Bean을 직접 정의한다.
      - Bean 재정의 하지 않고 하는 방법
        - @ConfigurationProperties를 이용하여 원하는 값만 재설정한다. (by properties or yml 파일)
        - autoconfigure에는 @EnableConfigurationProperties를 붙이고 @Bean에서 해당 property 객체를 주입받아서 사용한다.
```
@Configurtion
@EnableConfigurationProperties(MyProperties.class)
public class MyAutoConfiguration {
  
  @Bean
  @ConditionalOnMissingBean
  public MyConfiguration myConfiguration(MyProperties properties) {
    MyConfiguration myConfiguration = new MyConfiguration();
    myConfiguration.setAAA(properties.getAAA());
    myConfiguration.setBBB(properties.getBBB());
    return myConfiguration;
  }
}
```
- 내장 웹 서버 이해  
- 내장 웹 서버 응용 1부 : 컨테이너와 포트  
- 내장 웹 서버 응용 2부 : HTTPS와 HTTP2  
- 톰캣 HTTP2  
- 독립적으로 실행 가능한 JAR  
- 스프링 부트 원리 정리  

### 섹션 3. 4부 스프링 부트 활용
- 스프링 부트 활용 소개  
- SpringApplication 1부  
- SpringApplication 2부 
  - ApplicationEvent 등록
    - public class SampleListener implements ApplicatinoListener<ApplicatinoStartingEvent>
    - public class SampleListener implements ApplicatinoListener<ApplicatinoStaredEvent>
  - WebApplicationType 설정
    - WebApplicationType.SERVLET
  - ApplicatinoArguments 사용하기
    - Application Argument : java -jar 실행 시 `--` 옵션으로 넘겨준 것
    - `-D` 옵션으로 넘겨준 값은 ApplicationArguments가 아니다. (VM Option)
  - application 실행한 후 뭔가 더 실행하고 싶을 때
    - ApplicationRunner 또는 CommandLineRunner
- 외부 설정 1부
  - https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#features.external-config
  - 사용할 수 있는 외부 설정
    - properties: Spring Boot가 읽어 들이는 파일 
    - yaml
    - Environment Variable
    - Command Line Argument
  - Property 우선 순위
    - 홈 디렉토리에 있는 spring-boot-dev-tools.properties
    - 테스트에 있는 @TestPropertySource
    - @SpringBootTest 애노테이션의 properties 애트리뷰트
    - Command Line Argument
    - SPRING_APPLICATION_JSON (환경 변수 또는 시스템 프로티)에 들어 있는 프로퍼티
    - ServletConfig 파라미터
    - ServletContext 파라미터
    - java:comp/env JNDI 애트리뷰트
    - System.getProperties() 자바 시스템 프로퍼티 `=> -D 옵션으로 설정한 VM Option도 System Property 이다.`
    - OS 환경 변수
    - RandomValuePropertySource
    - JAR 밖에 있는 특정 프로파일 용 application properties
    - JAR 안에 있는 특정 프로파일 용 application properties
    - JAR 밖에 있는 application properties
    - JAR 안에 있는 application properties
    - @PropertySource
    - 기본 프로퍼티 (SpringApplication.setDefaultProperties)
  - application.properties 우선 순위
    - file:./config/
    - file:./
    - classpath:/config/
    - classpath:/
- 외부 설정 2부 (1)
  - @ConfigurationProperties
    - 여러 properties를 묶어서 읽어 올 수 있도록 한다. 클래스를 선언한다. (ex MyProperties.class)
    - @Component를 붙여서 Spring Bean으로 등록한다.
  - @EnableConfigurationProperties(MyProperties.class)
    - ConfigurationProperties를 사용할 수 있도록 해준다. (기본으로 설정되어 있어서 별도로 선언해주지 않아도 된다.)
- 외부 설정 2부 (2)
- 프로파일  
- [[로깅]]  
  - 로깅 1부: 스프링 부트 기본 로거 설정  
  - 로깅 2부: 커스터마이징  
- 테스트  
- 테스트 유틸  
- Spring-Boot-Devtools  
- 스프링 웹 MVC 1부: 소개  
- 스프링 웹 MVC 2부: HttpMessageConverters  
- 스프링 웹 MVC 3부: ViewResolve  
- [[스프링 웹 MVC 4부: 정적 리소스 지원]]    
- 스프링 웹 MVC 5부: 웹JAR  
- 스프링 웹 MVC 6부: index 페이지와 파비콘  
- 스프링 웹 MVC 7부: Thymeleaf  
- 스프링 웹 MVC 8부: HtmlUnit  
- 스프링 웹 MVC 9부: ExceptionHandler  
- 스프링 웹 MVC 10부: Spring HATEOAS  
- 스프링 웹 MVC 11부: CORS  
- 스프링 데이터 1부: 소개  
- 스프링 데이터 2부: 인메모리 데이터베이스  
- 스프링 데이터 3부: MySQL  
- 스프링 데이터 4부: PostgreSQL  
- 스프링 데이터 5부: 스프링 데이터 JPA 소개  
- 스프링 데이터 6부: 스프링 데이터 JPA 연동  
- 스프링 데이터 7부: 데이터베이스 초기화  
- 스프링 데이터 8부: 데이터베이스 마이그레이션  
- 스프링 데이터 9부: Redis  
- 스프링 데이터 10부: MongoDB  
- 스프링 데이터 11부: Neo4j  
- 스프링 데이터 12부: 정리  
- [[스프링 시큐리티 1부: Starter-Security]]  
- 스프링 시큐리티 2부: 시큐리티 설정 커스터마이징  
- 스프링 REST 클라이언트 1부: RestTemplate과 WebClient  
- 스프링 REST 클라이언트 2부: 커스터마이징  
- 그밖에 다양한 기술 연동  

### 섹션 4. 5부 스프링 부트 운영  
- 스프링 부트 Actuator 1부: 소개  
- 스프링 부트 Actuator 2부: JMX와 HTTP  
- 스프링 부트 Actuator 3부: 스프링 부트 어드민  

### 섹션 5. 6부 마무리  
- 강의 마무리  
