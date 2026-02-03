# member_not_renewing Table

Documentation for the `member_not_renewing` table: purpose, relationships, and automated workflow (triggers and functions).

---

## Overview

`member_not_renewing` stores records for members who have not renewed their membership. Each row represents one “not renewing” submission and is linked to a specific membership via `membership_id` (the `id` of the corresponding row in `member_memberships`).

When a new row is inserted, several triggers run to:

1. **Auto-fill `good_bad`** from `member_memberships.pipeline_lost` (good_churn → good, bad_churn → bad).
2. **Auto-fill date and session fields** (e.g. `date_joined`, `expiry_date`, `total_months`, `total_number_sessions`) from `member_memberships` and `member_daily_sessions_attended`.
3. **Notify n8n** by sending the new row to an n8n webhook (e.g. for notifications or downstream workflows).

---

## Key Relationships

| Column            | References                    | Description |
|-------------------|--------------------------------|-------------|
| `membership_id`   | `member_memberships.id`        | The membership submission this “not renewing” record refers to. Used to source `pipeline_lost` → `good_bad` and for date/session calculations. |
| `member_id`       | (members table)               | The member. Used for lookups in `member_memberships` and `member_daily_sessions_attended`. |
| Other IDs         | coaches, assignees, etc.       | Various UUIDs for renewal assignee, revenue team, coaches, salesperson, etc. |

---

## Auto-Filled Columns (by triggers)

- **`good_bad`** — Set from `member_memberships.pipeline_lost` (via `membership_id`): `good_churn` → `good`, `bad_churn` → `bad`.
- **`date_joined`** — Earliest `start_date` in `member_memberships` for the member.
- **`expiry_date`** — Latest `end_date` in `member_memberships` for the member.
- **`total_months`** — Computed from `date_joined` and `expiry_date` when both are set and `total_months` is not already provided.
- **`total_number_sessions`** — Count of sessions in `member_daily_sessions_attended` for the member between `date_joined` and `expiry_date`.

---

## Functions & Triggers

### 1. `set_good_bad_from_membership()` + `trigger_set_good_bad_from_membership`

- **When:** `BEFORE INSERT` on `member_not_renewing`.
- **What:** Looks up `member_memberships` by `NEW.membership_id` and sets `NEW.good_bad` from `pipeline_lost`:
  - `good_churn` → `good`
  - `bad_churn` → `bad`

### 2. `calculate_member_not_renewing_dates()` + `trigger_calculate_member_not_renewing_dates`

- **When:** `BEFORE INSERT` on `member_not_renewing`.
- **What:** Fills `date_joined`, `expiry_date`, `total_months`, and `total_number_sessions` from `member_memberships` and `member_daily_sessions_attended` for the member.

### 3. `MemberNotRenewingN8N` (HTTP trigger)

- **When:** `AFTER INSERT` on `member_not_renewing`.
- **What:** Sends a POST request to the n8n webhook with the new row (e.g. for notifications or automation).

---

## Workflow Diagram

The following Mermaid diagram summarizes the lifecycle of a new row on `member_not_renewing` and how it ties to other tables and systems.

```mermaid
flowchart TB
    subgraph insert["INSERT into member_not_renewing"]
        A[New row inserted]
    end

    subgraph before_insert["BEFORE INSERT triggers"]
        B[trigger_set_good_bad_from_membership]
        C[trigger_calculate_member_not_renewing_dates]
    end

    subgraph sources["Data sources"]
        MM[(member_memberships)]
        MDSA[(member_daily_sessions_attended)]
    end

    subgraph after_insert["AFTER INSERT trigger"]
        D[MemberNotRenewingN8N]
    end

    subgraph external["External"]
        N8N[n8n webhook]
    end

    A --> B
    B --> C
    C --> D

    B -->|membership_id = id<br/>Read pipeline_lost → set good_bad| MM

    C -->|member_id<br/>MIN/MAX start_date, end_date| MM
    C -->|member_id, date range<br/>COUNT sessions| MDSA

    D -->|POST new row| N8N
```

---

## Summary

- **Table:** `member_not_renewing` — one row per “not renewing” submission, keyed by `membership_id` to `member_memberships.id`.
- **Before insert:** `good_bad` is filled from `member_memberships.pipeline_lost`; then date and session metrics are filled from `member_memberships` and `member_daily_sessions_attended`.
- **After insert:** The new row is sent to the n8n webhook for downstream workflows.

For schema details (all columns and types), query `information_schema.columns` for `member_not_renewing` in your database.
# member_not_renewing
