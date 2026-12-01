# OpenHands Firecracker on AWS Lambda MicroVMs

This Docker Compose pilot runs the OpenHands Agent Server inside AWS Lambda
MicroVMs. Enterprise, Canvas, PostgreSQL, Redis, and the runtime gateway run
on your Compose host. With preview wake enabled, a GET to an existing app
preview URL can resume its suspended VM and serve the original process.

## What you get with Lambda MicroVMs

- **Run agents in Firecracker VMs.** Start a normal Canvas conversation and
  run tools inside a VM launched from a pinned Agent Server image. The
  Enterprise app and its persistent storage run on the Compose host.
- **Pause and resume the same workspace.** Use the
  [matching Canvas Pause build](canvas/README.md) to pause an idle or finished
  conversation. Resuming the same VM restores its files, running processes,
  and in-memory app state.
- **Wake an app by opening its preview URL.** Enable preview wake and open
  the original HTTPS link from the trial network. The gateway resumes the
  VM and forwards the request, even with Canvas closed. It shares one
  resume across simultaneous requests to the same VM.
- **Read saved chat while the VM is asleep.** Canvas loads conversation
  text and tool history that Enterprise has saved. You can scroll back
  through older pages while the runtime is suspended or reconnecting.
- **Set trial limits.** Choose the VM lifetime and sandbox capacity. You
  can also enable agent-idle suspension after testing the manual flow.

Use a dedicated evaluation deployment and restrict the app and preview
origins to your trial network. AWS counts both running and suspended time
toward the VM's lifetime of up to eight hours. After AWS expires the VM,
its preview stops serving and the saved conversation remains available in
Enterprise.

## Before you start

