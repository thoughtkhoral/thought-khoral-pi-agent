# Pi agent documentation

The [worker README](../README.md) covers the standalone test and image build.
The [implementation specification](../.ai/specs/how/pi-room-worker.md) defines
the runtime and platform boundaries. Standalone worker tests use synthetic
requests and a loopback provider. The local platform Task 4 fixture used two
Keycloak identities and a self-hosted model to verify shared replies and reload.
[Workspace acceptance record](https://github.com/thoughtkhoral/thought-khoral/blob/docs/task9-acceptance-resumption-20261130/.ai/specs/how/pi-room-integration-plan.md)
