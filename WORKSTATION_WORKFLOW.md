# Workstation Workflow

## Workflow Shape

1. Define the public documentation objective.
2. Classify all source material before writing.
3. Remove or replace topology-bearing details.
4. Document tooling categories without runtime routes.
5. Record artifact status before describing any output.
6. Route result, model, dataset, evaluation, or Hugging Face language through human review.

## Public-Safe Workflow Model

| Phase | Public-safe output | Boundary control |
| --- | --- | --- |
| Intake | Documentation objective and artifact list | No real machine names, paths, endpoints, or credentials |
| Classification | Public/private/sealed table | Private and sealed rows stay out of public examples |
| Runbook drafting | Synthetic procedure and review notes | No real logs, outputs, performance numbers, or route maps |
| Tooling notes | High-level NVIDIA category checklist | No runtime configs, service labels, or private project exports |
| Review | Human approval checklist | No automatic release or deployment language |
| Routing | Proof-stack or future review note | No HF artifact, Upwork listing, or hosted service claim unless approved |

## Workstation Packet Shape

A public-safe packet may include:

- objective;
- artifact status;
- synthetic workload category;
- tooling category checklist;
- blocked-claims table;
- maintenance note;
- human review decision;
- follow-up action.

It must not include:

- real topology;
- real runtime path;
- real model route;
- real logs or performance numbers;
- real endpoint or credential workflow;
- private corpus, weight, prompt, harness, or service configuration;
- model output from a private system.

## Relationship To Other Repos

| Repo | Relationship |
| --- | --- |
| `local-ai-lab-boundary` | Defines the broader lab disclosure boundary. This repo applies that boundary to DGX/NVIDIA workstation notes. |
| `hf-card-templates` | Provides future card/report templates. This repo does not create an HF artifact. |
| `fine-tuning-lab-notes` | Future downstream lane for fine-tuning documentation, if separately reviewed. |
| `franzabner-proof-stack` | Public routing spine after publication approval. |
