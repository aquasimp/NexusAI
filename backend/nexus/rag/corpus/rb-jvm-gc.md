---
id: rb-jvm-gc
title: Distinguishing sustained heap growth from a traffic burst
tags:
  - heap
  - gc
  - cache
services:
  - recommendation-service
actions:
  - id: restart_workload; label: Review simulated restart workload; risk: low; reversible: true; blast_radius: recommendation-service; expected: return to the pre-incident baseline
---

## Symptoms

The recommendation cache keeps growing after request volume settles. Look for increasingly frequent pauses, a rising memory floor after collection and restarts. A single spike is weak evidence.

## Investigation and response

Compare memory and request rate in two windows. In the simulation, request a rolling restart of the affected workload if the memory floor keeps rising. Capture the trend before the restart resets it.

## Verify recovery

Confirm the memory floor and response times fall. A restart buys time. If the same slope returns, record the unbounded cache as an unresolved cause and review eviction limits.
