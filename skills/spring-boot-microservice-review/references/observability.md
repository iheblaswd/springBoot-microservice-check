# Observability & Production Readiness

The rule: a service that cannot be observed cannot be operated. These checks
are what separates "runs in the demo" from "3 a.m. incident resolved in 10
minutes". Most also matter for security: the actuator is a common breach
vector when left open.

## Checks

### O1. Actuator exposure is an allowlist (BLOCKER when wide open)
`management.endpoints.web.exposure.include=*` exposes heapdump (memory
contents incl. secrets), env (config incl. credentials), and shutdown.

Good baseline:
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true
      show-details: when-authorized
```
Anything beyond that list is secured behind auth or bound to a separate
management port not exposed by the ingress.

### O2. Liveness and readiness are distinct (MAJOR on k8s)
Kubernetes killing a pod because a DB hiccup failed the liveness probe turns
a dependency blip into a restart storm. Liveness = "process is alive"
(`/actuator/health/liveness`, no external deps). Readiness = "can take
traffic" (`/actuator/health/readiness`, includes critical deps). Flag k8s
manifests pointing liveness at plain `/actuator/health`.

### O3. Structured logging with correlation (MAJOR)
Production logs are queried by machines. JSON logs (logstash encoder or
Boot 3.4+ `logging.structured.format.console=ecs`) with a correlation/trace
id on every line (Micrometer Tracing). Flag: multi-line hand-formatted logs,
`System.out.println`, and logging in a request path without any trace
context.

### O4. No sensitive data in logs (BLOCKER)
Passwords, tokens, full card/IBAN numbers, full request bodies of auth
endpoints. Flag `log.info("payload: {}", request)` on anything that can
carry credentials or personal data.

### O5. Log levels carry meaning (MINOR)
ERROR = a human should look; WARN = degraded but handled; INFO = business
events; DEBUG = diagnosis. Flag ERROR-level logging of expected conditions
(validation failures, 404s) — it trains operators to ignore ERROR.

### O6. Metrics on business-critical operations (MINOR)
Micrometer `@Timed`/`Counter` on the operations the business would page on
(orders created, payments failed) — not just the auto-instrumented HTTP
layer. Flag their absence in services with clear business-critical paths.

### O7. Exceptions are handled once, centrally (MAJOR)
A `@RestControllerAdvice` maps exceptions to problem-detail responses
(Boot 3: `spring.mvc.problemdetails.enabled=true`). Flag per-controller
try/catch that returns hand-built error bodies, catch blocks that log and
return null, and stack traces serialized into HTTP responses (information
disclosure).

### O8. Probe tuning vs JVM startup time (MAJOR)
A Spring Boot + JPA service routinely takes 20-60s to boot. A liveness probe
with a small initialDelay and failureThreshold (e.g. delay 5s, threshold 1)
kills the pod before startup completes — a CrashLoopBackOff that looks like
an application bug and can take a whole rollout down. Use a startupProbe to
cover boot, keep liveness thresholds forgiving (failureThreshold >= 3), and
check the actual numbers against the service's real startup time; the probe
endpoint being correct (O2) does not make the timing correct.
