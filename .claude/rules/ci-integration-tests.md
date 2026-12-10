---
paths:
  - ".gitlab-ci.yml"
  - "LeoHR.Server.IntegrationTests/**"
---

# CI runs the backend integration tests

The `integration-test` job in `.gitlab-ci.yml` runs `dotnet test LeoHR.Server.IntegrationTests` on merge
requests, `develop` and `master`. A failing test fails the pipeline.

- `deploy-to-production` needs this job. `deploy-to-test` does not wait for it; on `develop` the MR is the gate.
- Our runners can't run Docker inside a job, so Testcontainers can't start Postgres there. The job uses
  `postgres:16` as a GitLab service and sets `LEOHR_TEST_CONNECTION_STRING`; when it's set,
  `LeoHrApiFactory` uses that database. On a developer machine the tests start their own container.
- `dotnet test` runs with `-p:ShouldRunNpmInstall=false`: the SDK image has no Node, and the client `.esproj`
  would try `npm install`.
- No `retry:` on the job, so a flaky test isn't hidden. Fix flaky tests instead of adding one.
- Rejected: Docker-in-Docker or mounting the Docker socket. Both need a runner admin change and give every job
  control of the host.

Source: team note of 2026-11-06 (dev-c).
