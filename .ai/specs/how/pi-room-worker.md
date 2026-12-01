# Pi room worker implementation

The Node process exposes authenticated `POST /v1/turns` and
`GET /v1/receipts/{task}` on port 9093. It validates the vendored text-turn
schema from contracts revision `a6c7d00e876246b24141c3e35119ac62de09b0fc`.
The SQLite ledger binds task, input digest, and terminal result. On restart,
an uncertain in-flight receipt becomes interrupted. The pinned Pi SDK opens
a fresh in-memory session for each turn with tools disabled.

The worker validates that the last ordered entry matches the task's trigger
event, revision and human requester. The provider receives two text messages.
The system message explains how to interpret the JSON user message, which
contains the validated trigger text in `request` and earlier authorized entries
and decisions in `context`.

The Containerfile builds from this checkout and runs as UID 10001. Platform
supplies an immutable image reference, the invocation secret, state volume
and an isolated loopback proxy. Tests use a loopback mock and synthetic input.
[Worker README](../../../README.md)
