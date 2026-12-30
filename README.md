# E-Commerce GCP Analytics Toolkit

A public, non-confidential reference repository demonstrating BigQuery analytics engineering, data reconciliation, governance, and CI/CD patterns using `bigquery-public-data.thelook_ecommerce`.

Built to mirror production e-commerce workflows—channel isolation, 3PL/API reconciliation, partner-safe reporting, Cloud Run functions deployed via Cloud Build, and automated error triage—without exposing proprietary schemas or client data.

## Architecture Overview

- **Source:** `bigquery-public-data.thelook_ecommerce` (`EU` multi-region)
- **Transformation & QA:** BigQuery SQL (`QUALIFY`, `ASSERT`, partitioned/clustered marts)
- **Governance:** Dataset-level Authorized Views, PII/margin exclusion, row/column access controls
- **Automation & Ops:** Python Cloud Run functions, GitHub → Cloud Build triggers, Pub/Sub + AI error summaries to Slack
- **Self-Serve BI:** Google Sheets Connected Sheets over curated data mart views

## Modules & Business Problem Mapping

| Day | Artifact | Problem Mirrored | Key Techniques |
| :--- | :--- | :--- | :--- |
| 1 | `sql/01_channel_cohort_analysis.sql` | Isolating noisy acquisition channels (e.g., marketplace/social) & evaluating promo/supplier cohorts | `QUALIFY`, `ROW_NUMBER()`, net margin vs. gross revenue, return-rate hygiene |
| 2 | `sql/02_3pl_reconciliation_asserts.sql` | Preventing silent drift during 3PL/warehouse migrations & API syncs | Header/line reconciliation, `ST_DISTANCE` fulfillment checks, `ASSERT` gates |
| 3 | `sql/03_partner_authorized_views.sql` | Sharing investor/agency/partner reporting without exposing PII or unit costs | Authorized Views, cross-dataset permissions, `EXCEPT` / policy tags |
| 4 | `functions/api_ingestor/` + `cloudbuild.yaml` | Replacing manual console edits with versioned CI/CD | Branch/PR workflow, Cloud Build triggers, idempotent BigQuery loads |
| 5 | `functions/error_triage_bot/` | Cutting crash-triage time with actionable alerts | Log/job error routing, LLM root-cause hints, Slack webhook formatting |

## Quick Start

1. **Set variables** (never commit real project IDs or secrets):
   ```bash
   export PROJECT_ID="your-gcp-project-id"
   export REGION="us-central1"
   export DATASET="thelook_practice"
