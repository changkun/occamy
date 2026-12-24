# Occamy

Occamy is a remote desktop gateway. `occamyd`, a single Go program
without cgo, connects to computers over VNC, RDP and SSH and to
Kubernetes pods, and shows each desktop or terminal in a web browser or
a Mac app, over a protocol of its own. Before you change the server, a
backend or the protocol, read [docs/architecture.md](docs/architecture.md).

## Layout

| Path | What it holds |
|------|---------------|
| `occamy.go`, `server/` | `occamyd`: the HTTP server, API v1, sign-in, sessions and streams |
| `protocol/` | Protocol v1: messages, handshake, golden files and test vectors |
| `internal/` | The rest of `occamyd`: `backend/{vnc,rdp,ssh,kubernetes}`, `rdp` (the RDP client), `session`, `stream` (one viewer), `encoder`, `codec`, `framebuffer`, `terminal`, `pacer`, `config`, `auth`, `keymap` |
| `client/` | The Go client of protocol v1; `occamy-web/`, the web client in React and TypeScript; `occamy-swift/`, the Mac app on the Go client |
| `docker/` | The image, the demo stack, and the end-to-end stack that adds `docker-compose.e2e.yaml` |
| `tests/` | End-to-end tests, which skip unless a stack is running |
| `bench/` | The benchmark against Guacamole; `bench/codecs` is a Go module of its own |
| `docs/`, `specs/` | The documentation, also published as the website; the design specs, indexed in `specs/README.md` |

## Commands

You need Go as `go.mod` says, Node.js 22.13+, 24 or 26+, and Podman with
a compose provider, or Docker with `CONTAINER_ENGINE=docker` on every
`make` command, as in CI. Run everything from the root.

```sh
make compile            # ./occamyd
go vet ./...
go test -race ./...     # the unit tests, as CI runs them: about 4 minutes
```

`make test` adds coverage, and leaves a `cover.html` to delete. `make lint`
needs golangci-lint v2: this puts CI's version beside any other you have.

```sh
GOBIN="${TMPDIR:-/tmp}/occamy-bin" go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@v2.15.0
PATH="${TMPDIR:-/tmp}/occamy-bin:$PATH" make lint
```

After a change to the web client, or to the protocol that it speaks:

```sh
go build -race -o "${TMPDIR:-/tmp}/occamy-webinterop" ./client/internal/webinterop
(cd client/occamy-web && npm ci && npm run lint && npm run typecheck && npm run build)
(cd client/occamy-web && OCCAMY_INTEROP_SERVER="${TMPDIR:-/tmp}/occamy-webinterop" GORACE=halt_on_error=1 npm test)
```

After a change to the Mac app or the Go client, run `make swift-test`,
which needs a Mac with Xcode 26 or later.

`make build`, `make run` and `make stop` build, start and stop a demo;
the [verify skill](.claude/skills/verify/SKILL.md) uses them to prove a
change in real sessions. [docs/development.md](docs/development.md) has
the soak, the integration and fuzz tests, the website and releases.
`make bench` and its variants measure for up to hours on an idle host,
so don't run them as a check.

## Branches and commits

- Branch from `master` with a short name for the topic, such as
  `clipboard-restrict`, and open a pull request to `master`. It merges
  with a merge commit once CI passes, never squashed or rebased, because
  the specs cite commit hashes.
- Keep each commit to one logical change that builds and passes its tests.
  Write `area: lowercase summary`, where the area is the package or
  directory, such as `server` or `docs, specs`, and say why in the body.
- Describe the change itself, not the request or conversation behind it.
  Add no co-author, attribution or session lines.

## Done means

- The checks above pass for what you touched, and the verify skill's
  steps pass if users could notice the change.
- New behaviour has tests, and a bug fix has a regression test.
- The same pull request updates the docs, by the rules for writing them
  in [CONTRIBUTING.md](CONTRIBUTING.md), the spec that covers the area,
  and `CHANGELOG.md` under `Unreleased` for what users can see.
- You report what you ran and what it printed, and name what you didn't.
