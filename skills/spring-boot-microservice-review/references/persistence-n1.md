# Persistence & N+1 Queries

The rule: JPA hides SQL, and what it hides is where services fall over. Every
check here is about knowing exactly how many queries a code path emits and
how many rows it can return. "Works on my machine" with 20 rows becomes an
outage at 200,000.

## Checks

### P1. N+1 on iterated lazy relations (MAJOR, BLOCKER on hot paths)
Iterating a collection of entities and touching a lazy relation emits one
query per row.

Bad (1 + N queries):
```java
List<Order> orders = orderRepo.findByStatus(OPEN);
return orders.stream()
    .map(o -> new OrderDto(o.getId(), o.getCustomer().getName())) // N queries
    .toList();
```

Good (1 query):
```java
@Query("select o from Order o join fetch o.customer where o.status = :status")
List<Order> findByStatusWithCustomer(OrderStatus status);
```
Alternatives: `@EntityGraph(attributePaths = "customer")`, or better, a
projection (P4). Do not "fix" with EAGER fetching (P2).

### P2. No FetchType.EAGER on associations (MAJOR)
EAGER is a global, unremovable join on every load of that entity, including
loads that never need the relation. Default everything to LAZY and fetch
explicitly per use case. (`@ManyToOne` is EAGER by default — flag it.)

### P3. Unbounded queries: pagination on anything that grows (MAJOR)
`findAll()` or `findByX` returning `List` on a table that grows without bound
will eventually OOM the service or saturate the DB. Repository methods on
growing tables take a `Pageable`. Also flag `findAll().stream().filter(...)`
— filtering in Java what SQL should filter.

### P4. Projections for read-only paths (MINOR)
Read endpoints that need 4 columns should not hydrate full entities with
dirty-checking overhead. Use interface/record projections or a DTO
constructor query.

### P5. spring.jpa.open-in-view=false (MAJOR)
Open-Session-In-View (the default!) keeps the DB connection open through view
rendering/serialization and masks lazy-loading bugs, which then surface as
connection-pool exhaustion under load. Set it false explicitly; fetch what a
use case needs inside the service.

### P6. Bulk writes use bulk operations (MAJOR)
Loops calling `save()` per row emit one INSERT/UPDATE each, plus a SELECT
when merging detached entities. Use `saveAll` with
`spring.jpa.properties.hibernate.jdbc.batch_size`, or modifying queries
(`@Modifying @Query("update ...")`) / JdbcTemplate batch for large volumes.

### P7. Missing indexes on queried columns (advisory)
When a repository queries by a column (`findByEmail`, join keys, status
filters), check the migration/DDL for a matching index. Phrase as a question
if migrations are not visible in the diff.

### P8. Optimistic locking on concurrently-updated aggregates (advisory)
Entities updated by concurrent users/processes (balances, stock, seats)
without `@Version` silently lose updates. Ask whether last-write-wins is
acceptable; if not, add `@Version`.

### P9. GenerationType.IDENTITY silently disables JDBC batching (MAJOR)
Hibernate must execute each INSERT immediately to obtain an IDENTITY id, so
`hibernate.jdbc.batch_size` is ignored for those entities: `saveAll` on an
IDENTITY entity degrades to row-by-row inserts while the config claims
batching. The config and the code each look correct alone — the bug is the
combination. For bulk-insert workloads use SEQUENCE with a pooled optimizer:
```java
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "invoice_seq")
@SequenceGenerator(name = "invoice_seq", allocationSize = 50)
private Long id;
```
