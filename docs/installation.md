# Installation and runtime prerequisites

## Current scope

All four patterns remain runtime-pending. Pattern 01 proposes building MinIO from source at tag `RELEASE.2025-10-15T17-29-55Z`, then starting a scratch server on ports 9000/9001. The upstream tag's Go toolchain requirement is now established from its go.mod; the build and runtime output remain unvalidated.

## Source-build prerequisites

- Go 1.24.8 toolchain for the pinned MinIO source tag `RELEASE.2025-10-15T17-29-55Z` (upstream go.mod declares `go 1.24.0` and `toolchain go1.24.8`; blob `a957085237fdcff2cebd3640703dfa237a146d7f`).
- Git.
- Bash on Linux/macOS, or Bash supplied by WSL2/Git Bash on Windows; the checked-in script is not PowerShell-native.
- `git`, `go` 1.24.8, `curl`, and standard Unix utilities including `mktemp`, `seq`, `sleep`, and `rm`.
- An isolated disposable working directory.
- Ports 9000 and 9001 available on loopback only.
- A temporary data directory with no production objects.

Obtain source only from the official [MinIO repository](https://github.com/minio/minio) and verify the exact tag. Install Go 1.24.8 from the official Go distribution channel and verify `go version`, `git --version`, and `curl --version`. On Windows, run the Bash script inside WSL2 or Git Bash with those tools available; native PowerShell execution is not supported by the current script. Do not substitute a moving branch or latest tag.

## Runtime security requirements

Never use production data directories, production credentials, shared buckets, or fleet endpoints for this cookbook's smoke tests. Use throwaway local credentials and bind test endpoints to loopback. Do not expose a security-disabled object store. Keep access keys out of source control, command history, and logs.

The source-build script requires `MINIO_ROOT_USER` (at least 3 characters) and `MINIO_ROOT_PASSWORD` (at least 8 characters). Supply disposable values through protected local environment variables; do not place values in the script, repository, command arguments, or logs. It clones the pinned tag, checks the exact tag, builds the binary, starts a scratch server on loopback ports 9000/9001, polls the readiness endpoint, then removes its temporary checkout, binary, data and logs on exit. The current script does not perform an S3 object put/get round trip. Record exact Go version, build output, binary version and readiness result before claiming runtime validation.

**Status: source tag and required toolchain identified; build and runtime remain unverified.**
