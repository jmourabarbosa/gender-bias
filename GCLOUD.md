# Google Cloud setup (project `rnnbrain`)

Research credits ($5K) are linked to billing account `01285A-D36ACD-ECD092`.

## What is already done

| Item | Status |
|---|---|
| APIs enabled: Vertex AI, Compute Engine, Gemini API, IAM, Cloud Quotas, Storage, Org Policy | done |
| Service account `gb-runner@rnnbrain.iam.gserviceaccount.com` with roles: Vertex AI User, Compute Admin, Service Account User, Storage Admin, Service Usage Consumer | done |
| JSON key for the service account | done (`gb-runner-key.json`, kept outside the repo). Key creation allowed for project `rnnbrain` only |
| Gemini through Vertex AI | works: `gemini-3-flash-preview`, `gemini-3.1-pro-preview` (location `global`) |
| GPU quota | **0 GPUs (all regions)**. Auto-denied on day 1 (new project). Retry in 1–2 days |

## Getting a JSON key (no Google login needed afterwards)

Already done on 2026-12-10. For reference, new organizations block service-account keys by default; to allow keys **only in this project**,
an org admin opens the Cloud Console:

1. IAM & Admin → IAM → select the **organization** `palerma-org` → grant yourself **Organization Policy Administrator**.
2. IAM & Admin → Organization Policies → select **project `rnnbrain`** → *Disable service account key creation* →
   Manage policy → Override parent's policy → Enforcement **Off** → Save.
3. Create the key:

   ```bash
   gcloud iam service-accounts keys create gb-runner-key.json \
     --iam-account=gb-runner@rnnbrain.iam.gserviceaccount.com
   ```

Treat the file like a password. Never commit it. `*.json` keys belong outside the repo.

## Using the key

```bash
gcloud auth activate-service-account --key-file=gb-runner-key.json
gcloud config set project rnnbrain
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/gb-runner-key.json   # used by Python libraries
```

## Gemini (Vertex AI) from Python

```bash
pip install google-genai
```

```python
from google import genai
client = genai.Client(vertexai=True, project="rnnbrain", location="global")
r = client.models.generate_content(model="gemini-3-flash-preview", contents="Hello")
print(r.text)
```

Calls through Vertex AI bill to the project, so the credits cover them.

## CPU / GPU servers (Compute Engine)

CPU VM (works now; quota 12 vCPUs total, increase to 48 requested):

```bash
gcloud compute instances create cpu-box --zone=us-central1-a \
  --machine-type=e2-standard-8 --image-family=debian-12 --image-project=debian-cloud
gcloud compute ssh cpu-box --zone=us-central1-a
```

GPU VM (only after GPU quota is granted). L4 with drivers and PyTorch preinstalled:

```bash
gcloud compute instances create gpu-box --zone=us-central1-a \
  --machine-type=g2-standard-8 --accelerator=type=nvidia-l4,count=1 \
  --maintenance-policy=TERMINATE --boot-disk-size=200GB \
  --image-family=pytorch-latest-gpu --image-project=deeplearning-platform-release \
  --metadata=install-nvidia-driver=True
```

**Stop VMs when not in use**. They bill per second while running:

```bash
gcloud compute instances stop gpu-box --zone=us-central1-a
gcloud compute instances list
```

## GPU quota

Current: `GPUS_ALL_REGIONS = 0`. Each region allows 1 L4 and 1 T4, but the global 0 blocks them all.
Requests filed on 2026-12-10: GPUs all regions → 4 (denied), then → 1 (denied); L4 us-central1 → 4 and
CPUs all regions → 48 (pending).

To retry (in 1–2 days): Console → IAM & Admin → **Quotas & System Limits** → filter
`GPUs (all regions)` → Edit → ask for 1–4, with a justification mentioning academic research
and research credits. If denied again, open a billing/quota support case, citing the research
credits grant.

Check budget/credits: Console → Billing → Credits.

## Using this from a new Claude Code cloud session

The key is not in the repo, so a new session needs it supplied:

- **Quickest:** attach `gb-runner-key.json` to your first message and say "activate this GCP key".
- **Permanent (set up 2026-12-29):** the Default environment has a setup script that logs gcloud in
  automatically whenever a `GCP_SA_KEY` variable exists. To turn it on: in the cloud environment settings (environment menu → Edit), add an environment
  variable `GCP_SA_KEY` containing the whole JSON. Only do this on a *personal* environment: values
  there are plain text. Then each session runs:

  ```bash
  echo "$GCP_SA_KEY" > ~/gb-runner-key.json && chmod 600 ~/gb-runner-key.json
  export GOOGLE_APPLICATION_CREDENTIALS=~/gb-runner-key.json
  gcloud auth activate-service-account --key-file=~/gb-runner-key.json
  gcloud config set project rnnbrain
  ```

