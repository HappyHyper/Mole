# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Mole is a macOS system maintenance CLI tool (Bash + Go). It is **macOS-only** for full functionality, but the Go components and shell linting work on Linux.

### What works on Linux (Cloud Agent environment)

| Check | Command |
|-------|---------|
| ShellCheck lint | `shellcheck mole bin/*.sh` |
| Bash syntax | `bash -n mole && bash -n bin/*.sh` |
| shfmt format check | `shfmt -d -i 4 -ci -sr mole bin/*.sh` |
| Go vet (status) | `go vet ./cmd/status/...` |
| Go vet (analyze) | `GOOS=darwin go vet ./cmd/analyze/...` |
| Go test (status) | `go test ./cmd/status/...` |
| Go build (status) | `go build ./cmd/status` |
| Go build (analyze) | `GOOS=darwin go build ./cmd/analyze` |
| Bats tests (partial) | `bats tests/*.bats` — pure logic tests pass; macOS-specific tests fail |
| Status TUI | `go run ./cmd/status` — runs and displays live metrics |

### What does NOT work on Linux

- `cmd/analyze` has `//go:build darwin` on `main.go` and `view.go`; must use `GOOS=darwin` for build/vet. Tests compile but cannot execute (darwin binary).
- Bats integration tests that depend on macOS paths (`~/Library/Caches`, etc.) will fail.
- `./bin/clean.sh --dry-run` and other shell modules require macOS filesystem layout.
- Universal binary builds (`lipo`) are macOS-only.

### Quality checks

See `CONTRIBUTING.md` for the full list. The key commands are:
- `./scripts/check.sh` — runs formatting, shellcheck, bats tests, and optimization checks
- `./scripts/run-tests.sh` — runs shellcheck, syntax, bats, Go tests, module loading, and integration tests

### Dev tools

`shellcheck`, `shfmt`, and `bats` are installed. `shfmt` is at `~/go/bin/shfmt` (already on PATH via `~/.bashrc`).