This guide is for someone who can run Docker Compose and sign in to OpenHands.
Ask your AWS and DNS administrator to help with [step 1](#1-prepare-the-aws-image-and-credentials)
and provide the hostnames, TLS certificates, and trial network range for step 2.
Once you have those, the rest of the installation uses the commands below.

Keep two directories on the Linux host. This repository holds the Firecracker
package. The existing Enterprise evaluation directory holds its Compose files
and configuration. You will add a `lambda.env` file there.

| Requirement | What to prepare |
| --- | --- |
| OpenHands | A licensed Enterprise Docker Compose evaluation deployment with Canvas and permission to pull the images. |
| Compose host | A Linux host with Docker Engine and Compose **2.24.4 or later**, disk space for the images and database, and AWS API egress. |
| AWS | A Region with Lambda MicroVM access, an active x86-64 guest image, and an image-scoped runtime role. |
| HTTPS | Three distinct origins for the OpenHands app, the runtime gateway, and guest callbacks. Use valid TLS certificates and restrict app and preview traffic to the trial network. |
| Model | A working model profile in the trial organization. The Agent Server needs to reach the configured inference endpoint. |

Start by following the [stock Enterprise Compose instructions](https://github.com/OpenHands/enterprise/blob/c6191be/README.md#run-locally-with-docker-compose).
Sign in as the owner of the evaluation organization and start one stock
Docker-backed conversation. Save the original Compose file list and make a
database backup before switching providers.

You are ready to proceed when you can open Canvas, send a test message, and
see a reply from the Docker-backed conversation.

## 1. Prepare the AWS image and credentials

Follow the [image and IAM walkthrough](docs/SETUP.md#1-prepare-aws-and-build-the-guest-image)
or ask your AWS administrator to provide these four items:

| What to collect | Where it goes in `lambda.env` |
| --- | --- |
| AWS Region | `AWS_REGION` |
| The active guest image's ARN (resource identifier) and version | `LAMBDA_MICROVM_IMAGE_ARN` and `LAMBDA_MICROVM_IMAGE_VERSION` |
| A short-lived AWS credentials file for the image-scoped runtime role, including its session token | `LAMBDA_AWS_CREDENTIALS_FILE` |
| The bootstrap key file used when the guest image was built | `LAMBDA_INIT_KEY_FILE` |

The image should show `CREATED` and the exact version should be active.
Put both files on the Compose host where UID/GID **42420** can read them.
The [permissions and renewal steps](docs/SETUP.md#2-give-compose-a-scoped-aws-role)
show how to refresh the AWS session when it expires.

## 2. Configure HTTPS and Compose

Configure the stock Compose app origin in its existing `.env`. From this
checkout, build the adapter image, then copy the environment example into
your dedicated evaluation directory. See [Release compatibility](#release-compatibility)
for the build command for Enterprise 1.103.0.

```bash
# Run from the Firecracker repository. Replace the example directory.
export LAMBDA_PACKAGE="$PWD"
export ISOLATED_COMPOSE_DIR="/opt/openhands-evaluation"
docker build -f docker/enterprise.Dockerfile -t openhands-lambda-enterprise:1.88.0 .

cd "$ISOLATED_COMPOSE_DIR" &&
  test -f docker-compose.yml &&
  test -f docker-compose.https.yml &&
  test -f .env &&
  (umask 077; cp "$LAMBDA_PACKAGE/compose/lambda.env.example" lambda.env)
```

If the copy does not create `lambda.env`, check that
`ISOLATED_COMPOSE_DIR` points to your existing Enterprise installation.

Set the following in `lambda.env`. The names and addresses below are
examples. Use absolute paths for the two mounted files.

```dotenv
AWS_REGION=us-west-2
LAMBDA_MICROVM_IMAGE_ARN=<active-guest-image-arn>
LAMBDA_MICROVM_IMAGE_VERSION=<pinned-image-version>
LAMBDA_AWS_CREDENTIALS_FILE=/opt/openhands-secrets/aws-credentials
LAMBDA_INIT_KEY_FILE=/opt/openhands-secrets/lambda-init-key
LAMBDA_RUNTIME_HOST=runtime.example.com
LAMBDA_CALLBACK_HOST=callbacks.example.com
LAMBDA_OPERATOR_CIDR=192.0.2.0/24
LAMBDA_PREVIEW_WAKE=true
LAMBDA_SANDBOX_IDLE_SECONDS=0
LAMBDA_VM_LIFETIME_SECONDS=1800
LAMBDA_SANDBOX_LIMIT=2
```

In the stock `.env`, set `WEB_HOST` to the app hostname (for example,
`openhands.example.com`) and `WEB_URL` to its full HTTPS URL
(`https://openhands.example.com`). Point all three DNS names to the Compose host.

- **App** is where people sign in to Canvas.
- **Runtime** is where browsers connect to the sandbox and app previews.
- **Callbacks** is where the VM sends saved conversation events back to
  OpenHands. The sample edge requires a session key on those routes.

Use bare hostnames in `WEB_HOST`, `LAMBDA_RUNTIME_HOST`, and
`LAMBDA_CALLBACK_HOST`. Set `LAMBDA_OPERATOR_CIDR` to the IP range your
administrator gives you for the trial, such as a corporate VPN's egress
range. The example range in the config is for documentation.
A reverse proxy or network boundary should preserve those separate roles.
The guest must reach the callback and model origins over HTTPS. If the host
is reachable only from a restricted network, use a pre-issued certificate
or DNS-based certificate validation. Limit callback ingress to the guest
network where practical. Check callback reachability again when a guest
egress address changes.
See [routing details](docs/SETUP.md#3-configure-routing-and-start-the-adapter).

Start with idle suspension disabled and pause explicitly during the first
validation. To test automatic suspension afterward, set
`LAMBDA_SANDBOX_IDLE_SECONDS` to your desired agent-idle threshold and
recreate the app and worker. Choose the VM lifetime to fit your evaluation
window. It starts at VM creation and continues through pause and resume.

From the dedicated Compose directory, keep the same file order for every
operation. In Bash:

```bash
lambda_compose() {
  docker compose --env-file .env --env-file lambda.env \
    -f docker-compose.yml -f docker-compose.https.yml \
    -f "$LAMBDA_PACKAGE/compose/docker-compose.lambda-microvm.yml" \
    -f "$LAMBDA_PACKAGE/compose/docker-compose.lambda-edge.yml" "$@"
}

lambda_compose config --quiet
lambda_compose up -d --wait
lambda_compose ps

# Replace these URLs with the app and runtime URLs you configured.
curl --fail --silent --show-error https://openhands.example.com/alive
curl --fail --silent --show-error https://runtime.example.com/alive
```

Run the checks from the trial network. Both URLs should return HTTP 200.
The app and gateway should be running in `lambda_compose ps`. If a check
fails, use the troubleshooting table below before launching a VM.

Use the [pinned Canvas build](canvas/README.md) for the pilot's explicit
Pause button. If you use stock Canvas without the Pause button, use the Sandbox V1
`POST /api/v1/sandboxes/{sandbox_id}/pause` operation with authenticated
access to the trial organization.

## 3. Prove wake from the actual preview URL

1. Start a Canvas conversation in the existing trial organization using
   the `lambda-agent-server` Sandbox Spec. Ask it to create a marker and run
   a small HTTP app bound to `0.0.0.0:12000`. The
   [synthetic preview app](validation/preview_probe.py) exposes a boot
   marker and an in-memory counter for the test.
2. Copy the HTTPS preview URL and confirm it works from the trial network.
   The port-12000 form is
   `https://runtime.example.com/<sandbox-id>/12000/`. Canvas worker
   previews normally use ports 8011 or 8012.
   To check the process independently, run these from the trial network
   with the URL copied from step 2. Keep its trailing slash.

   ```bash
   PREVIEW_URL='https://runtime.example.com/<sandbox-id>/12000/'
   curl --fail --silent --show-error "${PREVIEW_URL}state"
   curl --fail --silent --show-error -X POST "${PREVIEW_URL}check"
   ```

   Record the `boot` value and the incremented `count`.
3. Pause the sandbox and confirm that AWS reports `SUSPENDED`. Keep the
   conversation closed and use the same HTTPS preview URL again. The first
   GET should reach the app after wake. Check that the marker and counter
   match their pre-pause values.
4. Separately qualify history. Use a conversation with enough events for
   more than one results page. In a fresh authenticated Canvas context,
   open it after suspension and confirm an older message and its tool
   result appear while the sandbox is still suspended or resuming. Record
   history visibility and runtime readiness separately.
5. Delete the disposable sandbox through OpenHands and confirm AWS reports
   termination. The old preview URL returns HTTP 404 after OpenHands deletes
   the sandbox record.

The [verification guide](docs/VALIDATION.md) covers negative cases,
latency measurements, and cleanup. In the December 1 isolated AWS run,
the existing HTTPS preview returned in 0.97 seconds and kept the original
app process. Fresh stock and pinned Canvas sessions both paginated back
to the older event while the VM remained suspended. The browser test held
Canvas's automatic resume request to verify that history loads independently.

## Troubleshoot and roll back

| Symptom | Check |
| --- | --- |
| App or preview returns 403 | Confirm the request comes from the configured trial network. |
| Preview returns 404 | Check the sandbox ID, runtime origin, and port. Port 12000 is available when preview wake is enabled. |
| Preview returns 409 | Confirm wake is enabled, use GET or HEAD to wake a suspended VM, and check the current sandbox allocation. |
| Preview returns 503 with `Retry-After` | Allow the existing wake to complete and retry the GET. |
| Preview returns 410 | Confirm the VM's expiry or termination in AWS. Start a new sandbox and use its new preview URL. |
| History is incomplete | Verify the guest can reach the callback origin and that an older event was persisted in Enterprise. |
| AWS calls stop working | Check the status and expiry of the image-scoped credentials mounted in all three services. |

To disable wake, set `LAMBDA_PREVIEW_WAKE=false` and recreate the gateway.
To restore the original provider, use the original Compose file list and
retain the database and application storage. See the
[operator walkthrough](docs/SETUP.md), [preview design](docs/PREVIEW_WAKE.md),
and [provider status](provider.json) for the current validation boundaries.

## Release compatibility

The main walkthrough uses the default images. The Enterprise adapter applies
a source patch to a pinned base image. Each newer release needs a build and
the [verification checks](docs/VALIDATION.md) on an isolated deployment.

| Enterprise | Canvas | Agent Server guest | Verified |
| --- | --- | --- | --- |
| 1.88.0 | Stock 1.35.0 and pinned 1.35.0 Pause build | 1.60.1-python | HTTPS preview wake and older history while suspended. The pinned build also passed the Canvas Pause check. |
| [1.103.0](https://github.com/OpenHands/enterprise/releases/tag/1.103.0) | Stock 1.47.0 and patched 1.47.0 Pause build | 1.60.1-python | Native conversation startup, HTTPS preview wake, and older history on stock Canvas. The patched build passed the Pause button and same-app preview wake checks. |

The optional [Canvas Pause patches](canvas/README.md) are version-specific.
Pick the patch for your Canvas release. Use stock Canvas if you prefer to
pause through the Sandbox V1 API.

On the isolated 1.103.0 trial, the original HTTPS preview woke the VM in
0.96 seconds and preserved the app's state. A fresh Canvas 1.47 session
loaded six pages and displayed older history in 5.54 seconds while the VM
remained suspended. The history test held the browser's automatic resume
request while it checked the older page.

### Install with Enterprise 1.103.0

Use the [Enterprise 1.103.0 Compose files](https://github.com/OpenHands/enterprise/tree/1.103.0)
for the stock installation. For an existing evaluation stack, back up the database
and application filestore before upgrading. In step 2, build the adapter with
the verified 1.103.0 base image from the Firecracker repository.

```bash
sed '1s|^FROM .*|FROM ghcr.io/openhands/enterprise-server@sha256:0ff5ae2e075c7b2ce503457318b1bff7dd669d127760c240f582586c27a3d2fc|' \
  docker/enterprise.Dockerfile |
  docker build -f - -t openhands-lambda-enterprise:1.103.0 .
```

Set `LAMBDA_ENTERPRISE_IMAGE=openhands-lambda-enterprise:1.103.0` in
`lambda.env` and continue the walkthrough. The stock Compose files for this
release select Canvas 1.47.0. Use the same pinned guest image as the default
walkthrough. To pause directly from Canvas, add the
[Canvas 1.47.0 Pause build](canvas/README.md#build-for-an-isolated-origin).
