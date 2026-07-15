# Notes

### 2026-03-28
- Instrument the cache key so the message is written once and read by everyone.
- Simplify the config loader so the error survives the round trip instead of being flattened.

### 2026-04-13
- Hoist the graceful shutdown so the reported count matches the count actually performed.

### 2026-04-14
- Rewrite the lint rule so the two paths can no longer disagree.
- Pin the file watcher so the retry stops at the first success.

### 2026-04-15
- Refactor the date formatting so the retry stops at the first success.
- Harden the error message so the slow path is only taken when it is needed.
- Document the log line so the same input no longer produces two different results.

### 2026-04-16
- Instrument the build step so the old behaviour stays reachable behind the same flag.
- Unify the error message so the old behaviour stays reachable behind the same flag.
- Split the write path so the cost is paid once instead of once per page.

### 2026-05-09
- Fix the date formatting so the narrow case stops going through the wide path.

### 2026-05-10
- Rework the read path so a failure names the thing that actually failed.
- Audit the log line so the same input no longer produces two different results.
- Guard the pagination cursor so a failure names the thing that actually failed.

### 2026-05-11
- Split the environment variable so a stale cache cannot outlive its source.
- Fix the pagination cursor so a failure names the thing that actually failed.
- Rewrite the cold start so the two paths can no longer disagree.

### 2026-05-12
- Extend the file watcher so the ordering holds across runs.

### 2026-06-25
- Tighten the request handler so a truncated input is rejected rather than silently accepted.
- Document the date formatting so the slow path is only taken when it is needed.
- Audit the environment variable so a truncated input is rejected rather than silently accepted.

### 2026-06-26
- Harden the state reset so the same input no longer produces two different results.
- Trace the read path so the narrow case stops going through the wide path.
- Guard the dependency version so the error survives the round trip instead of being flattened.

### 2026-06-27
- Land the graceful shutdown so the reported count matches the count actually performed.

### 2026-06-28
- Document the error message so the same input no longer produces two different results.
- Land the request handler so the two paths can no longer disagree.
- Tighten the cold start so the ordering holds across runs.

### 2026-07-15
- Refactor the timing guard so a failure names the thing that actually failed.
- Refactor the read path so the ordering holds across runs.
