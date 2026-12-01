# ThoughtKhoral Pi agent

[Worker specifications](.ai/specs/README.md) · [Documentation requirements](.ai/specs/what/public-documentation.md) · [Documentation index](docs/README.md)

The package pins Pi SDK 1.6.1 and validates the room text turn schema from
ThoughtKhoral contracts commit `a6c7d00e876246b24141c3e35119ac62de09b0fc`.
The container uses Node.js 24.15. Each accepted turn runs a fresh, text-only
SDK session with explicit resources, an empty tool list, and no native session
file. SQLite retains the task binding and terminal receipt.

The packaged worker listens on port 9093. Set
`THOUGHT_KHORAL_PI_WORKER_SECRET_FILE` to the mounted mediator bearer and
`THOUGHT_KHORAL_PI_WORKER_STATE_DIR` to a persistent, owner-only directory for
the worker UID. The runtime expects a local proxy at
`http://127.0.0.1:3128/v1/chat/completions`. The worker forwards only the pinned
model and authorized conversation projection. It sends the broker-validated
trigger as the current request and supplies earlier messages and decisions as
reference context. Provider authentication belongs to the proxy.

The public tests below use a loopback mock. A live run needs an accessible
self-hosted model endpoint and matching worker and proxy image pins.

- `POST /v1/turns` starts an authorized turn. It returns 202 while running and
  200 with a terminal receipt on exact replay. A changed binding returns 409.
- `GET /v1/receipts/{task}` returns 404 for an unknown task, 202 for an active
  task and 200 with its terminal receipt.
- A deadline abort produces a timeout receipt. Worker restart marks an in-flight
  receipt interrupted. Neither case publishes a partial reply.

Install and run the loopback worker fixtures from this directory.

```sh
npm ci --ignore-scripts
npm test
```

Build the image from this checkout and read its immutable local ID for the
platform profile.

```sh
podman build -f Containerfile -t localhost/thought-khoral-pi-agent:dev .
podman image inspect --format '{{.Id}}' localhost/thought-khoral-pi-agent:dev
```

Use the image ID as `THOUGHT_KHORAL_PI_WORKER_IMAGE` in the platform's opt-in
Pi profile. The platform owns credentials, network isolation and the composed
fixture. Its `scripts/smoke-pi-room.py` accepts this checkout with `--worker`.

See [LICENSE](LICENSE) and [NOTICE](NOTICE) for licensing. Dependencies are
pinned in [package-lock.json](package-lock.json).
