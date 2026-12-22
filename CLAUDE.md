# Project
Learning project: Spring Boot 4.1 orders API (Maven, H2, Caffeine cache).

# Commands
- Build and test: ./mvnw verify
- Run: ./mvnw spring-boot:run

# Conventions
- Package by domain: orders, products, users
- directory for controller to control input requests
- Constructor injection only
- Use DTOs at the API boundary; never expose entities
- Use records for DTOs
- Lombok: @Getter, @Setter, @RequiredArgsConstructor, @Slf4j; use @with wherever possible never @Data on JPA entities
- Validate all request input
- Add tests with every behavior change
- Schema changes go in Flyway migrations

# Security
- No secrets in code or config files
- Never log passwords, tokens or personal data
- H2 console stays disabled unless I ask for it

# How to work with me
- Show a plan before editing
- Keep changes small and explain trade-offs
- Ask before adding dependencies
- Leave authorization rules and module boundaries for me to write first