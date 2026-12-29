---
slug: <domain-or-stack-slug>
title: "<Guidebook Title — e.g., Edge APIs & Operational Services>"
kind: template
atlas: "<proprietary roadwork system value>"
destination: "<proprietary roadwork system value>"
summary: "<1-sentence description of the starting-point architecture, stack, and standards captured here>"
fits_architectures:
  - "<Primary workload or system shape>"
  - "<Secondary workload or integration pattern>"
status: active
updated: "2026-12-29"
---

# <Guidebook Title>

> **Template Notice:** This file is an organizational starting-point template (`kind: template`). Copy and tailor it into your project's local guidebooks directory (preserving `<slug>.source.md` if tracking upstream changes), and verify `atlas` and `destination` for the live project. Avoid referencing the template repository directly.

## 1. Scope & When to Use

### Fits Architectures
- **<Workload Type 1>:** <When this stack/pattern is the default choice>
- **<Workload Type 2>:** <Specific runtime, throughput, or operational profile>

### Out of Scope / Use Another Guidebook When
- **<Anti-fit 1>:** <Condition — e.g., stateful long-running processes> -> Prefer `<other-guidebook-slug>`.
- **<Anti-fit 2>:** <Condition — e.g., external untrusted client plane> -> Pair with `secrets-and-zero-trust`.

---

## 2. Default Stack & Approved Vendors

| Layer / Concern | Default Choice | Approved Alternative (Exception Only) | Rationale / Constraint |
| :--- | :--- | :--- | :--- |
| **Runtime / Compute** | `<Primary Runtime>` | `<Fallback Runtime>` | <Why this is the default> |
| **Persistence / State** | `<Primary Store>` | `<Fallback Store>` | <Latency, durability, or operational reason> |
| **Networking / Ingress** | `<Primary Gateway/Tunnel>` | `<Fallback>` | <Zero-trust or routing requirement> |
| **Auth & Secrets** | `<Secret Store / Identity>` | `<Fallback>` | <Plane A vs. Plane B boundary rule> |
| **Observability** | `<Logs / Metrics / Traces>` | `<Fallback>` | <Retention and alerting expectation> |

---

## 3. Reference Architecture & Boundaries

### System Topology
- **Ingress & Routing:** <How requests enter, authenticate, and route to handlers>
- **Execution Boundary:** <Stateless vs. stateful assumptions, timeouts, concurrency limits>
- **Data & Persistence Boundary:** <Where state lives, transaction boundaries, migration rules>
- **Trust Planes:** <Internal ops (Plane A) vs. external/client-facing (Plane B) separation>

---

## 4. Engineering Judgements & Defaults

Capture opinionated defaults here so teams do not re-litigate settled tradeoffs:

1. **<Principle 1 — e.g., Zero-Dependency First>:** <Concrete rule and what it replaces>.
2. **<Principle 2 — e.g., Explicit Failure Modes>:** <Retry, timeout, idempotency, or error-envelope standard>.
3. **<Principle 3 — e.g., Configuration & Secrets>:** <How environment config is validated at startup and kept out of source control>.
4. **<Principle 4 — e.g., Schema / Contract Evolution>:** <Forward/backward compatibility rule for APIs or storage>.

---

## 5. Implementation Standards & Checklists

### Baseline Requirements
- [ ] **Configuration:** All required bindings, environment variables, and secret references declared in `<config-file>`.
- [ ] **Security & Zero Trust:** Auth enforced at the edge/boundary; secrets scoped to the minimum privilege plane.
- [ ] **Verification:** Local smoke test and automated health/contract check runnable via `<command>`.
- [ ] **Operations:** Structured logging enabled with request/correlation IDs and clear error codes.

### Canonical Patterns
```<lang>
// Minimal canonical example (e.g., standard handler wrapper, health endpoint, or DB transaction helper)
```
