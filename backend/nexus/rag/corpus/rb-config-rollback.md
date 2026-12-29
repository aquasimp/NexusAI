---
id: rb-config-rollback
title: Gateway route and schema regressions
tags:
  - routing
  - config
  - schema
services:
  - api-gateway
actions:
  - id: rollback_deploy; label: Review simulated rollback deploy; risk: medium; reversible: true; blast_radius: api-gateway; expected: return to the pre-incident baseline
---

## Symptoms

The gateway begins rejecting valid requests at a configuration change. Compare 5xx responses with CPU, upstream latency and request volume. Flat resource usage distinguishes this case from saturation.

## Investigation and response

Check that the failing routes share the changed schema and upstream services remain healthy. Request a rollback of the simulated gateway configuration after reviewing the deployment marker.

## Verify recovery

Check the status codes of the same request mix after rollback. If response times rose before errors appeared, inspect downstream dependencies instead.
