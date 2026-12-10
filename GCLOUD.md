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
