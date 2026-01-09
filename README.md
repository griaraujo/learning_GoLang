# learning_GoLang

This repository contains materials and a "Learning Path" for the Go programming language (Golang). The Learning Path below is a practical, organized roadmap to take someone from beginner to advanced topics (concurrency, performance, deployment), with resources, exercises and project suggestions.

## Learning Path (Trilha de Aprendizagem)

Below is a comprehensive Learning Path for Go (Golang). Adjust the pace to your available time.

### Quick summary of levels and suggested time
- Beginner (Fundamentals): 2–4 weeks
- Intermediate (APIs, packages, testing): 4–8 weeks
- Advanced (concurrency, performance, deployment): 6–12 weeks
- Capstone / ongoing production work: ongoing

1) Preparation and environment
- Objective: set up environment and learn basic tools.
- Concepts:
  - Install Go (stable version), GOPATH vs modules.
  - `go env`, `go mod`, `go get`, `go install`, `go run`, `go build`.
  - `go fmt`, `go vet`, `golangci-lint` (linters), Delve (debugger).
  - Editor/IDE: VS Code + Go extension or GoLand.
- Resources:
  - https://go.dev/doc/
  - A Tour of Go (https://tour.golang.org)
- Short exercise:
  - Install Go, configure VS Code, create “Hello, world!”, format and build it.

2) Language fundamentals (syntax and types)
- Objective: master syntax, basic types and common constructs.
- Topics:
  - Primitive types, strings, arrays, slices, maps, structs.
  - Functions, multiple returns, named returns, variadic functions.
  - Control flow: if, switch, for (single loop in Go).
  - Pointers, initialization and zero values.
- Resources:
  - The Go Programming Language (Donovan & Kernighan) — early chapters.
  - Go by Example (https://gobyexample.com)
- Exercises / small projects:
  - Implement utilities (e.g., word counter, CSV file handler).
  - Solve 20 problems on Exercism or HackerRank/LeetCode in Go.

3) Packages, modules and code organization
- Objective: learn how to structure modern Go projects.
- Topics:
  - `go.mod`, module versions, semantic import versioning.
  - Create and use packages (internal, exported identifiers).
  - Directory structure conventions (`cmd/`, `pkg/`, `internal/`).
  - Documentation with godoc.
- Exercises:
  - Create a module with a utility package and a documented public API.
  - Publish a local package and consume it from another project.

4) Concurrent programming in Go
- Objective: understand goroutines, channels and concurrency patterns.
- Topics:
  - Goroutines, channels (unbuffered vs buffered), `select`.
  - Patterns: worker pools, fan-in/fan-out, pipelines.
  - `context.Context` for cancellation/timeouts.
  - Race conditions and the race detector (`go test -race`).
- Resources:
  - “Go Proverbs” by Rob Pike (conceptual reading).
  - Concurrency in Go (Katherine Cox-Buday) — recommended reading.
  - Articles and examples on Go by Example (goroutines, channels).
- Exercises / projects:
  - Implement a concurrent web crawler with parallelism limits.
  - Create a worker pool to process a task queue (simulated).

5) Testing, benchmarks and code quality
- Objective: write reliable tests, unit and table-driven tests, and measure performance.
- Topics:
  - `go test`, table-driven tests, subtests (`t.Run`), mocks (interfaces).
  - Benchmarking: `go test -bench`, profiling with pprof.
  - Test coverage, CI to run tests.
- Resources:
  - `testing` package documentation, blog posts on table-driven tests.
- Exercises:
  - Write tests for previous projects; create benchmarks.
  - Integrate tests into a GitHub Actions workflow.

6) Web development and APIs
- Objective: build HTTP services, handle JSON, middlewares and authentication.
- Topics:
  - `net/http`: handlers, middleware, context.
  - Encoding/decoding JSON (`encoding/json`), validation.
  - Lightweight frameworks (chi, gorilla/mux) — use as needed.
  - Authentication (JWT), structured logging (zap/logrus), CORS.
- Projects:
  - REST CRUD API with simple persistence (SQLite/Postgres).
  - Service that consumes external APIs and exposes aggregated endpoints.

