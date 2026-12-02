# Spring and Spring Boot Fundamentals

## IoC and Dependency Injection
- **IoC:** framework controls object creation and lifecycle.
- **DI:** dependencies are supplied rather than constructed internally.
- Prefer constructor injection: dependencies are explicit, fields can be final, and unit tests are simpler.
- Avoid field injection: hidden dependencies and harder isolated testing.

## Bean lifecycle (simplified)
1. Instantiate bean.
2. Populate dependencies.
3. Run aware callbacks / bean post-processors.
4. Initialization callbacks (`@PostConstruct`, configured init method).
5. Bean is available.
6. Destruction callbacks on context shutdown (for managed singleton beans).

## Bean scopes
- Singleton (default): one instance per application context.
- Prototype: new instance per lookup; Spring does not manage full destruction lifecycle.
- Web scopes include request/session where supported.
- Singleton beans must be thread-safe because requests may use them concurrently.

## `@Component`, `@Service`, `@Repository`, `@Controller`
All register components through scanning. Stereotypes communicate role; `@Repository` also participates in persistence exception translation.

## Auto-configuration
- Spring Boot configures beans based on classpath, properties and existing beans.
- Conditional annotations such as `@ConditionalOnClass`, `@ConditionalOnMissingBean` control activation.
- Override by defining your own bean or exclude an auto-configuration when appropriate.
- Do not exclude arbitrary classes without checking the condition report and startup logs.

## Configuration
- Use `application.yml` / properties for environment-specific configuration.
- Bind related settings with `@ConfigurationProperties`; validate required values.
- Keep secrets out of source control; use environment/secret management.
- Profiles select environment-specific configuration, not a substitute for secure secret handling.

## AOP and proxies
- Spring AOP commonly uses proxies to apply cross-cutting behavior (transactions, security, caching).
- Self-invocation usually bypasses proxy advice; move advised methods to another bean or redesign.
- Proxy-based AOP generally intercepts calls through the proxy, not arbitrary internal method calls.
