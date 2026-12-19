---
{
  "date": "2026-12-19T14:51:34+02:00",
  "title": "Go integration tests with Testcontainers and go-linux, without Docker",
  "description": "Use Testcontainers to run integration tests in Go with an in-process go-linux Docker-compatible API, without requiring a Docker daemon.",
  "tags": ["Go"],
  "thumbnail": "images/gopher---docker--moby-dock---linux--tux.jpg",
  "cover": ""
}
---

Integration tests are most useful when they exercise real infrastructure. For a Go API, that can mean starting PostgreSQL, opening a real database connection, and sending HTTP requests through the application.

[Testcontainers for Go](https://golang.testcontainers.org/) is a convenient way to manage that PostgreSQL container. It normally needs a Docker daemon, though. In [this example project](https://github.com/padurean/golang-testcontainers-with-go-linux), Docker is replaced by [go-linux](https://github.com/goccy/go-linux) for the default test run.

## Start the go-linux engine

The test suite starts a Docker-compatible API on a random loopback port from `TestMain`:

```go
daemon, err := engine.Listen("127.0.0.1:0", engine.Options{})
if err != nil {
    return err
}

os.Setenv("DOCKER_HOST", daemon.Host())
os.Setenv("DOCKER_CONTEXT", "")
os.Setenv("DOCKER_TLS_VERIFY", "")
os.Setenv("TESTCONTAINERS_HOST_OVERRIDE", "127.0.0.1")
os.Setenv("TESTCONTAINERS_RYUK_DISABLED", "true")
```

Those variables make Testcontainers use the go-linux endpoint instead of a Docker daemon. Ryuk is disabled because go-linux does not provide the Docker socket that Ryuk needs.

The project also exposes an optional Docker mode. Set `TEST_RUNTIME=docker` to use an existing Docker daemon and its normal Testcontainers configuration.

## Start PostgreSQL and run the tests

The regular Testcontainers PostgreSQL module starts the database without special database-specific setup:

```go
container, err := postgres.Run(ctx, "postgres:alpine",
    postgres.WithDatabase("tasks"),
    postgres.WithUsername("tasks"),
    postgres.WithPassword("test-password"),
    testcontainers.WithAlwaysPull(),
)
```

The suite uses one PostgreSQL instance for all tests, runs migrations once, and cleans the `tasks` table before and after each test. HTTP requests go through an `httptest` server backed by the real database pool.

The container is explicitly terminated after the test process finishes. In go-linux mode, the engine is also closed during test cleanup.

## Run it

The default target uses go-linux:

```sh
make test
```

Docker remains available when explicitly selected:

```sh
make test-docker
```

No Docker daemon or Docker CLI is required by the default test mode. It does require network access to check for and download the PostgreSQL image. go-linux emulates a Linux ARM64 guest, so the initial setup can be slower than native containers.

The complete example, including the API and test suite, is available at <https://github.com/padurean/golang-testcontainers-with-go-linux>.
