# NVIDIA Tooling Notes

## Public-Safe Tooling Categories

This scaffold may discuss NVIDIA and DGX-related tooling categories at a high level:

- workstation environment documentation;
- driver and runtime compatibility review questions;
- container or project-organization concepts;
- artifact status tables;
- maintenance note structure;
- release-readiness review gates;
- evaluation packet shape without results.

## Review Questions

| Category | Public-safe question | Blocked detail |
| --- | --- | --- |
| Environment | What compatibility facts should a runbook capture? | Real hostnames, IP addresses, service routes, or account identifiers |
| Runtime | What category of runtime is being documented? | Private configs, endpoint labels, LiteLLM/NIM routes, or orchestration details |
| Artifacts | What artifact status is being reviewed? | Private corpora, private weights, adapters, model stores, or model outputs |
| Maintenance | What generic checks should be documented? | Real logs, screenshots, serials, rack layout, or service maps |
| Release readiness | What human gate is required before external claims? | Fake benchmark, eval result, dataset, Space, or hosted artifact claims |

## Boundaries

Do not publish:

- private project exports;
- private runtime configs;
- private model routes;
- private corpora or weights;
- private prompts or private agent harnesses;
- tokens, credentials, secrets, or endpoints;
- Tailscale, SSH, Forgejo, n8n, LiteLLM, or NIM operational details;
- performance claims without reviewed public evidence.

## HF Route

Hugging Face references remain template-only through `hf-card-templates`. This repo does not create or claim a model, dataset, Space, report, benchmark, eval result, hosted model, hosted dataset, or hosted artifact.

Any future HF action requires Franzabner HF auth and separate explicit human approval.
