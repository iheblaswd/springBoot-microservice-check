# Architecture & Layering

The rule behind every check here: dependencies point inward
(controller -> service -> repository), and each layer has one job. Violations
work fine in demos and rot into unmaintainable services within a year.

## Checks

### L1. No business logic in controllers (MAJOR)
Controllers translate HTTP to method calls and back. Conditionals implementing
business rules, calculations, or multi-step orchestration belong in a service.

Bad:
```java
@PostMapping("/orders")
public ResponseEntity<OrderDto> create(@RequestBody OrderRequest req) {
    if (req.getItems().isEmpty()) throw new BadRequestException("empty");
    BigDecimal total = req.getItems().stream()
        .map(i -> i.getPrice().multiply(BigDecimal.valueOf(i.getQty())))
        .reduce(BigDecimal.ZERO, BigDecimal::add);
    if (total.compareTo(LIMIT) > 0) { /* discount logic ... */ }
    return ResponseEntity.ok(orderService.save(req, total));
}
```

Good:
```java
@PostMapping("/orders")
public ResponseEntity<OrderDto> create(@Valid @RequestBody OrderRequest req) {
    return ResponseEntity.status(HttpStatus.CREATED)
        .body(orderService.createOrder(req));
}
```

### L2. Controllers never call repositories directly (MAJOR)
A controller calling a repository skips transaction boundaries, validation,
and business rules. Even for "simple reads", go through a service — the read
that stays simple is rare, and the exception you make today becomes the
pattern juniors copy tomorrow.

### L3. Services do not depend on web layer types (MAJOR)
`HttpServletRequest`, `ResponseEntity`, `@RequestParam` types, or security
context extraction inside a service couples it to HTTP and kills reusability
(schedulers, listeners, other services) and testability. Pass plain values or
command objects in; return domain results out.

### L4. Package by feature, not by layer (MINOR)
`com.acme.billing.invoice` containing controller+service+repo beats
`com.acme.controllers` with 40 controllers. Feature packages keep changes
local and make ownership visible. Flag layer-packaging only in new code or
when the user asks about structure — do not demand a big-bang reorg in a
review of a small diff.

### L5. One service, one reason to change (MINOR)
A `@Service` with 15+ public methods spanning unrelated use cases is a god
class. Suggest splitting along use-case lines when you see unrelated
concerns (e.g., invoicing + user preferences + email templating) in one class.

### L6. Circular dependencies between services (BLOCKER)
`AService` injecting `BService` while `BService` injects `AService`
(including via setter/field injection tricks or @Lazy) signals broken domain
boundaries and produces initialization-order bugs. Extract the shared logic
into a third component or invert with events.