7) Databases and persistence
- Objective: integrate SQL and NoSQL databases, ORMs vs `database/sql`.
- Topics:
  - `database/sql`, `sqlx`, `gorm` (pros/cons).
  - Migrations (`golang-migrate`).
  - Connection pooling, transaction handling.
- Exercises:
  - Build an API with Postgres, use migrations and full CRUD.

8) Observability, profiling and performance
- Objective: measure and improve performance; understand memory and CPU usage.
- Topics:
  - pprof (CPU/memory/block/profile), benchmarking, flame graphs.
  - Allocation optimizations (reduce GC, avoid unnecessary copies).
  - Use of race detector, tuning GOMAXPROCS.
- Projects/exercises:
  - Simulate load and optimize hotspots identified via pprof.

9) Deploy, containers and infra
- Objective: prepare Go apps for production.
- Topics:
  - Build static binaries (CGO disabled), multi-arch builds.
  - Idiomatic Dockerfile for Go, small images (scratch/distroless).
  - CI/CD with GitHub Actions: build, test, release.
  - Health checks, readiness/liveness, config via env vars.
- Exercises:
  - Containerize the API, publish image to a registry (Docker Hub).
  - Create an automated release workflow.

10) Architecture, microservices and messaging
- Objective: design scalable services.
- Topics:
  - RPC (gRPC), REST vs gRPC.
  - Messaging: NATS, RabbitMQ, Kafka (basic integration).
  - Service discovery, observability (Prometheus + Grafana), tracing (OpenTelemetry).
- Projects:
  - gRPC service simulating inter-service communication; instrument metrics and traces.

11) Security and best practices
- Topics:
  - Proper input/output handling, avoid SQL injection.
  - Secrets management, TLS, authentication/authorization practices.
  - Dependabot and dependency updates.
- Pre-production checklist: vet/lint, SAST scanners, dependabot, secrets scanning.

12) Advanced: runtime, GC, unsafe and internals
- Topics:
  - Understand Go scheduler, garbage collector, memory model.
  - `unsafe` package, `reflect` (use carefully).
  - Plugins (when applicable), CGO (interop with C).
- Resources:
  - Articles from the runtime team, GopherCon talks.
- Exercises:
  - Read and explain pieces of the runtime; optimize code using profiler insights.

13) Capstone / portfolio
- Suggestions:
  - Real-time task platform (websockets) with Go backend.
  - Batch processing engine with worker pool and queues (NATS/Kafka).
  - Complex CLI tool to manipulate data (use cobra/urfave/cli).
  - Microservice with gRPC, DB, observability and CI/CD.
- Tip: document on GitHub with README, diagrams and deploy instructions.

## Recommended resources
- Official docs: https://go.dev/doc/
- A Tour of Go: https://tour.golang.org
- Go by Example: https://gobyexample.com
- The Go Programming Language — Donovan & Kernighan
- Concurrency in Go — Katherine Cox-Buday
- Blogs by Dave Cheney, Rob Pike, Gopher Academy
- Exercism.io (Go track), LeetCode/HackerRank for practice

## Example 12-week study plan
- Weeks 1–2: Fundamentals + environment + Tour of Go + exercises.
- Weeks 3–4: Packages, modules, structs, interfaces; small projects.
- Weeks 5–6: Concurrency and channels; concurrent project.
- Weeks 7–8: Web/API + database + tests.
- Weeks 9–10: Observability, profiling and optimization.
- Weeks 11–12: Deploy, Docker, CI/CD + capstone project.

## Quick tips
- Write tests early (table-driven).
- Prefer idiomatic simplicity: read "Effective Go" and the "Go Proverbs".
- Use interfaces for testing and decoupling; avoid over-engineering.
- Profile before optimizing — data-driven optimization.
- Join the community (Gophers Slack, forums, meetups).

---

This README was updated to include a comprehensive Learning Path for Go. If you want the path translated to Portuguese, or split into separate files (e.g., docs/learning-path.md), tell me and I will update accordingly.
