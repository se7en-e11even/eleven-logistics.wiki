# 이슈
msa 환경에서 인증/인가를 gateway에서 처리하므로 각 서비스에서는 spring-security 의존성을 제거하고 헤더에 사용자 정보를 사용 중 HttpServeltRequest 로 부터 헤더를 전달받지 못하는 문제가 발생함.

# 해결과정
Spring이 `AuditorAware`을 인스턴스화할 때, **`HttpServletRequest`가 아직 존재하지 않거나 빈으로 주입되지 않을 수도 있음**.
`HttpServletRequest`를 직접 주입받고 있기 때문에 **AuditorAware이 정상적으로 동작하지 않음.**
Spring이 현재 요청(HttpServletRequest)의 스레드를 관리하도록 하고, RequestContextHolder를 사용하여 스프링 Context에서 HttpServeletRequest를 받아오도록 변경.
@EnableJpaAuditing 애너테이션도 별도의 설정클래스로 분리하여 Config클래스를 별도로 구성하고, JpaAuditorAware 클래스는 별도의 @Component 빈으로 등록해 JPA 설정과 분리되도록 함.
auditorAwareRef 옵션을 활용해 Spring이 올바르게 AuditorAware를 구현한 빈을 찾도록 구성함.

# 결과
### AS IS

```java
@Configuration  
@EnableJpaAuditing  
@RequiredArgsConstructor  
public class JpaAuditorAware implements AuditorAware<String> {  
  
    private final HttpServletRequest request;  
  
    @Override  
    public Optional<String> getCurrentAuditor() {  
        log.info("getCurrentAuditor");  
        log.info("X-Username: {}", request.getHeader("X-Username"));  
        return Optional.ofNullable(request.getHeader("X-Username"));  
    }  
}
```

### TO BE

```java
@Configuration
@EnableJpaAuditing(auditorAwareRef = "jpaAuditorAware")
public class JpaConfig {
}

@Slf4j(topic = "JpaAuditor")
@Component
public class JpaAuditorAware implements AuditorAware<String> {

    @Override
    public Optional<String> getCurrentAuditor() {
        ServletRequestAttributes attributes = 
            (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();

        if (attributes == null) {
            return Optional.empty();
        }

        HttpServletRequest request = attributes.getRequest();
        String username = request.getHeader("X-Username");
        return Optional.ofNullable(username);
    }
}
```
