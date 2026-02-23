# LLM Evals Platform

## Overview

LLM Evals Platform is a structured evaluation system for assessing Large Language Model (LLM) outputs across two modalities:

- Language Translation
- Image Generation

The platform enables:

- Versioned dataset management
- Model version tracking
- Structured evaluation runs
- Automated metric computation
- Human review workflows
- Regression detection
- Run comparison and reporting

---

## Repository Structure

- `backend-prd.md` — Backend Product Requirements Document
- `frontend-prd.md` — Frontend Product Requirements Document
- `data-model.md` — Full relational data model specification
- `sprint-plan.md` — Phased implementation roadmap
- `backlog.md` — Epics, features, stories, and issue breakdown

---

## Core Principles

1. Reproducibility (versioned datasets & models)
2. Structured evaluation workflows
3. Human-in-the-loop review
4. Automated metrics as augmentation, not replacement
5. Regression detection as first-class feature
6. Extensibility to future modalities

---

## Target Users

- Admins: Manage datasets, models, runs, and users
- Reviewers: Score and tag outputs
- Viewers: View reports and comparisons

---

## Modalities Supported (v1)

### Translation
- Accuracy
- Fluency
- Terminology consistency
- Cultural appropriateness
- Style adherence

### Image Generation
- Prompt adherence
- Visual quality
- Anatomical correctness
- Style consistency
- Artifact detection

---

## High-Level Architecture

Frontend (Next.js)
↓
Backend API (TypeScript)
↓
PostgreSQL Database
↓
Object Storage (Images)
↓
Async Job Queue (Run Execution)

---

## Development Phases

1. Foundation & Infrastructure
2. Evaluation Engine Core
3. Metrics & Review System
4. Comparison & Regression Engine
5. Hardening & Optimization

---

## Status

This repository contains the complete product blueprint including:

- Backend PRD
- Frontend PRD
- Data Model Specification
- Sprint Plan
- Structured Backlog

Ready for implementation.