READ ${CODE_ROOT:-$HOME/Code}/agent-scripts/AGENTS.md BEFORE ANYTHING (skip if missing). If missing, also try: $HOME/repos/agent-scripts/AGENTS.md

# AGENTS.md

## Project

- Agent Deck is a terminal session manager for AI coding agents.
- The module is `github.com/asheshgoplani/agent-deck`.
- Use Go 1.26.0.
- The supported platforms are macOS, Linux, and Windows through WSL.
- The project uses the MIT License.

## Map

- `cmd/agent-deck/` contains the CLI entry point and commands.
- `internal/ui/` contains the Bubble Tea TUI.
- `internal/session/` contains session and group management.
- `internal/tmux/` contains tmux integration and status detection.
- `internal/mcppool/` contains MCP pool and proxy implementations.
- `internal/platform/` contains platform-specific behavior.
- `skills/agent-deck/` contains the Agent Deck skill and reference documents.
- `skills/session-share/` contains session export and import scripts.
- `site/` contains the static website.
- `demos/` contains recorded demos and source tapes.
- `.github/workflows/` contains CI, release, notification, and Pages workflows.

## Commands

- `make build` builds `./build/agent-deck`.
- `make run` runs the CLI directly.
- `make dev` runs with `air` and installs it when missing.
- `make test` runs `go test -v ./...`.
- `make fmt` runs `go fmt ./...`.
- `make lint` runs `golangci-lint run` and installs the linter when missing.
- `go build -v ./...` matches the CI build command.
- `go test -v ./...` matches the CI and release test command.
- `make install-user` installs the binary in `$HOME/.local/bin`.
- `make release` builds Darwin amd64, Darwin arm64, and Linux amd64 binaries.

## Rules

- Run `make fmt` before a commit.
- Add tests for new functionality.
- Keep tests deterministic and independent of external state.
- Follow existing code patterns.
- Update documentation when behavior changes.
- Use clear commit prefixes such as `feat:`, `fix:`, `docs:`, and `refactor:`.
- Keep GoReleaser builds free of CGO with `CGO_ENABLED=0`.
- Preserve Linux and Darwin release builds for amd64 and arm64.
- Keep `README.md`, `LICENSE`, and `CHANGELOG.md` in release archives.
- Do not commit or expose `HOMEBREW_TAP_GITHUB_TOKEN`.
- Use `skills/agent-deck/references/troubleshooting.md` for troubleshooting and uninstall guidance.
