# Notes

### 2026-03-28
- Instrument the cache key so the message is written once and read by everyone.
- Simplify the config loader so the error survives the round trip instead of being flattened.

### 2026-04-13
- Hoist the graceful shutdown so the reported count matches the count actually performed.

### 2026-04-14
- Rewrite the lint rule so the two paths can no longer disagree.
- Pin the file watcher so the retry stops at the first success.
