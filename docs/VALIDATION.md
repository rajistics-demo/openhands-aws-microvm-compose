# Validate the AWS pilot

Use an isolated Enterprise organization and a synthetic workspace. Keep raw
provider responses, screenshots, signed URLs, tokens and logs private.

1. Start a Canvas conversation with the AWS spec. Confirm a user message and
   completed tool action are visible in Enterprise history.
2. Copy [preview_probe.py](../validation/preview_probe.py) into the test
   workspace and run it on `0.0.0.0:8011`. Create a separate uncommitted
   workspace marker. Open the worker preview URL and click **Check live process**.
   Record the boot marker and counter.
3. With the agent idle, click **Pause** in the provider-aware Canvas build.
   On stock Canvas, use the Sandbox V1 pause route for a lifecycle-only run.
   Confirm AWS reports `SUSPENDED`. With preview wake disabled, the preview
   should return 409. Verify Enterprise history is still readable in a fresh
   Canvas session while the VM remains suspended. Exercise pagination with
   an older user message and its completed tool result.
4. Reopen the original conversation and time history visibility and a successful
   preview button response from that click. For an API-only lifecycle test,
   explicitly resume through Sandbox V1 and record that scope. Confirm the
   provider reports `RUNNING`; the marker, boot token and in-memory counter
   should survive. Check a second genuine workspace action.
5. Delete the disposable sandbox using Enterprise and verify AWS termination.
   Remove task-owned image versions, S3 artifacts, temporary role credentials,
   and other provisioned resources as appropriate. Restore the original Compose
   overlay list and remove only the AWS sidecar to return to the prior provider.
   Keep Postgres and application storage during rollback.

## Preview wake

Repeat the smoke with [preview wake enabled](PREVIEW_WAKE.md). Run the test
app on port 12000 and use the existing trusted edge. Start with a live
preview response, then pause the VM. Send concurrent GETs to the original
preview URL without opening Canvas. Expect one resume, successful responses
with the same boot marker and counter, and recorded running state. Confirm
that a POST, a request to the Agent Server port, a missing sandbox, and a
request outside the allowed network cannot initiate wake. Verify a full
sandbox allocation returns 409 and a terminated VM returns 410.

## Validation scope

Earlier isolated Compose pilots verified callbacks, native tool execution,
preview and lifecycle behavior, and 25- and 50-VM cohorts. The historical
Canvas Pause and expiry demonstrations used additional Canvas and recovery
changes. This package contains the standard Sandbox V1 path and the shared
backend Pause capability. Use the acceptance test above to qualify the
particular Canvas build, topology, credentials and guest image you choose.

The December 1 isolated AWS Compose deployment used the pinned Enterprise
1.88.0 image and a valid public TLS certificate. A GET to the existing
port-12000 preview returned in 0.97 seconds with the original boot marker
and counter. Fresh stock and pinned Canvas sessions loaded six event pages
while a controlled browser check held auto-resume. The older user message
was visible and the matching completed tool event appeared in Canvas's
history response. An independent AWS read confirmed suspension.

The isolated deployment used a synthetic model, a trusted-network app and
preview edge, and the exact test VM's egress address for callbacks. The
full Enterprise regression suite and rollout to a customer network remain
outside this run.
