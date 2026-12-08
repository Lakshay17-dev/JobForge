
# JobForge

**A persistent background job queue built with Java, Spring Boot, and PostgreSQL.**

JobForge provides a REST API to submit, schedule, monitor, retry, and cancel background jobs. A worker pool claims jobs from PostgreSQL, executes registered handlers, and manages failures using retry backoff and leases.

## Features

- REST API for submitting and managing jobs
- PostgreSQL-backed persistent job storage
- Concurrent job claiming with `FOR UPDATE SKIP LOCKED`
- Configurable worker pool
- Job priorities and scheduled execution
- Retry handling with exponential backoff and equal jitter
- Lease-based recovery of abandoned jobs
- Idempotent job submission using `Idempotency-Key`
- API-key authentication
- Per-API-key token-bucket rate limiting
- Prometheus metrics through Spring Boot Actuator
- Docker Compose setup
- Automated build and test workflow through GitHub Actions

## Architecture

```mermaid
flowchart TD
    Client[Client] --> API[REST API]
    API --> Security[API Key Authentication]
    Security --> Service[Job Service]
    Service --> DB[(PostgreSQL)]

    Worker[Worker Pool] --> DB
    Worker --> Registry[Handler Registry]
    Registry --> Echo[Echo Handler]
    Registry --> Sleep[Sleep Handler]
    Registry --> Flaky[Flaky Handler]

    Worker --> DB
    Worker --> Metrics[Job Metrics]
    Metrics --> Prometheus[Prometheus Endpoint]
```

## Tech Stack

- Java
- Spring Boot
- PostgreSQL 16
- Spring JDBC (`JdbcTemplate`)
- Flyway
- Docker and Docker Compose
- Maven
- Spring Boot Actuator and Prometheus

## Getting Started

### Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose

### Run with Docker Compose

Clone the repository:

```bash
git clone https://github.com/Lakshay17-dev/JobForge.git
cd JobForge
```

Build and start the application:

```bash
docker compose up --build -d
```

Check the application logs:

```bash
docker compose logs app
```

On an empty database, JobForge creates an initial API key and logs it once.

**Copy the API key from your local application logs and keep it private.** Do not commit it to the repository or share it publicly.

The application is available at:

`http://localhost:8080`

PostgreSQL is available on port `5432`.

### Stop the application

```bash
docker compose down
```

To stop the application and remove the local PostgreSQL data volume:

```bash
docker compose down -v
```

The `-v` option deletes the database volume and its stored jobs.

## API Usage

All `/jobs` endpoints require the following header:

```http
X-API-Key: YOUR_API_KEY
```

### Submit a job

```http
POST /jobs
Content-Type: application/json
X-API-Key: YOUR_API_KEY
```

Example request:

```json
{
  "type": "echo",
  "payload": {
    "message": "Hello from JobForge"
  },
  "priority": 10,
  "maxAttempts": 3
}
```

A newly created job returns HTTP `201 Created`.

You can also submit a job from PowerShell:

```powershell
$headers = @{
    "X-API-Key" = "YOUR_API_KEY"
}

$body = @{
    type = "echo"
    payload = @{
        message = "Hello from JobForge"
    }
    priority = 10
    maxAttempts = 3
} | ConvertTo-Json -Depth 5

$response = Invoke-RestMethod `
    -Uri "http://localhost:8080/jobs" `
    -Method Post `
    -Headers $headers `
    -ContentType "application/json" `
    -Body $body

