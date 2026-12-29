---
id: rb-cascade-containment
title: Containing a fan-out failure after Redis evictions
tags:
  - cascade
  - eviction
  - redis
  - retry
services:
  - redis-cache
actions:
  - id: enable_fallback_cache; label: Review simulated enable fallback cache; risk: low; reversible: true; blast_radius: redis-cache; expected: return to the pre-incident baseline
---

## Symptoms

Redis evictions climb first. Cache misses then increase work in auth, notifications and recommendations. By the time gateway latency peaks, the initiating signal may be several windows old.

## Investigation and response

Order the signals by first change and inspect retries on the dependent services. In the simulator, request approval to enable fallback caches while the working set recovers.

## Verify recovery

Check that dependent request rates and gateway latency settle. A quiet gateway alone is insufficient if cache misses and retries remain high.
