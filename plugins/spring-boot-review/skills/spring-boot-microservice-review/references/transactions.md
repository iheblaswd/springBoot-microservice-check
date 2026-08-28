# Transaction Correctness

The rule: a transaction is a lock-holding, connection-holding scope. Wrong
placement silently gives you no atomicity; too-wide scope gives you pool
exhaustion and long lock waits under load. These bugs pass every unit test
and appear only in production.

## Checks

### T1. @Transactional on the service layer (MAJOR)
Not on controllers (holds the transaction across serialization), not on
repositories (Spring Data methods are already transactional; per-method repo
transactions give you N tiny transactions instead of one atomic unit).
A service method that performs two writes without @Transactional is a
BLOCKER: a crash between them leaves inconsistent data.

Bad:
```java
public void transfer(Long from, Long to, BigDecimal amount) {
    accountRepo.debit(from, amount);   // committed
    accountRepo.credit(to, amount);    // crash here => money vanished
}
```

Good:
```java
@Transactional
public void transfer(Long from, Long to, BigDecimal amount) {
    accountRepo.debit(from, amount);
    accountRepo.credit(to, amount);
}
```

### T2. Self-invocation does not start a transaction (BLOCKER when relied on)
`this.otherMethod()` bypasses the Spring proxy, so `@Transactional` on
`otherMethod` is ignored. Same trap for private or final methods. Fix: move
the method to another bean, or restructure so the entry point carries the
annotation.

```java
public void process(List<Item> items) {
    for (Item i : items) this.processOne(i); // @Transactional below is DEAD
}
@Transactional
public void processOne(Item i) { ... }
```

### T3. No external I/O inside a transaction (MAJOR)
HTTP calls, Kafka/RabbitMQ publishes, emails, file uploads inside
@Transactional hold a DB connection for the full call (pool exhaustion when
the remote is slow) and are not rolled back with the transaction (message
sent, insert rolled back => phantom event). Fix: do I/O after commit —
`@TransactionalEventListener(phase = AFTER_COMMIT)` or the outbox pattern
for messaging that must be atomic with the write.

### T4. readOnly = true for query methods (MINOR)
`@Transactional(readOnly = true)` on read paths skips dirty checking and can
route to replicas. Cheap win; flag services where every method writes the
default read-write transaction.

### T5. Checked exceptions do not roll back by default (MAJOR)
Spring rolls back on RuntimeException only. A `throws Exception` service
method that catches-and-rethrows checked exceptions commits half-done work.
Fix: use runtime exceptions, or `@Transactional(rollbackFor = Exception.class)`.

### T6. Catch-and-swallow inside a transaction (MAJOR)
Catching an exception from a repository call and continuing leaves the
transaction marked rollback-only; the eventual commit throws
`UnexpectedRollbackException` far from the real cause. Either let it
propagate or run the risky part in `REQUIRES_NEW`.

### T7. readOnly = true on a method that writes (BLOCKER)
`@Transactional(readOnly = true)` sets Hibernate's flush mode to MANUAL:
dirty-checked modifications inside the method are silently never flushed —
no exception, no UPDATE statement, the method "succeeds" and the data never
changes. Found weeks later as "the job ran but nothing happened". Check
every readOnly method for entity setters or save calls.

Bad:
```java
@Transactional(readOnly = true)
public void markReportsSent(String month) {
    invoiceRepo.findByMonth(month).forEach(i -> i.setReportSent(true)); // no UPDATE ever emitted
}
```

### T8. Proxy-bypassed REQUIRES_NEW and @Async (MAJOR, BLOCKER for audit trails)
The T2 mechanism applies to more than plain @Transactional: propagation
attributes and @Async only take effect through the Spring proxy.
- `this.recordAudit(...)` where recordAudit is `REQUIRES_NEW` silently joins
  the caller's transaction — audit rows vanish when the outer transaction
  rolls back, which is exactly when you need them.
- `this.refreshStats(...)` where refreshStats is `@Async` runs synchronously
  on the caller's thread — and inside the caller's transaction, holding its
  connection for the duration of the "background" work.
Also verify `@EnableAsync` exists somewhere when @Async is used at all;
without it the annotation is decoration.
