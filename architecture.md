# Architecture Overview

## Part 1: Request Flow
Client → Django API → Redis Queue → Scheduler → Celery Worker → External API

## Key Concepts
- Token Bucket (3 req/sec)
- Round Robin fairness
- Exponential backoff retry
