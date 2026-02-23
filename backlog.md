# Repository Backlog

## Structure

Epics → Features → Issues

---

# EPIC 1 — Foundation & Infrastructure

## Features
- Project setup
- Auth & RBAC
- Base schema implementation

Key Issues:
- Backend initialization
- Frontend initialization
- JWT auth
- Role middleware
- Dataset locking

---

# EPIC 2 — Evaluation Run System

## Features
- Run lifecycle
- Model runner abstraction
- Async execution

Key Issues:
- evaluation_runs table
- outputs table
- Job queue integration
- Run APIs
- Retry logic

---

# EPIC 3 — Metrics Engine

## Features
- Metric registry
- Translation metrics
- Image metrics

Key Issues:
- BLEU implementation
- Embedding similarity
- CLIP similarity stub

---

# EPIC 4 — Review System

## Features
- Review backend
- Translation review UI
- Image review UI
- Review queue

Key Issues:
- reviews table
- Scoring validation
- Tagging UI
- Zoomable image viewer

---

# EPIC 5 — Aggregation & Regression

## Features
- Run aggregation
- Comparison engine
- Regression detection

Key Issues:
- Delta computation
- Threshold config
- Prompt-level diff view

---

# EPIC 6 — Reporting & Export

## Features
- CSV export
- Historical trend queries

---

# EPIC 7 — Hardening

## Features
- Audit logging
- DB indexing
- Table virtualization
- Structured logging

---

# EPIC 8 — Testing

## Features
- Backend unit tests
- Integration tests
- Frontend component tests

---

Total Estimated Issues: ~90

Ready for implementation tracking in GitHub / Jira / Linear.

