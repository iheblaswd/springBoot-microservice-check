# DTO vs Entity Hygiene

The rule: JPA entities are persistence objects. The moment one crosses the
service boundary — into a controller signature, a JSON response, or a message
payload — you have coupled your API contract to your database schema and
usually created lazy-loading serialization bugs on top.

## Checks

### D1. No @Entity in controller signatures or responses (BLOCKER)
Returning an entity serializes whatever the schema holds today — including
fields added later (a password hash, an internal flag) — and triggers
`LazyInitializationException` or accidental full-graph serialization on
lazy relations.

Bad:
```java
@GetMapping("/users/{id}")
public User get(@PathVariable Long id) {          // User is @Entity
    return userRepository.findById(id).orElseThrow();
}
```

Good:
```java
@GetMapping("/users/{id}")
public UserResponse get(@PathVariable Long id) {
    return userService.getUser(id);               // service maps to DTO
}

public record UserResponse(Long id, String name, String email) {
    static UserResponse from(User u) {
        return new UserResponse(u.getId(), u.getName(), u.getEmail());
    }
}
```

### D2. No @Entity accepted as request body (BLOCKER)
Binding a request body straight to an entity lets clients set any column —
`id`, `role`, `balance` — a mass-assignment vulnerability. Accept a request
DTO with exactly the fields a client may set.

### D3. Validation lives on request DTOs (MAJOR)
`@NotNull`, `@Size`, `@Email` belong on the request DTO with `@Valid` at the
controller. Validation annotations on entities fire at flush time — too late,
inside the transaction, producing 500s instead of 400s.

### D4. Mapping is explicit and lives in one place (MINOR)
Field-by-field copying scattered across controllers drifts. Use MapStruct or
a static factory method on the DTO (as in D1). Flag reflection-based mappers
(ModelMapper) in hot paths — silent field-name mismatches and poor
performance.

### D5. Records for DTOs (MINOR)
Java records are the natural DTO: immutable, compact, value-equal. Flag
mutable DTO classes with setters only when they invite bugs (e.g., a DTO
mutated after being handed to another thread or cached).

### D6. Do not expose entity IDs of other aggregates in write paths (MINOR)
Accepting `customerId` etc. is fine; accepting nested writable objects for
other aggregates (`order.customer.name`) invites accidental cascade updates.
Write paths reference other aggregates by ID only.
