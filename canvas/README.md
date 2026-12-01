# Add the Pause button to Canvas

Choose the patch that matches the Canvas image in your Enterprise Compose
release. The Firecracker adapter advertises `sandbox_supports_runtime_pause`.
Canvas shows **Pause** in the conversation header when the selected VM is
running and the agent is idle or finished.

| Enterprise | Canvas source revision | Patch |
| --- | --- | --- |
| 1.88.0 | `934612b3b6cee05d3a4400b98b48a9c69215401d` | [Canvas 1.35.0](canvas-1.35.0-provider-pause.patch) |
| 1.103.0 | `v1.47.0` | [Canvas 1.47.0](canvas-1.47.0-provider-pause.patch) |

## Build for an isolated origin

Use Node 24 and npm with the lockfile in the upstream checkout. This example
builds Canvas 1.47.0. For 1.35.0, substitute its revision and patch from the
table.

```sh
export PROVIDER_PACKAGE=/absolute/path/to/openhands-aws-microvm-compose
export CANVAS_REF=v1.47.0
export CANVAS_PATCH=canvas-1.47.0-provider-pause.patch
git clone --filter=blob:none https://github.com/OpenHands/OpenHands.git canvas-pilot
cd canvas-pilot
git checkout --detach "$CANVAS_REF"
git apply --check "$PROVIDER_PACKAGE/canvas/$CANVAS_PATCH"
git apply "$PROVIDER_PACKAGE/canvas/$CANVAS_PATCH"
npm ci
VITE_BASE_PATH=/canvas VITE_CANVAS_RECOVERY_PILOT_ORIGIN=https://openhands.example.com npm run build
```

Use your actual isolated HTTPS origin in the build. Set
`AGENT_CANVAS_LOCK_TO_CLOUD` to the same origin on the stock Canvas service.
The [Canvas Compose override](docker-compose.canvas-pause.yml) mounts the build
read-only at `/opt/agent-canvas/frontend`. Starting in the Canvas checkout after
the build, run these commands in the Bash session where you defined the
[`lambda_compose` function](../README.md#2-configure-https-and-compose).

```bash
export CANVAS_PILOT_BUILD="$PWD/build"
cd "$ISOLATED_COMPOSE_DIR"
CANVAS_OVERRIDE="$PROVIDER_PACKAGE/canvas/docker-compose.canvas-pause.yml"
lambda_compose -f "$CANVAS_OVERRIDE" config --quiet
lambda_compose -f "$CANVAS_OVERRIDE" up -d --wait --no-deps canvas-server
```

Keep the Canvas override in subsequent Compose commands. Open a finished
conversation and confirm **Pause** appears next to the conversation name.

## Validate

Run the Pause and reopen test below using one disposable
conversation and [the preview fixture](../validation/preview_probe.py). Record the
provider spec, image version and backend patch. The browser accepts
credentialed preview origins at `<sandbox-id>.preview.<app-host>`.
The legacy AWS and E2B preview paths depend on the pilot origin and a
conversation tagged `canvasrecoverypilotpreview=true`. Configure the
AWS demo runtime host as `runtime-repo.<app-host>` for that path and
use synthetic preview content.

The existing checkpoint recovery hooks are gated on the backend's
`recovery_available` field and the configured pilot origin. Sandbox Pause
and resume alone do not qualify post-expiry workspace recovery.

On the isolated Enterprise 1.103.0 stack, the Canvas 1.47.0 build passed
type checking and 66 focused tests. Clicking **Pause** suspended the VM and
returned to the conversation list. Opening the same HTTPS preview woke the
VM and restored the original app process and in-memory state.

The earlier Canvas 1.35.0 build also verified the Pause button and older
paginated history while its VM was suspended.

## Time Pause and reopen in Chromium

Create one owned synthetic conversation, deliver a distinct history marker
to Enterprise, and start the shared preview fixture. Use the exact
workspace, callback, and preview configuration from the provider's guide.
Run on a host that can reach both allowed browser origins. An operator
should capture the browser storage state for the disposable account only.
For example, use Playwright's `codegen --save-storage` option and close the
browser after signing in.

Keep browser storage state and fixture identifiers in an ignored `.private/`
directory. Use these fields in `.private/canvas-fixture.json`:

```json
{
  "isolated": true,
  "origin": "https://openhands.example.com",
  "storageState": ".private/canvas-storage.json",
  "principalId": "a0000000-0000-0000-0000-000000000001",
  "orgId": "a0000000-0000-0000-0000-000000000002",
  "conversationId": "a0000000-0000-0000-0000-000000000003",
  "sandboxId": "fixture-sandbox",
  "title": "Synthetic provider fixture",
  "historyMarker": "OpenHands provider history marker",
  "preview": "https://fixture-sandbox.preview.openhands.example.com/",
  "authenticatedPreview": true,
  "checkPausedPreview": true
}
```

For an older AWS or E2B pilot preview without a browser auth challenge, set
`authenticatedPreview` to false. Enable `checkPausedPreview` only when
the provider's documented preview route returns HTTP 409 while paused.

```sh
npm install --prefix canvas --no-save playwright@1.61.1
npx --prefix canvas playwright install chromium
node canvas/smoke.mjs .private/canvas-fixture.json
```

The runner checks account and sandbox ownership, clicks Pause, reads
persisted history while the VM remains paused, and reopens the original
conversation. It emits only milestone timings and the pass result. Check
the provider's actual VM ID before and after to distinguish a native
resume from memory restore into a replacement. Retire the fixture with
the provider's documented cleanup. A failure may leave the sandbox paused,
so inspect its state before trying again.