**Gotcha in cloud sessions:** the sandbox presets `CLOUDSDK_AUTH_ACCESS_TOKEN`, which overrides any
gcloud login and makes calls fail with `UNAUTHENTICATED`. Run gcloud as
`env -u CLOUDSDK_AUTH_ACCESS_TOKEN gcloud ...` (or `unset CLOUDSDK_AUTH_ACCESS_TOKEN` first).

Cloud sessions have no SSH. Claude there can create, start and stop VMs, call Gemini, and move files
through Cloud Storage, but not open a shell on a VM. For hands-on GPU work, SSH into the VM from your
laptop (or the Console's SSH button) and run Claude Code on the VM itself:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

## Current machines

| Name | Type | Zone | Notes |
|---|---|---|---|
| `cpu-box` | e2-standard-4 (4 vCPU, 16 GB) | us-central1-a | ~$0.13/h while running |
| `gpu-box` | n1-standard-32 (32 vCPU, 120 GB) + 1× NVIDIA T4 (16 GB), PyTorch 2.9 image, Claude Code + tmux preinstalled | us-east1-c | ~$1.90/h while running. **Stopping releases the T4; restarting can fail with "not enough resources" until one frees up, so retry.** Quota 1 GPU (approved 2026-12-29); L4s were sold out everywhere that day |

## Spending alerts

Budget **"Research credits usage (rnnbrain)"**: €4,600 counted from 2026-12-10, measuring usage *before*
credits (i.e. how much of the credits is consumed). Emails at 25%, 50%, 75% and 90% go to both
project members (as Cloud Monitoring email channels) and to the billing admins. Alerts only: nothing is shut down.

The older budget "idk" (€1/month, after credits) fires only if real money starts being charged.

Exact credit balance: Console → Billing → Credits.

## Getting more GPUs (status 2026-12-30)

- Compute Engine: `GPUS_ALL_REGIONS` = 1 (in use by `gpu-box`). Automatic requests for 4 and for 2 were
  denied on 2026-12-30; Spot GPUs count against the same cap. CPUs (all regions) raised to 96.
  Next step: a human-reviewed request (Console → Quotas → `GPUs (all regions)` → Edit, then follow the
  "contact sales/support" link on the denial), citing the research credits grant.
- Vertex AI custom training has **separate** quotas: Spot (preemptible) **A100: 8 in us-central1 and
  europe-west4**, Spot T4: 1 per region. Usable for batch training jobs (a script or container that runs and exits),
  not interactive sessions; jobs can be pre-empted and should checkpoint.

### Vertex AI Spot A100 tests (2026-12-30)

- 1×A100 jobs in us-central1 and europe-west4: queued ~14 min, ran 30 s. 2×A100 jobs in both regions at
  once: queued ~25 min, ran 30 s, ~235 TFLOPS fp16 per job. So 4 A100s ran at the same time.
- Spot CPU limit for Vertex jobs is 42 per region (a2-highgpu-1g = 12, -2g = 24, -4g = 48, -8g = 96 vCPUs).
  **Raised to 96 in us-central1, europe-west4 and asia-southeast1 (approved by Google Support, 2026-12-30)**, so a full 8×A100 Spot machine (a2-highgpu-8g) fits in each.
- Test job specs: a container `us-docker.pkg.dev/vertex-ai/training/pytorch-gpu.2-4.py310:latest`,
  `scheduling.strategy = SPOT`, service account `gb-runner`. Jobs are listed at Console → Vertex AI → Training → Custom jobs.

## Other resources available without asking (checked 2026-12-30)

- **Cloud TPUs** (API enabled; **tested 2026-12-30: a Spot v6e-1 in europe-west4-a ran JAX at ~777 TFLOPS bf16**; us-east1-d and us-east5-b refused), per zone: v6e (Trillium) 16 chips on-demand + 16 Spot; v5e 16 (+16 Spot);
  v5p 16 on-demand, **768 Spot**; v2/v3 16 (+48 Spot). Need JAX or PyTorch/XLA code, not CUDA.
- **Vertex AI model serving** (deploy an open model as an API endpoint): 1× L4, T4 or V100 per region, plus Spot variants.
- **Gemini on Vertex**: shared dynamic quota (no request needed); Batch prediction is ~50% cheaper for large evals.
- **Free TPU program**: TPU Research Cloud (sites.research.google/trc). Apply separately, gives free TPU time.

## Checking credits used (exact, from Google)

The credits budget publishes its measured spend to Pub/Sub topic `budget-alerts` several times a day.
Read the latest report (costAmount = € of credits used since 2026-12-10, out of €4,600):

```bash
gcloud pubsub subscriptions pull budget-alerts-sub --project=rnnbrain --limit=20 --format=json \
  | python3 -c 'import sys,json,base64; [print(json.loads(base64.b64decode(m["message"]["data"]))["costAmount"]) for m in json.load(sys.stdin)]'
```

2026-12-31 report: €996 used (Google's figures lag several hours; the Dec 31 A100 jobs were probably not all counted yet).
Vertex AI Spot A100 jobs actually cost ≈ €3.80 per A100-hour (Dec 30: 108 A100-hours ≈ €410).
