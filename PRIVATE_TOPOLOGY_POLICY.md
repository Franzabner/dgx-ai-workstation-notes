# Private Topology Policy

## Rule

Public DGX/NVIDIA notes may describe workflow categories and review questions. They must not reveal the real workstation, rack, network, service, endpoint, runtime, model, corpus, or agent topology.

## Blocked Material

- Hostnames, ports, IP addresses, endpoint labels, private routes, or service maps.
- Tailscale, SSH, Forgejo, n8n, LiteLLM, or NIM operational details.
- Private runtime configuration and orchestration details.
- Private corpora, weights, adapters, model stores, prompts, harnesses, and training logs.
- Screenshots or logs that expose environment structure.
- Real project names, customer identifiers, or company-private infrastructure.

## Synthetic Replacement

Use placeholder roles such as:

- `workstation-placeholder`;
- `artifact-review`;
- `synthetic-job-note`;
- `compatibility-check`;
- `human-review-gate`;
- `mock-maintenance-window`.

Do not adapt placeholders from real names, routes, paths, services, projects, accounts, or machines.

## Disclosure Decision Table

| Source detail | Public action |
| --- | --- |
| Generic tool category | May publish if no private environment detail appears |
| Real machine detail | Remove or replace with synthetic placeholder |
| Real route, service, port, or endpoint | Remove; do not summarize if it reconstructs topology |
| Real log or screenshot | Do not publish unless fully redacted and human-approved |
| Private artifact status | Summarize only as blocked/private/sealed |
| Model, dataset, or evaluation result | Block until evidence, license, HF auth, and human approval exist |

## Review Trigger

If a reader could use a public note to infer how the private workstation or DGX lane is connected, named, routed, secured, or operated, the note is not public-safe.
