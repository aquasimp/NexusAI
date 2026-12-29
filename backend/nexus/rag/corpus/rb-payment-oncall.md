---
id: rb-payment-oncall
title: Payment service regression after a deployment
tags:
  - deploy
  - payments
  - regression
services:
  - payment-service
actions:
  - id: rollback_deploy; label: Review simulated rollback deploy; risk: medium; reversible: true; blast_radius: payment-service; expected: return to the pre-incident baseline
---

## Symptoms

Compare the first failing payment requests with the release marker. A jump in both latency and errors at rollout suggests a regression. Check the dependency graph for a healthy payment provider before attributing the fault to the release.

## Investigation and response

In the simulator, compare pre-release and post-release windows and inspect repeated database calls. Request approval to roll back only the payment deployment if the onset matches the release.

## Verify recovery

Watch payment errors and p95 latency together. If failures continue while provider timeouts rise, inspect the external dependency scenario before repeating the rollback.
