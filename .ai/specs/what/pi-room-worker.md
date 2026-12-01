# Pi room worker requirements

Run a bound text turn with the pinned Pi SDK and return one terminal receipt.
Use a fresh in-memory session with explicit resources and no executable tools.
Keep the receipt durable across retries and restart. Accept authorized context
from the mediator and communicate upstream through the configured loopback proxy.
Use the human trigger bound to the invocation as the current request. Use prior
messages and decisions only as reference context.

The worker has its own build and tests. Platform deployment and live room
acceptance are evaluated separately from the standalone worker checks.
