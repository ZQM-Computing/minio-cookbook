# Installation and runtime prerequisites

## Current scope

All four patterns remain runtime-pending. Pattern 01 proposes building MinIO from source at tag `RELEASE.2025-10-15T17-29-55Z`, then starting a scratch server on ports 9000/9001. The Go toolchain and exact runtime output are not yet validated.

## Source-build prerequisites

- Go toolchain version supported by the selected MinIO source tag (not yet pinned by this cookbook).
- Git.
- Bash or PowerShell.
- An isolated disposable working directory.
- Ports 9000 and 9001 available on loopback only.
- A temporary data directory with no production objects.

Obtain source only from the official [MinIO repository](https://github.com/minio/minio) and verify the exact tag. Consult that tag's Go module/toolchain requirements before installing Go. Do not substitute a moving branch or latest tag.

## Runtime security requirements

Never use production data directories, production credentials, shared buckets, or fleet endpoints for this cookbook's smoke tests. Use throwaway local credentials and bind test endpoints to loopback. Do not expose a security-disabled object store. Keep access keys out of source control, command history, and logs.

The repository does not yet provide a verified end-to-end install command. Before promoting it, record the exact Go version, build command, binary version, server startup arguments, health check, object round-trip assertions, and removal of only the disposable data directory.

**Status: source tag and required toolchain identified; build and runtime remain unverified.**