$response
```

Replace `YOUR_API_KEY` with the key printed in your local application logs.

### Supported job types

| Type | Description | Example payload |
|---|---|---|
| `echo` | Logs the submitted JSON payload | `{"message":"hello"}` |
| `sleep` | Simulates work by sleeping | `{"seconds":5}` |
| `flaky` | Fails randomly to demonstrate retry behavior | `{"failureRate":0.7}` |

The `sleep` handler defaults to 1 second and caps the duration at 300 seconds.

The `flaky` handler defaults to a failure rate of `0.7`. Use `1.0` to make it always fail and test retry/dead-job behavior.

### Job request fields

| Field | Description |
|---|---|
| `type` | Required job handler type; non-blank, up to 100 characters |
| `payload` | Required JSON object |
| `priority` | Optional priority from `-100` to `100` |
| `runAt` | Optional scheduled execution time in ISO-8601 format |
| `maxAttempts` | Optional maximum attempts, from `1` to `20` |

### Available endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/jobs` | Submit a job |
| `GET` | `/jobs/{id}` | Get job details |
| `GET` | `/jobs` | List jobs |
| `GET` | `/jobs?status=DEAD` | List jobs by status |
| `POST` | `/jobs/{id}/retry` | Manually retry a dead job |
| `DELETE` | `/jobs/{id}` | Cancel a queued job |
| `GET` | `/actuator/health` | Application health |
| `GET` | `/actuator/prometheus` | Prometheus metrics |

Job listing supports pagination using `page` and `size`.

Example:

```http
GET /jobs?status=QUEUED&page=0&size=20
```

### Idempotency

Submit a job with an `Idempotency-Key` header:

```http
Idempotency-Key: order-12345
```

Repeated submissions using the same idempotency key and API key return the existing job instead of creating another one.

## Job Processing

JobForge uses a configurable worker pool. The current configuration has four worker threads.

Workers claim jobs from PostgreSQL using `FOR UPDATE SKIP LOCKED`. Jobs are selected by priority in descending order and then by scheduled execution time.

When a job is claimed, JobForge records a worker ID and a lease expiration time.

If a job fails, it is retried using exponential backoff with equal jitter. Once the maximum attempt count is exhausted, the job is marked `DEAD`.

JobForge provides at-least-once execution behavior. A job may execute more than once if a worker loses its lease or fails before recording completion. Job handlers should therefore be idempotent when possible.

## Configuration

The current application configuration includes:

| Setting | Value |
|---|---:|
| Worker threads | 4 |
| Poll interval | 500 ms |
| Lease duration | 60 seconds |
| Retry base delay | 2 seconds |
| Maximum retry delay | 300 seconds |
| Rate-limit capacity | 20 |
| Rate-limit refill | 5 requests/second |

These values are configurable through the application's configuration properties.

## Metrics

JobForge exposes Prometheus metrics through Spring Boot Actuator:

```text
http://localhost:8080/actuator/prometheus
```

The application records job execution outcomes and timing information, including successful jobs, retries, and dead jobs.

## Local Benchmark Results

The following results were measured on a local development laptop.

**Test environment**

- CPU: AMD Ryzen 7 7840HS with Radeon 780M Graphics
- Worker threads: 4
- Application, PostgreSQL, and load-test script running on the same laptop

| Run | Jobs | Submission rate | End-to-end throughput |
|---|---:|---:|---:|
| 1 | 200 | 73.3 jobs/s | 55.8 jobs/s |
| 2 | 500 | 84.3 jobs/s | 75.0 jobs/s |
| 3 | 500 | 84.7 jobs/s | 79.4 jobs/s |

Across all three runs, **1,200 jobs were submitted successfully** with HTTP `201`. The queue drained to zero queued and running jobs after each test.

The highest measured end-to-end throughput was **79.4 jobs/s**.

These are local laptop benchmark results, not production capacity figures. Submission rate measures how quickly jobs were submitted, while end-to-end throughput includes job processing and queue-drain time.

## Known Limitations

- Job leases are not renewed during execution.
- At-least-once execution can result in duplicate job execution.
- The rate limiter is in-memory and is not shared across application instances.
- API keys are not isolated into separate tenant-level data boundaries.
- Workers poll PostgreSQL rather than using `LISTEN/NOTIFY`.
- There is no dedicated dead-job dashboard.

## Future Improvements

- Lease heartbeat and renewal
- Stronger fencing for expired leases
- Distributed rate limiting
- Tenant-level API key isolation
- PostgreSQL `LISTEN/NOTIFY`
- Dead-job management dashboard
- Job payload size limits
- Additional handlers and integration tests

## Documentation

See [docs/DESIGN.md](docs/DESIGN.md) for architecture, design decisions, job lifecycle, concurrency, leases, retry strategy, and delivery semantics.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
