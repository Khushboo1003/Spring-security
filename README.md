# Spring Security

Implementation of Spring Security usages - A comprehensive learning guide for securing Spring applications.

## Table of Contents

1. [Core Concepts](#core-concepts)
2. [Authentication](#authentication)
3. [Authorization](#authorization)
4. [Configuration](#configuration)
5. [Advanced Topics](#advanced-topics)
6. [Best Practices](#best-practices)
7. [Resources](#resources)

---

## Core Concepts

### Understanding Spring Security Architecture

- **Security Context**: Holder for security information
  - `SecurityContextHolder` - Central storage for the security context
  - Thread-local storage pattern
  
- **Authentication**: Proving user identity
  - Principal (user identity)
  - Credentials (password, tokens)
  
- **Authorization**: Deciding what authenticated users can do
  - Role-based access control (RBAC)
  - Permission-based access control
  
- **Filter Chain**: Request filtering mechanism
  - `SecurityFilterChain` - Chain of security filters
  - Filter order and execution flow

---

## Authentication

### 1. **User Details & Authentication Provider**
- [ ] Implement `UserDetailsService` interface
- [ ] Create custom `User` entity/POJO
- [ ] Implement `AuthenticationProvider`
- [ ] Work with `Authentication` interface
- [ ] Understand `UserDetails` contract

### 2. **Password Encoding**
- [ ] `PasswordEncoder` interface
- [ ] `BCryptPasswordEncoder` implementation
- [ ] `NoOpPasswordEncoder` (only for testing)
- [ ] `StandardPasswordEncoder`
- [ ] `Pbkdf2PasswordEncoder`
- [ ] `Argon2PasswordEncoder`
- [ ] Password hashing strategies

### 3. **In-Memory Authentication**
- [ ] Configure users in memory using `InMemoryUserDetailsManager`
- [ ] Set roles and authorities
- [ ] Password encoding in configuration

### 4. **JDBC/Database Authentication**
- [ ] Query-based user loading
- [ ] Custom schema configuration
- [ ] Authority query configuration
- [ ] Spring Security default schema setup
- [ ] `JdbcUserDetailsManager`

### 5. **HTTP Basic Authentication**
- [ ] Enable HTTP Basic auth
- [ ] Request/Response headers
- [ ] Realm configuration
- [ ] Client-side implementation

### 6. **Form-Based Authentication**
- [ ] Login form configuration
- [ ] `UsernamePasswordAuthenticationFilter`
- [ ] Form login processing
- [ ] Logout configuration
- [ ] Remember-me functionality

### 7. **OAuth 2.0**
- [ ] Authorization Code Flow
- [ ] Resource Owner Password Credentials Flow
- [ ] Client Credentials Flow
- [ ] Implicit Flow
- [ ] Refresh Token implementation
- [ ] `OAuth2AuthenticationManager`

### 8. **JWT (JSON Web Tokens)**
- [ ] JWT structure (Header, Payload, Signature)
- [ ] Token generation and validation
- [ ] Custom JWT filters
- [ ] Token refresh strategy
- [ ] Token expiration handling
- [ ] Storing JWT securely

### 9. **LDAP Authentication**
- [ ] LDAP server configuration
- [ ] User binding process
- [ ] Authority mapping
- [ ] `LdapAuthenticationProvider`

### 10. **OpenID Connect**
- [ ] OpenID Connect protocol basics
- [ ] ID Token validation
- [ ] User info endpoint integration
- [ ] Hybrid flow implementation

### 11. **Multi-Factor Authentication (MFA)**
- [ ] OTP (One-Time Password) implementation
- [ ] SMS/Email verification
- [ ] Backup codes
- [ ] TOTP (Time-based OTP) using Google Authenticator

### 12. **Social Login Integration**
- [ ] Google OAuth
- [ ] Facebook OAuth
- [ ] GitHub OAuth
- [ ] Spring Security OAuth2Client

---

## Authorization

### 1. **Roles and Authorities**
- [ ] Understand difference between Roles and Authorities
- [ ] `GrantedAuthority` interface
- [ ] Role hierarchy
- [ ] Authority naming conventions (ROLE_ prefix)

### 2. **Method-Level Security**
- [ ] `@Secured` annotation
- [ ] `@PreAuthorize` annotation
- [ ] `@PostAuthorize` annotation
- [ ] `@PreFilter` annotation
- [ ] `@PostFilter` annotation
- [ ] Enable method security via `@EnableGlobalMethodSecurity`
- [ ] SpEL (Spring Expression Language) in annotations

### 3. **URL/Endpoint Security**
- [ ] Configuring endpoint access rules
- [ ] Ant path matching
- [ ] Regex path matching
- [ ] Role-based endpoint access
- [ ] Authority-based endpoint access
- [ ] `permitAll()`, `denyAll()`, `authenticated()`
- [ ] `hasRole()`, `hasAuthority()`, `hasAnyRole()`

### 4. **Access Control Lists (ACL)**
- [ ] Introduction to ACL
- [ ] ACL configuration
- [ ] Object identity and ACL entries
- [ ] Permission evaluation
- [ ] Domain object security

### 5. **Custom Authorization Logic**
- [ ] Custom `AuthorizationManager`
- [ ] Custom voters in voting-based system
- [ ] Creating custom authorization annotations
- [ ] Dynamic authorization rules

### 6. **CORS (Cross-Origin Resource Sharing)**
- [ ] CORS configuration
- [ ] Preflight requests handling
- [ ] Allowed origins, methods, headers
- [ ] Credentials handling in CORS

### 7. **CSRF (Cross-Site Request Forgery) Protection**
- [ ] CSRF token generation and validation
- [ ] Token storage strategies
- [ ] Cookie vs Session token
- [ ] Disabling CSRF when needed (e.g., stateless APIs)
- [ ] SameSite cookie attribute

---

## Configuration

### 1. **SecurityFilterChain Configuration**
- [ ] Multiple filter chains
- [ ] Order of filter chains
- [ ] Request matching with `RequestMatcher`
- [ ] Custom filter chain configuration

### 2. **Custom Filters**
- [ ] Extending `OncePerRequestFilter`
- [ ] Extending `GenericFilterBean`
- [ ] Filter ordering and placement in chain
- [ ] Custom authentication filters

### 3. **Exception Handling**
- [ ] `AuthenticationEntryPoint` configuration
- [ ] `AccessDeniedHandler` configuration
- [ ] Custom exception handlers
- [ ] Exception translation filter

### 4. **Session Management**
- [ ] Session creation policy
- [ ] Session timeout configuration
- [ ] Concurrent session control
- [ ] Session fixation protection
- [ ] Session persistence

### 5. **Security Headers**
- [ ] `X-Frame-Options` (Clickjacking protection)
- [ ] `X-Content-Type-Options`
- [ ] `X-XSS-Protection`
- [ ] `Strict-Transport-Security` (HSTS)
- [ ] `Content-Security-Policy` (CSP)
- [ ] `Referrer-Policy`

### 6. **WebSecurityCustomizer**
- [ ] Ignoring certain paths from security filters
- [ ] Custom web security configuration
- [ ] Request matcher customization

---

## Advanced Topics

### 1. **OAuth2 Resource Server**
- [ ] JWT bearer token validation
- [ ] Opaque token introspection
- [ ] Custom token validation
- [ ] Scope-based authorization

### 2. **OAuth2 Authorization Server**
- [ ] Token endpoint configuration
- [ ] Authorization endpoint configuration
- [ ] Token generation and revocation
- [ ] Client authentication
- [ ] Grant type configuration

### 3. **Reactive Security (WebFlux)**
- [ ] Reactive authentication in WebFlux
- [ ] Reactive authorization
- [ ] Non-blocking filter chains
- [ ] Reactive context propagation

### 4. **Federated Identity**
- [ ] SAML 2.0 implementation
- [ ] Identity Provider (IdP) configuration
- [ ] Service Provider (SP) configuration
- [ ] Single Sign-On (SSO)

### 5. **Audit and Logging**
- [ ] Security event logging
- [ ] Authentication/Authorization event capture
- [ ] `AuthenticationAuditListener`
- [ ] Custom audit logging

### 6. **Test Security**
- [ ] `@WithMockUser` annotation
- [ ] `@WithUserDetails` annotation
- [ ] `SecurityMockMvcRequestPostProcessor`
- [ ] Testing secured endpoints
- [ ] Testing method-level security

### 7. **Internationalization (i18n) in Security**
- [ ] Locale-specific error messages
- [ ] Message source configuration
- [ ] Translating security messages

### 8. **Rate Limiting and Throttling**
- [ ] Request rate limiting
- [ ] Login attempt throttling
- [ ] Custom throttling logic
- [ ] Integration with security filters

---

## Best Practices

- ✅ Always hash passwords using strong algorithms (BCrypt, Argon2)
- ✅ Use HTTPS for all communication
- ✅ Implement CSRF protection for state-changing operations
- ✅ Apply principle of least privilege (minimal required permissions)
- ✅ Use strong authentication mechanisms (avoid plaintext passwords)
- ✅ Implement proper session management
- ✅ Regular security audits and updates
- ✅ Secure sensitive information in configuration (use environment variables)
- ✅ Implement logging for security events
- ✅ Test security configurations thoroughly
- ✅ Keep Spring Security and dependencies updated
- ✅ Use Security headers to prevent common attacks
- ✅ Implement rate limiting for sensitive endpoints
- ✅ Validate and sanitize all user inputs
- ✅ Use parameterized queries to prevent SQL injection
- ✅ Implement proper error handling without exposing sensitive details

---

## Resources

### Official Documentation
- [Spring Security Official Documentation](https://spring.io/projects/spring-security)
- [Spring Security API Reference](https://docs.spring.io/spring-security/reference/)

### Books
- *Spring Security in Action* by Laurențiu Spilcă

### Online Courses
- Spring Security tutorials on Baeldung
- Spring Academy courses

### Community
- Stack Overflow (spring-security tag)
- GitHub Spring Security Issues
- Spring Community Forums

---

## Getting Started

To use this repository for learning:

1. Clone the repository
2. Explore each security feature implementation
3. Run examples and test cases
4. Modify configurations to understand behavior changes
5. Implement custom examples for your use case

---

**Last Updated**: June 2026

Happy Learning! 🔐
