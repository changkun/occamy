---
name: verify
description: Prove that a change to Occamy works end to end. Builds the image, starts the end-to-end stack, opens VNC, RDP and SSH sessions, two of them through the web client in Chrome, and checks what comes back. Use before saying that a change to occamyd, the protocol, a backend, the web client or docker/ works.
---

# Verify a change end to end

You need Podman with a compose provider, Go, and Chrome. For Docker, add
`CONTAINER_ENGINE=docker` to every `make` command, as CI does, and write
`docker` for `podman` below. Run everything from the repository's root.
The steps take about a minute after an edit, and 3.5 minutes when the
demo servers' images have to be built.

## 1. Check that the stack is free to use

```sh
podman ps --format '{{.Names}} {{.Ports}}'
```

If containers named `occamy-…` are running, someone else may be using
them. Leave them alone and give your stack names and ports of its own,
in the shell that runs every later step:

```sh
export COMPOSE_PROJECT_NAME=occamy-verify OCCAMY_V1_PORT=15637 \
  OCCAMY_V1_DEBUG_PORT=15638 OCCAMY_IMAGE=occamy-verify:latest
```

## 2. Build and start

```sh
make build && make run E2E=1
```

`make run` starts the image that `make build` tagged, and doesn't build
`occamyd` or the web client itself. Run both after every edit, or the
tests pass on the old code. `E2E=1` adds the connections that the tests
open. `make run` returns once every service is healthy.

The first run builds the demo servers' images, and so does the first
after a newer Debian base image arrives. Have 5 GB of disk free for it:
with 3 GB, the `desktop` image fails with `no space left on device`. On
a Mac, that is the Podman machine's disk, which
`podman machine ssh df -h /var` shows. Look at what fills it before you
remove anything, since other projects may share the machine.

`make build` copies the whole checkout, so a Mac app build or a `.venv`
left in it makes each build slower and larger.

## 3. Open sessions

```sh
CI=true OCCAMY_E2E_V1_ENDPOINT="localhost:${OCCAMY_V1_PORT:-5637}" \
  go test -count=1 -v -failfast \
  -run '^(TestWebScreen|TestE2EV1|TestE2EV1SSH)$' ./tests/
```

| Test | What it proves |
|------|----------------|
| `TestWebScreen` | In a headless Chrome, the web client signs in, opens TigerVNC and RDP, gets a screen of the window's size at three pixel ratios, follows a resize, and ends the session |
| `TestE2EV1` | With the Go client, VNC and RDP desktops arrive, and typing reaches them |
| `TestE2EV1SSH` | With the Go client, a shell runs a command and returns its output |

Look for `--- PASS` on all three. The package prints `ok` even when
tests skip, which they do without `OCCAMY_E2E_V1_ENDPOINT`. `CI=true`
makes `TestWebScreen` fail rather than skip when it finds no Chrome;
`OCCAMY_E2E_CHROME` names one in an unusual place. A step that the page
doesn't reach fails after a minute.

For a change to a backend, the clipboard, sharing or reconnecting, run
the whole suite too, which takes about 4 minutes. In it,
`TestConnectionPressure` and `TestSoak` skip unless you ask for them, as
[docs/development.md](../../../docs/development.md#pressure-test-and-soak)
describes.

```sh
make e2e
```

## 4. Look at it

The tests don't look at what the web client draws or type into it. If
your change affects either, open `http://localhost:5637/static/` in a
browser (or your own port), and sign in as `demo` with the password
`occamy`.

1. Open **SSH**, type `echo verify-$((6*7))` and press Return. The
   terminal shows `verify-42`.
2. Open **Desktop (XFCE) over VNC** for a change that affects desktops.
   It shows a desktop with a panel along the top.
3. **End session** returns to **Connections**.

## 5. When a step fails

`occamyd`'s log names each session and why it ended:

```sh
(cd docker && podman compose logs --tail 50 occamy-v1)
```

The other services are `desktop`, `ssh`, `vnc`, `tigervnc` and `rdp`.
[docs/debugging.md](../../../docs/debugging.md) explains the messages.

## 6. Stop

```sh
make stop
```

This keeps the images, so the next run is quicker. Don't run
`make clean` on a shared machine: it also removes the demo servers'
images and older untagged builds.
