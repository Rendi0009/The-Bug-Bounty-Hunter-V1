---
name: pro-spring-security
description: Use as a defender-side reference when auditing Java/Spring targets — how Spring Security 6 works (filter chain, authentication providers, OAuth 2.0, JWT, ACLs) so misconfigurations and auth flaws can be spotted from the inside out.
---

# Pro Spring Security, 3rd Edition (Apress, 2024)

Massimo Nardone & Carlo Scarioni. 301 pages, 9 chapters. Book: `~/workspace/bug-bounty-reports/learning/pro-spring-security-3ed.pdf`. Source code on GitHub (Apress org). This is a **developer book about building secure Spring apps** — use it as a defender-side reference to understand how the framework is supposed to work, so you can recognize when a target deviates from it.

## Contents

1. **The Scope of Security** — network/OS/application layers; authentication, authorization, ACLs; what to secure.
2. **Introducing Spring Security** — where it fits, Spring Boot 3, Spring Framework 6 (JDK 17+ and Jakarta EE 9+ baseline), what's new in Spring Security 6.
3. **Setting up the Scene** — dev environment, first secured web app.
4. **Spring Security Architecture and Design** — the components at 10,000/1,000/100-foot views: the filter chain, authentication manager, providers, design patterns (Strategy, Decorator, SRP, DI).
5. **Web Security** — URL-level security, custom login form, Basic/Digest auth, Remember-Me, logout, session management.
6. **Alternative Authentication Providers** — LDAP (embedded too), X.509, OAuth 2.0, JWT, WebSocket, JAAS, CAS.
7. **Business Object Security with ACLs** — domain-object level authorization.
8. **OAuth 2.0 and Spring Security** — OAuth 2.0 security, integration, OAuth 2.0 Login.
9. **JWT Authentication** — REST APIs, JWT end to end.

## Key Spring Security 6 changes (vs 5)

- `WebSecurityConfigurerAdapter` deprecated → component-based config with a `SecurityFilterChain` bean.
- `authorizeRequests` deprecated → `authorizeHttpRequests`.
- `AntMatcher` / `MvcMatcher` / `RegexMatcher` deprecated → `requestMatchers` / `securityMatchers` for path-based access control.
- OAuth 2.0 and SAML 2.0 updates; Java 17 baseline, Jakarta namespace.

## How to use this for bounty hunting

When a target runs Spring Boot / Spring Security (common in enterprise Java apps), read the relevant chapter to know the **correct** configuration, then test for the deviation:

- **Ch. 4–5**: filter-chain ordering, `SecurityFilterChain` bean, URL rules (`requestMatchers`) — look for endpoints accidentally left public, ordering bugs where a permissive rule shadows a restrictive one, session fixation / Remember-Me misconfig.
- **Ch. 6 + 8**: OAuth 2.0 Login and provider integrations — classic OAuth flaws (redirect_uri validation, state handling, token leakage) and LDAP/X.509 misconfig.
- **Ch. 9**: JWT — alg confusion, missing signature verification, weak secrets, overly long-lived tokens, claims trusted without validation.
- **Ch. 7**: ACLs — object-level authorization gaps (the IDOR/BOLA family; pair with the `idor-to-bola-methodology` skill).
- Deprecated patterns (`WebSecurityConfigurerAdapter`, `authorizeRequests`, `antMatchers`) in a live app signal an old, possibly unmaintained security config — a good place to probe.

## Rules

- Reference book, not a target list. Never test a Spring app you don't own or that isn't explicitly in scope.
- A misconfiguration is only a finding if you can demonstrate the security impact (e.g., accessing a protected resource as an unauthorized user) — a deprecated API alone is not a vulnerability.
- The book teaches the framework's intended behaviour; always verify against the target's actual behaviour, since apps override defaults.
