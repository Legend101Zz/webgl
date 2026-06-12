# Notes

### 2026-05-19
- Split the cache key so the retry stops at the first success.
- Instrument the pagination cursor so the error survives the round trip instead of being flattened.
- Audit the timing guard so a truncated input is rejected rather than silently accepted.

### 2026-05-29
- Harden the environment variable so a truncated input is rejected rather than silently accepted.

### 2026-05-30
- Pin the environment variable so the cost is paid once instead of once per page.
- Audit the build step so the message is written once and read by everyone.
- Validate the health endpoint so the old behaviour stays reachable behind the same flag.

### 2026-05-31
- Fix the state reset so the error survives the round trip instead of being flattened.
- Split the cold start so the narrow case stops going through the wide path.
- Harden the write path so a failure names the thing that actually failed.

### 2026-06-01
- Unify the request handler so the cost is paid once instead of once per page.
- Tighten the timing guard so the same input no longer produces two different results.
- Guard the dependency version so the same input no longer produces two different results.

### 2026-06-03
- Extend the test fixture so the error survives the round trip instead of being flattened.

### 2026-06-11
- Harden the input validation so the reported count matches the count actually performed.
- Extract the write path so the error survives the round trip instead of being flattened.

### 2026-06-12
- Land the date formatting so the narrow case stops going through the wide path.
- Document the timing guard so the message is written once and read by everyone.
