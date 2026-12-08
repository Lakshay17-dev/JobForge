# JobForge — Design and Architecture

## 1. Overview

JobForge is a background job queue built with Java, Spring Boot, and PostgreSQL.

It provides a REST API for submitting and managing jobs. A worker pool claims jobs from the database, executes registered handlers, and records the result. Failed jobs can be retried with exponential backoff and jitter.

The design focuses on reliable job claiming, controlled concurrency, retry handling, and persistent job state.

## 2. Architecture

```mermaid
flowchart TD
    Client[Client] -->|REST API + API Key| Controller[JobController]
    Controller --> Service[JobService]
    Service --> Repository[JobRepository]
    Repository --> DB[(PostgreSQL)]

    Worker[WorkerPool] -->|Claim jobs| Repository
    Worker --> Registry[HandlerRegistry]
    Registry --> Echo[EchoHandler]
    Registry --> Sleep[SleepHandler]
    Registry --> Flaky[FlakyHandler]

    Worker -->|Success / Retry / Dead| Repository
    Worker --> Metrics[JobMetrics]
    Metrics --> Prometheus[/Prometheus Endpoint/]
```

## 3. Technology Choices

### Java and Spring Boot

Spring Boot provides the REST API, dependency injection, application lifecycle management, configuration, and Actuator integration.

Java provides a strongly typed environment for implementing the job domain, worker execution, and retry logic.

### PostgreSQL

PostgreSQL stores jobs and their persistent state.

Using a relational database provides durable storage and transactional operations. Job state remains available after the application restarts.

### JdbcTemplate

JobForge uses Spring's `JdbcTemplate` for database access.

This gives direct control over SQL queries, including the atomic job-claiming query and PostgreSQL-specific features such as `FOR UPDATE SKIP LOCKED`.

## 4. Job Lifecycle

A job moves through the following states:

- `QUEUED` — waiting to be executed or retried
- `RUNNING` — currently claimed by a worker
- `SUCCEEDED` — completed successfully
- `DEAD` — permanently failed after exhausting attempts
- `CANCELLED` — cancelled while queued

A typical execution follows this flow:

1. The client submits a job through the REST API.
2. The job is stored in PostgreSQL with status `QUEUED`.
3. A worker claims an eligible job.
4. The worker executes the registered handler.
5. On success, the job becomes `SUCCEEDED`.
6. On failure, the job is retried or marked `DEAD`, depending on the attempt count.

## 5. Concurrent Job Claiming

Multiple workers may poll the same PostgreSQL database.

JobForge uses `FOR UPDATE SKIP LOCKED` in its job-claiming query. This allows a worker to skip rows already locked by another transaction instead of waiting for them.

The claim operation updates the selected job to `RUNNING`, records the worker ID, sets a lease expiration, and increments the attempt count.

Jobs are selected by priority in descending order, followed by their scheduled execution time.

This approach allows multiple workers to claim different jobs concurrently while reducing contention on the same job row.

## 6. Leases and Recovery

When a worker claims a job, it sets `locked_until` to the lease expiration time.

If a worker stops unexpectedly, the job can become eligible for claiming again after its lease expires, provided attempts remain.

JobForge also marks abandoned jobs as `DEAD` when their lease has expired and their maximum attempt count has been reached.

The current implementation does not renew leases while a job is executing. Therefore, a job that runs longer than its lease may be reclaimed by another worker.

This is a known limitation and can result in duplicate execution.

## 7. Delivery Semantics

JobForge provides **at-least-once execution behavior**, not exactly-once execution.

A worker may complete a job's work but fail before successfully recording the result. If the lease expires, another worker may execute the same job again.

For this reason, job handlers should be idempotent whenever possible. An idempotent handler can safely process the same job more than once without causing unintended duplicate effects.

## 8. Retry Strategy

When a handler fails, JobForge schedules a retry if the job has attempts remaining.

The retry delay uses exponential backoff with equal jitter:

1. The delay starts from a configured base value.
2. The delay doubles for each subsequent failed attempt.
3. The delay is capped at the configured maximum.
4. Equal jitter selects a random delay between half the capped delay and the full capped delay.

The current configuration uses:

- Base retry delay: 2 seconds
- Maximum retry delay: 300 seconds

Jitter helps reduce synchronized retries when multiple jobs fail around the same time.

If the maximum number of attempts is reached, the job is marked `DEAD`.

## 9. Idempotency

JobForge supports an optional `Idempotency-Key` header when submitting a job.

The database has a partial unique index for the combination of API key ID and idempotency key, when the key is not null.

This prevents the same API key from creating multiple jobs with the same idempotency key.

Idempotency is scoped to the API key, so different API keys can use the same idempotency key independently.

## 10. Worker Pool

The worker pool uses a fixed thread pool and a semaphore to control the number of jobs claimed for execution.

The current configuration uses four worker threads.

The poller periodically attempts to claim an eligible job. If no job is available, it waits for the configured polling interval before trying again.

The worker pool supports graceful shutdown by stopping the poller and allowing active jobs time to finish.

## 11. Security and Rate Limiting

Requests to the `/jobs` API require an `X-API-Key` header.

The API key is authenticated by the API key service. Missing or invalid keys receive an HTTP `401` response.

JobForge also uses a token-bucket rate limiter per API key. Requests exceeding the configured limit receive HTTP `429` and a `Retry-After` header.

The current rate limiter is in-memory and applies per application instance. It is not shared across multiple instances.

## 12. Metrics and Observability

JobForge exposes application health and Prometheus metrics through Spring Boot Actuator.

The Prometheus endpoint is:

`/actuator/prometheus`

The application records job execution outcomes and timing information, including successful jobs, retries, and dead jobs.

The application logs include job IDs through the logging MDC, making it easier to trace individual job execution.

## 13. Current Limitations

The current implementation has the following limitations:

- Job leases are not renewed during execution.
- At-least-once execution can cause duplicate handler execution.
- The rate limiter is in-memory and not distributed across application instances.
- Rate limits are per API key, but keys are not isolated into separate tenant-level data boundaries.
- Workers poll the database instead of using PostgreSQL `LISTEN/NOTIFY`.
- There is no dedicated dead-job dashboard.

## 14. Possible Future Improvements

Potential improvements include:

- Lease heartbeat and renewal
- Stronger fencing for jobs whose leases expire
- Distributed rate limiting
- Tenant-level API key isolation
- PostgreSQL `LISTEN/NOTIFY` to reduce polling
- Dead-job management dashboard
- Job payload size limits
- Additional handler types and integration tests