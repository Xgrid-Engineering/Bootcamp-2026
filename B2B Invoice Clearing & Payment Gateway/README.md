# B2B Invoice Clearing & Payment Gateway Retry

A hands-on Temporal project that migrates a fragile, state-losing local invoice payment script into a durable, fault-tolerant Temporal Workflow with robust retry handling.

---

## Overview

| | |
|---|---|
| **Project type** | XLDP Temporal Migration Exercise |
| **Difficulty** | Intermediate |
| **Estimated time** | 2–3 days, self-paced |
| **Prerequisites** | Temporal 101 (or equivalent familiarity with Workflows, Activities, Workers) |

---

## Problem Statement

### The Local Implementation (Before Temporal)

A plain script manages a multi-day B2B invoice clearing process:

- Calls a third-party **Payment Gateway API** that frequently fails with transient errors (5xx, rate-limiting, timeouts).
- Implements **manual exponential backoff** in-process, retrying for up to **3 days**.
- Maintains all retry state **in memory** — if the server restarts at any point during the retry window, **all state is lost** and the invoice remains unpaid silently.
- No visibility into which invoices are in-flight, retrying, or stuck.

### Core Pain Points

| Problem | Impact |
|---|---|
| In-memory retry state | Server restart = lost invoice, no recovery |
| Manual backoff logic | Error-prone, hard to test, duplicated across services |
| No observability | Cannot tell if an invoice is retrying or just forgotten |
| Long-running process tied to server uptime | 3-day window impossible to guarantee on a normal server |

---

## Temporal Solution

### Architecture

```
Starter (CLI / script)
        │
        ▼
  Temporal Cluster
        │
        ▼
  InvoiceWorkflow           ← Durable, survives restarts
        │
        ├── ValidateInvoiceActivity    ← Checks invoice data integrity
        ├── SubmitPaymentActivity      ← Calls Payment Gateway API
        └── NotifyActivity            ← Sends success/failure notification
```

### What Changes

| Concern | Before | After |
|---|---|---|
| Retry state | In-memory (lost on restart) | Persisted in Temporal event history |
| Backoff logic | Hand-rolled in script | Declarative `RetryPolicy` on the Activity |
| 3-day retry window | Tied to server uptime | Temporal Worker can restart freely; Workflow resumes |
| Observability | None | Full event history in Web UI and CLI |
| Failure handling | Silent loss | Workflow fails explicitly; alerting possible via `NotifyActivity` |

---

## Project Exercises

### Exercise 1: Reproduce the Problem

- Review the provided `legacy/invoice_processor.py` (or equivalent) script.
- Run it against the mock Payment Gateway (included in `services/`), which is configured to fail with rate-limit errors ~60% of the time.
- Simulate a server restart mid-retry and observe that invoice state is lost.

**Goal:** Understand exactly what breaks and why.

---

### Exercise 2: Define the Workflow and Activities

In `practice/`, implement the following:

**`InvoiceWorkflow`**
- Accepts an `Invoice` object as input (invoice ID, amount, recipient, due date).
- Calls `ValidateInvoiceActivity`, then `SubmitPaymentActivity`, then `NotifyActivity` in sequence.
- Returns a `PaymentResult` (status, transaction ID, timestamp).

**`SubmitPaymentActivity`**
- Wraps the Payment Gateway API call.
- Apply a `RetryPolicy`:
  - Initial interval: `5s`
  - Backoff coefficient: `2.0`
  - Maximum interval: `1h`
  - Maximum attempts: `0` (unlimited within schedule-to-close)
  - Schedule-to-close timeout: `72h` (the 3-day window)
  - Non-retryable errors: `InvalidInvoiceError`, `DuplicateInvoiceError`

**Skills:** Activity definition, RetryPolicy configuration, timeouts, non-retryable error types.

---

### Exercise 3: Register the Worker

- Create a Worker that registers `InvoiceWorkflow` and all three Activities on a task queue (e.g. `invoice-processing`).
- Start the Temporal dev server (if running locally):

```bash
temporal server start-dev --ui-port 8080 --db-filename invoicedata.db
```

- Start the mock Payment Gateway service:

