# Backend Product Requirements Document

## Product Name
LLM Evals Platform – Backend

---

## Purpose

Build a scalable backend system to:

- Execute evaluation runs
- Store model outputs
- Compute automated metrics
- Manage structured human reviews
- Detect regressions
- Enable run comparisons

---

## Core Components

1. API Layer
2. Evaluation Orchestrator
3. Model Execution Service
4. Metrics Engine
5. Review Management Service
6. Comparison & Regression Engine
7. Persistence Layer
8. Authentication & RBAC
9. Observability Layer

---

## Core Domain Entities

- Users
- Models
- Model Versions
- Datasets
- Dataset Versions
- Prompts
- Evaluation Runs
- Outputs
- Metric Results
- Reviews
- Run Aggregates
- Run Comparisons
- Audit Logs

---

## Evaluation Flow

1. Create dataset version (lock when ready)
2. Register model version
3. Trigger evaluation run
4. Execute prompts asynchronously
5. Store outputs
6. Compute metrics
7. Human review
8. Aggregate results
9. Compare runs

---

## Functional Requirements

### Evaluation Orchestrator
- Async execution
- Retry logic
- Partial failure handling
- Config snapshot storage
- Cancellation support

### Model Runner
- Provider abstraction
- Timeout handling
- Latency tracking
- Raw response storage

### Metrics Engine
Translation:
- BLEU
- Embedding similarity

Image:
- CLIP similarity
- Aesthetic scoring

Requirements:
- Modular registration
- Version tracking
- Reproducibility

### Review Management
- Multi-review support
- Score schema validation
- Tagging
- Audit history

### Comparison Engine
- Run-to-run delta computation
- Regression threshold enforcement
- Prompt-level differences
- Tag frequency comparison

---

## Non-Functional Requirements

- PostgreSQL as primary DB
- Async job queue
- S3-compatible object storage
- Role-based access control
- Structured logging
- Idempotent run triggers

---

## Scalability Targets

- 10k prompts per run
- 1M+ outputs across runs
- Concurrent reviewers supported

---

## Success Criteria

- Reproducible runs
- Reliable regression detection
- Stable async execution
- No data loss under concurrency

---

## Future Extensions

- Audio evaluation
- Video generation evaluation
- LLM-as-judge scoring
- Bias & fairness metrics
- CI/CD integration

