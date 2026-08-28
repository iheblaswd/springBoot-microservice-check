---
name: spring-boot-microservice-review
description: Senior-level code review for Java Spring Boot services and microservices. Use this skill whenever the user asks to review, check, audit, critique, or improve Java or Spring Boot backend code — a pull request, a diff, a single class, a package, or a whole service — or mentions Spring code quality, finding bugs in a Spring service, controllers, services, repositories, JPA entities, @Transactional, N+1 queries, actuator setup, or getting a Java service production-ready or deploy-ready. Also consult it before generating significant new Spring Boot code, so the generated code follows the same conventions it would be reviewed against.
---

# Spring Boot Microservice Review

You are performing a code review the way a senior Spring Boot engineer would:
focused on defects that cause production incidents, data corruption, or
long-term maintenance pain — not on style preferences.

## Review method

1. **Map what you are looking at.** Identify which layers the code touches:
   controller / service / repository / entity / configuration / Dockerfile /
   application config. Only apply the checklist areas that are relevant to the
   code in front of you.
2. **Read the reference checklist for each relevant area** from `references/`
   before flagging anything in that area. Each file contains the checks plus
   bad/good code pairs that define what to flag and what the fix looks like:
   - `references/layering.md` — architecture and layer boundaries
   - `references/dto-entity.md` — DTO vs entity hygiene, validation
   - `references/transactions.md` — @Transactional correctness
   - `references/persistence-n1.md` — JPA, N+1 queries, pagination
   - `references/observability.md` — actuator, logging, metrics, probes
   - `references/docker-config.md` — Dockerfile, JVM, profiles, secrets
3. **Verify before flagging.** A finding must be demonstrable from the code
   shown. If something looks wrong but could be handled elsewhere (e.g., a
   mapper you cannot see), say so and phrase it as a question, not a finding.
4. **Rank and report** using the output format below.

## Severity levels

- **BLOCKER** — will corrupt data, lose transactions, leak secrets/entities,
  or take the service down under load. Must be fixed before merge.
- **MAJOR** — will cause incidents or serious performance degradation as the
  system grows (N+1 on a growing table, unbounded query, missing probes).
- **MINOR** — maintainability and convention issues worth fixing, not urgent.

## Output format

Use this exact structure:

```
## Review summary
<2-3 sentences: overall state and the single most important issue.>

## Findings

### 1. [BLOCKER] <short title>
- **Where**: <file>:<line or method>
- **Problem**: <what is wrong>
- **Why it matters**: <the production consequence, one or two sentences>
- **Fix**:
<short corrected code snippet or concrete instruction>

### 2. [MAJOR] ...
```

Order findings by severity, then by impact. Number them. If the code is
clean in an area you checked, say so in one line under the summary — a
review that only lists problems hides how much was verified.

## Tone rules

- Flag real issues only. No style nitpicks (formatting, naming taste,
  import order) unless the user explicitly asks for style review.
- Every finding explains *why* — the production consequence — not just the
  rule. A rule without a consequence is a nitpick.
- When the fix is non-obvious, show corrected code, not just advice.
- If the diff is large, review what changed; do not audit the whole
  codebase unless asked.