```bash
cd services && python mock_payment_gateway.py
```

- Start your Worker, then submit a test invoice via CLI:

```bash
temporal workflow start \
  --type InvoiceWorkflow \
  --task-queue invoice-processing \
  --workflow-id invoice-INV-2024-001 \
  --input '{"invoice_id": "INV-2024-001", "amount": 15000.00, "recipient": "Acme Corp"}'
```

**Skills:** Worker setup, task queues, starting Workflows from CLI.

---

### Exercise 4: Observe Retries in the Web UI

- Open the Temporal Web UI at `http://localhost:8080`.
- Find your running `InvoiceWorkflow` execution.
- Locate the `SubmitPaymentActivity` in the event history and observe:
  - Retry attempts as the mock gateway rejects requests.
  - The exponential backoff intervals between attempts.
  - The Activity state persisting across Worker restarts.

**To simulate a Worker restart:**

1. Kill the Worker process mid-retry (`Ctrl+C`).
2. Restart it.
3. Observe in the Web UI that the Workflow resumes exactly where it left off — **no invoice is dropped**.

**Skills:** Web UI navigation, event history interpretation, retry visualization.

---

### Exercise 5: Handle Non-Retryable Failures

- Modify the mock gateway to return an `InvalidInvoiceError` for a specific invoice ID.
- Submit that invoice and observe that Temporal does **not** retry it — the Workflow fails immediately with a clear error.
- Verify that `NotifyActivity` fires with a failure status.

**Skills:** Non-retryable error types, Workflow failure handling, activity error propagation.

---

## Repository Structure

```
temporal/
└── Temporal-B2B-Invoice/
    ├── legacy/
    │   └── invoice_processor.py        # Original brittle script
    ├── services/
    │   └── mock_payment_gateway.py     # Mock API with configurable failure rate
    ├── practice/
    │   ├── workflows/
    │   │   └── invoice_workflow.py     # TODO: implement
    │   ├── activities/
    │   │   ├── validate_invoice.py     # TODO: implement
    │   │   ├── submit_payment.py       # TODO: implement RetryPolicy
    │   │   └── notify.py              # TODO: implement
    │   └── worker.py                  # TODO: register and start
    ├── solution/
    │   └── ...                        # Reference implementation
    └── README.md
```

---

## Submission Instructions (XLDP)

Push your work under:

```
temporal/Temporal-B2B-Invoice/submissions/<your-name>/
```

### Required deliverables

1. **Working code** — your completed `practice/` files (Workflow, Activities, Worker).

2. **README.md** in your submission folder describing:
   - How you ran each exercise (commands used, any deviations).
   - What you observed during the Worker restart simulation.
   - How you configured the `RetryPolicy` and why you chose those values.
   - Any optional parts you completed.

3. **Screenshots** as proof of completion:
   - Web UI showing the `InvoiceWorkflow` execution with successful completion.
   - Web UI event history showing multiple Activity retry attempts.
   - Web UI or CLI output after a Worker restart, showing the Workflow resumed.
   - CLI output of the final successful Workflow result.
   - Failure case: Web UI showing a non-retryable error stopping retries immediately.

4. **Completion certificate** — screenshot of your Temporal 101 course certificate (if not already submitted) as `certificate.png` or `certificate.jpg`.

---

## Key Concepts Reinforced

| Concept | Where it appears |
|---|---|
| Durable execution | Workflow state survives Worker/server restarts |
| RetryPolicy | Declarative backoff on `SubmitPaymentActivity` |
| Schedule-to-close timeout | 72-hour window without manual timers |
| Non-retryable errors | Immediate failure for `InvalidInvoiceError` |
| Activity vs Workflow responsibility | Business logic in Activities; orchestration in Workflow |
| Observability | Full event history visible in Web UI |

---

## Reference Links

- [Temporal 101 — Learn Temporal](https://learn.temporal.io/courses/temporal_101)
- [Temporal Documentation](https://docs.temporal.io/)
- [Activity RetryPolicy — Temporal Docs](https://docs.temporal.io/encyclopedia/retry-policies)
- [Workflow Timeouts and Retries](https://docs.temporal.io/develop/python/failure-detection)