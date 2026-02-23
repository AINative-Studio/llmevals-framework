# Data Model Specification

## Database
Primary: PostgreSQL
Object Storage: S3-compatible (images)

---

## Core Tables

### users
- id (UUID, PK)
- email (unique)
- name
- role (admin, reviewer, viewer)
- is_active
- created_at
- updated_at

### models
- id
- name
- modality (translation, image)
- provider
- is_archived
- created_at

### model_versions
- id
- model_id (FK)
- version_label
- config (JSONB)
- is_active
- created_at

### datasets
- id
- name
- modality
- description
- created_at

### dataset_versions
- id
- dataset_id (FK)
- version_number
- is_locked
- created_at

### prompts
- id
- dataset_version_id (FK)
- modality
- payload (JSONB)
- external_id
- created_at

---

## Evaluation Tables

### evaluation_runs
- id
- dataset_version_id (FK)
- model_version_id (FK)
- status
- triggered_by
- config_snapshot
- started_at
- completed_at

### outputs
- id
- evaluation_run_id (FK)
- prompt_id (FK)
- raw_output (JSONB)
- latency_ms
- status
- error_message
- created_at

### metric_results
- id
- output_id (FK)
- metric_name
- metric_version
- metric_value
- metadata
- created_at

### reviews
- id
- output_id (FK)
- reviewer_id (FK)
- scores (JSONB)
- tags (TEXT[])
- notes
- review_status
- created_at
- updated_at

---

## Aggregation & Comparison

### run_aggregates
- evaluation_run_id (PK)
- aggregate_scores (JSONB)
- tag_distribution (JSONB)
- computed_at

### run_comparisons
- id
- baseline_run_id
- candidate_run_id
- summary_delta (JSONB)
- regression_flags (JSONB)
- created_at

---

## Audit

### audit_logs
- id
- entity_type
- entity_id
- action
- performed_by
- changes (JSONB)
- created_at

---

## Data Integrity Rules

- Locked dataset versions are immutable
- Completed runs are immutable
- Unique (evaluation_run_id, prompt_id)
- Unique (output_id, reviewer_id)

---

## Scaling Considerations

- Index evaluation_run_id on outputs
- GIN index on review tags
- Optional partitioning for large output tables

---

## Extensibility

- Add judge_scores table for LLM-as-judge
- Add fairness_metrics table
- Support additional modalities via modality enum

