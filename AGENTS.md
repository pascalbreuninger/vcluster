# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
vCluster is a Go project that creates virtual Kubernetes clusters. Two main binaries: `vcluster` (syncer, runs in-cluster) and `vcluster` CLI (`cmd/vclusterctl`). Uses vendored dependencies (`-mod=vendor`). See `CONTRIBUTING.md` for full dev workflow.

### Build & test commands
- **Unit tests**: `./hack/test.sh` or `GO111MODULE=on GOFLAGS=-mod=vendor go test ./...` (exclude `/vendor/` and `/test`)
- **Lint**: `golangci-lint run --timeout 10m ./...` (config in `.golangci.yml`, golangci-lint v2)
- **Build syncer**: `GO111MODULE=on GOFLAGS=-mod=vendor go build cmd/vcluster/main.go`
- **Build CLI**: `GO111MODULE=on GOFLAGS=-mod=vendor go build -o vcluster-cli cmd/vclusterctl/main.go`
- **Goreleaser builds**: `just build-snapshot` (syncer + docker image), `just build-cli-snapshot` (CLI)
- **Helm chart test**: `just test-chart` (requires `helm-unittest` plugin)
- **Helm template render**: `helm template test ./chart/`
- **E2E tests**: `just e2e` (requires a working Kind cluster + Docker)
- **All Just targets**: `just --list`

### Environment caveats
- **Go 1.25** is required (`go.mod` specifies `go 1.25.0`).
- Always use `-mod=vendor` flag or set `GOFLAGS=-mod=vendor` — the project vendors all dependencies.
- Docker daemon must be started manually: `sudo dockerd &>/tmp/dockerd.log &` then wait a few seconds. Fix socket permissions with `sudo chmod 666 /var/run/docker.sock` if needed.
- **Kubernetes clusters (Kind/k3d) do NOT work** in the current Firecracker VM due to missing `memory` cgroup controller in the kernel (`/proc/cgroups` lacks `memory`). This blocks `just e2e`, `just create-kind`, and any vCluster deployment. Unit tests, linting, and builds work fine without a cluster.
- The goreleaser snapshot build skips chart embedding and asset generation hooks (they run only for non-snapshot builds).
