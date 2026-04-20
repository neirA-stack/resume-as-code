# Experience

<!-- EXAMPLE CONTENT — REPLACE with your own experience.
     This file is the canonical source `/generate-resume` reads when
     producing a tailored `.tex` in `resumes/YYYY/`. -->

---

## Acme Cloud | Senior Software Engineer, Platform
*San Francisco, CA | Jan 2022 – Present*

### Request Routing Service
- Built a distributed router handling 10M+ RPS at p99 <50ms using sharded consistent hashing and warm-start replication
- Adopted as the default ingress layer for all internal traffic
- Designed graceful failover via health-weighted shard rebalancing

### Kubernetes Migration
- Led migration of 40+ microservices from a monolithic deployment to a Kubernetes-based platform
- Cut mean deploy time from 25 min to 4 min
- Removed three classes of release-day outages via canary + automatic rollback tooling

### Authorization Policy Engine
- Designed a declarative authZ policy engine adopted across 12 teams
- Reduced per-team auth integration from ~2 weeks to under 1 day
- Added centralized audit logging consumed by security + compliance

### Mentorship & Team Leadership
- Mentored 3 junior engineers and 1 intern through project scoping and design review
- Co-authored the team's on-call handbook used across the platform org

---

## Startup Inc | Software Engineer
*Remote | Jun 2019 – Dec 2021*

### Billing Service
- Owned the billing service end-to-end (Go, PostgreSQL, third-party payment APIs)
- Handled $5M+ ARR across 18 months with zero revenue-losing incidents
- Designed the idempotency model for webhook processing

### Data Export Pipeline
- Built an event-export pipeline (Kafka + dbt) processing 500k events/day
- Unblocked the analytics team from a 2-week reporting backlog

---

## TechCo | Software Engineer Intern
*Seattle, WA | May 2018 – Aug 2018*

- Shipped an internal CLI tool (Python) for local environment setup, adopted by 30+ engineers across 3 teams
- Prototyped a regression-detection dashboard (React, D3) surfacing performance deltas per commit
