# Container, JVM & Configuration

The rule: the container image and config are code — reviewed with the same
rigor. Most "Java is slow in Kubernetes" and "the service OOMKilled again"
incidents are misconfigurations reviewable in the Dockerfile.

## Checks

### C1. Multi-stage build with layered jars (MAJOR)
Single-stage builds ship the JDK and source; unlayered fat jars re-upload
~80MB on every one-line change.

Good baseline:
```dockerfile
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN ./mvnw -q dependency:go-offline
COPY src src
RUN ./mvnw -q -DskipTests package && \
    java -Djarmode=tools -jar target/*.jar extract --layers --destination extracted

FROM eclipse-temurin:21-jre AS runtime
WORKDIR /app
RUN useradd -r -u 1001 appuser
USER 1001
COPY --from=build /app/extracted/dependencies/ ./
COPY --from=build /app/extracted/spring-boot-loader/ ./
COPY --from=build /app/extracted/snapshot-dependencies/ ./
COPY --from=build /app/extracted/application/ ./
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

### C2. Non-root user (BLOCKER)
No `USER` directive = root. A container escape or dependency RCE then owns
the node. Also required by most cluster security policies.

### C3. JVM respects container memory (MAJOR)
Modern JVMs detect container limits, but the default 25% MaxRAMPercentage
wastes the pod's memory. Set explicitly, leaving headroom for
metaspace/threads/off-heap:
```
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"
```
`-XX:+ExitOnOutOfMemoryError` matters: a post-OOM JVM limping along is worse
than a clean restart. Flag fixed `-Xmx` values that contradict k8s limits.

### C4. No secrets in the image or repo (BLOCKER)
Passwords/API keys/keystores in application.yml, Dockerfile ENV, or committed
.env files are permanently in git history and readable via `docker inspect`.
Secrets come from the environment at runtime (k8s Secrets, vault, cloud
secret managers):
```yaml
spring:
  datasource:
    password: ${DB_PASSWORD}
```
No default fallback (`:changeme`) for production credentials — fail fast.

### C5. Profiles: environment differences only in config (MAJOR)
`application.yml` = shared defaults; `application-<env>.yml` = per-env
overrides only (URLs, pool sizes, log levels). Flag `if (env.equals("prod"))`
logic in code, and any prod profile that changes behavior rather than
configuration. Local-only conveniences (H2, ddl-auto=update) live in a local
profile — `ddl-auto` on prod is `validate` (BLOCKER if `update`/`create`).

### C6. Graceful shutdown (MAJOR)
Rolling deploys kill in-flight requests without:
```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```
And the JVM must run as PID 1 or under an init that forwards SIGTERM — flag
`ENTRYPOINT sh -c "java ..."` (shell swallows signals; use exec form).

### C7. Pin base images (MINOR)
`FROM eclipse-temurin:latest` makes builds unreproducible. Pin at least
minor version; digest-pin for regulated environments.

### C8. Connection pool math across replicas (MAJOR when it overflows)
The number that matters is `maximum-pool-size x replica count (+ every other
service sharing the database)` vs the database's `max_connections`
(Postgres default: 100). A pool of 40 on 6 replicas is 240 connections —
fine per pod, connection-refused storms at deploy or scale-up. Do the
multiplication whenever both the pool size and the replica count are visible
in the diff; flag hand-raised pools (40+) without evidence of DB capacity.

### C9. Shutdown math: grace period vs drain time (MAJOR)
Graceful shutdown only works if the numbers line up:
`terminationGracePeriodSeconds` (k8s, default 30) must exceed
`spring.lifecycle.timeout-per-shutdown-phase` plus any preStop sleep.
A 10s grace period with a 30s shutdown phase means the kubelet SIGKILLs the
JVM mid-drain — graceful shutdown is configured everywhere and never
actually happens. Check the arithmetic whenever both values are visible;
having the settings present is not the same as having them consistent.
