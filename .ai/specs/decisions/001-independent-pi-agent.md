# 001 — Independent Pi agent repository

The Pi SDK worker is independently versioned so changes to the harness, its
dependencies and package can be tested and released on their own cycle. The
platform composes the reviewed image and owns provider credentials, the
proxy and egress policy. The room gateway owns admission and persistence,
and the agent gateway owns mediation. The contracts repository defines the
shared text-turn schema.
