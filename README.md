# Spring Boot Skills

Claude skills that make AI code review of **Java / Spring Boot microservices**
follow senior-level conventions.

## spring-boot-microservice-review

Install it, and every code review Claude does in your project checks:

| Area | What it catches |
|---|---|
| Architecture & layering | Business logic in controllers, controller→repository shortcuts, circular service deps |
| DTO / entity hygiene | Entities leaking into APIs, mass-assignment via entity request bodies, validation in the wrong layer |
| Transactions | Missing atomicity, the self-invocation trap, HTTP/Kafka calls inside transactions, rollback pitfalls |
| Persistence & N+1 | N+1 queries, EAGER fetching, unbounded queries, open-in-view, row-by-row bulk writes |
| Observability | Wide-open actuator, liveness/readiness mistakes, secrets in logs, missing central error handling |
| Container & config | Root containers, unlayered images, JVM memory vs pod limits, secrets in the repo, ddl-auto in prod |

Findings come ranked **BLOCKER / MAJOR / MINOR**, each with the file/line, the
production consequence, and a concrete fix — no style nitpicks.

## Install

**Claude Code / Claude desktop:**

```
/plugin marketplace add YOURUSER/springBoot-microservice-check
/plugin install spring-boot-review@spring-boot-skills
```

**Skills CLI:**

```
npx skills add YOURUSER/springBoot-microservice-check
```

Then just ask Claude to review your code:

> review this PR
> check OrderService before I deploy
> audit this Dockerfile

## Example finding

```
### 1. [BLOCKER] Entity returned from controller
- Where: UserController.java:34
- Problem: the JPA entity User is serialized directly as the API response.
- Why it matters: every column added to the schema becomes API surface
  (including passwordHash), and lazy relations throw
  LazyInitializationException in production.
- Fix: return a UserResponse record mapped in the service layer.
```

## Structure

```
.claude-plugin/marketplace.json        marketplace manifest
plugins/spring-boot-review/            the plugin
  skills/spring-boot-microservice-review/
    SKILL.md                           review method + output contract
    references/                        per-area checklists with bad/good code
```

## Contributing

Disagree with a rule, or want an area added (Spring Security, Kafka, testing)?
Open an issue — the checklist is meant to be argued with.

## License

MIT
