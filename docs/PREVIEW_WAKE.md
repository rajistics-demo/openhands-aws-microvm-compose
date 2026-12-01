# Wake Firecracker previews on access

## Problem and design

An idle development app should answer from its existing preview URL after the
sandbox suspends. Opening a conversation should also render the saved chat while
the runtime reconnects. AWS Lambda MicroVMs restore memory and disk on resume,
with a per-VM lifetime of up to eight hours including suspension.

E2B validates same-sandbox recovery with the original workspace and process.
Its provider reconnect can trigger resume. MARS validates bounded warm
inventory for new starts and a gateway that keeps provider credentials on the
control plane. Apply the same separation here. A preview wakes the particular
VM that owns the app. New Firecracker sandboxes still start from a reusable
image snapshot. A warm pool can be evaluated independently against measured
new-chat latency.

## Preview request

1. Configure `LAMBDA_PREVIEW_WAKE=true` on the trusted runtime gateway. The
   supplied Caddy edge restricts app and runtime traffic to the operator CIDR.
2. Run the app on `0.0.0.0:8011`, `:8012`, or `:12000`. The first two are
   Canvas worker ports. The third has a direct gateway path
   `https://runtime.example.com/<sandbox-id>/12000/` when enabled.
3. An allowed GET or HEAD to that path can resume an app-owned suspended VM.
   The gateway checks admission capacity, coordinates with app pause and
   resume through Postgres, and shares concurrent wake requests for that VM.
   AWS tokens stay server-side. The gateway forwards the original request
   once the VM is running. It returns a retryable 503 if wake exceeds twelve
   seconds, or 410 when AWS reports the VM is gone.
4. App requests can continue once the app is reachable. Mutation requests,
   WebSocket handshakes, Agent Server ports, and editor ports never initiate
   preview wake.

`LAMBDA_SANDBOX_IDLE_SECONDS` optionally configures OpenHands' existing
agent-idle suspension rule. Zero leaves that rule disabled. Agent inactivity
and website traffic have distinct lifecycles. For workloads that do substantial
background work, qualify the chosen idle policy with that workload.

## History and expiry

Persisted conversation events use the Enterprise history API. Validate that a
fresh Canvas session with a multi-page conversation renders prior events while
provider state remains suspended or resuming. Confirm callbacks have actually
persisted the events. The preview feature uses the existing conversation and
event storage.

After provider expiry, the pilot returns 410. Stable URLs across expiration
require a durable app identity, a recoverable workspace and explicit app
startup configuration for the replacement VM. The separate checkpoint pilot
can inform this work. Application databases and other durable data should have
storage that survives a VM replacement.

## Rollout and acceptance

Run the [lifecycle validation](VALIDATION.md) on an isolated Compose deployment.
Confirm the existing preview link serves the original boot marker and counter
after an HTTP-only wake, and check feature-off behavior, capacity denial,
concurrent requests, and expiry. Measure time to browser history, a ready
composer, and a working preview separately.

The current rollout uses the existing trusted-network edge. Broader customer
access needs authenticated, sandbox-bound preview sharing and a guest-content
origin isolated from the control plane. Qualify unauthorized requests before
enabling a customer ingress. Set `LAMBDA_PREVIEW_WAKE=false` and recreate the
gateway to roll back the wake path.
