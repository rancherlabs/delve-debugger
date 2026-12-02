# Contributing

## Run tests

The repo has one test battery: the e2e tests, which build the image and a test target and attach Delve to the target end-to-end. There are no unit tests (the project is Bash scripts and a Dockerfile; Go is only the debuggee runtime).

```bash
make test-e2e-docker   # Docker e2e test (needs local Docker daemon)
make test-e2e-k3d      # k3s-in-k3d e2e test (needs local Docker + k3d)
make test-e2e          # both
```

Each run builds the image and a test target first. Tests are hermetic apart from the container runtime; expect a couple of minutes (the k3d run imports a cluster image). Run the battery after changing `package/Dockerfile`, `package/entrypoint.sh`, or test scripts. The same battery runs in CI (`.github/workflows/e2e.yml`) on every pull request against `master`.

## Lint and format

There is no lint or format tooling yet (N/A).

## Development environment

The tests drive a local container runtime directly — there is no Tilt/devcontainer setup (N/A). You need:

- Docker daemon (both tests)
- `k3d` (only `test-e2e-k3d`)

## Generated code

There is no generated code (N/A).

## Write tests

- e2e tests live in `test/`: `test/e2e-docker.sh` and `test/e2e-k3d.sh` are the harness entrypoints, `test/testprogram/` builds the Go debuggee they attach to, `test/k8s/` holds the k3d manifests, and `test/wait-for-delve.sh` polls until Delve is listening.
- If you add or change test behavior, keep both the Docker and k3d variants in sync.

## Commit conventions

Commit messages follow the Conventional Commits format (`build:`, `chore:`, `feat:`, `fix:`, `test:`, …), matching the commit history and the commitlint configuration. Pull request titles become release notes entries, so write them for users to read.

## Pull request process

1. Open a pull request against `master` from a feature branch; use the pull request template.
2. The e2e battery (`.github/workflows/e2e.yml`) runs on every PR and must pass.
3. Changes to `package/Dockerfile`, `package/entrypoint.sh`, or test scripts must be covered by the e2e battery.
4. Reviewers expect the checklist in the pull request template to be filled out.
