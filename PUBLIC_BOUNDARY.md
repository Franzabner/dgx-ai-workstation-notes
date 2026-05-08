# Public Boundary

## Boundary Position

`dgx-ai-workstation-notes` can publish documentation discipline. It cannot publish the private workstation, rack, network, service, model, corpus, endpoint, or agent system behind that discipline.

This repo is narrower than `local-ai-lab-boundary`: it focuses on DGX/NVIDIA workstation documentation. It depends on `local-ai-lab-boundary` for the broader lab disclosure model.

## Public

- Generic workstation workflow notes.
- Synthetic runbook examples.
- Public-safe NVIDIA tooling categories.
- Artifact review gates.
- Compatibility review questions without environment identifiers.
- Maintenance documentation shape without real logs.
- Links to reviewed public proof surfaces.

## Private

- Real workstation names, topology, ports, service routes, hostnames, IP addresses, or local paths.
- Real logs, screenshots, performance numbers, runtime configs, or project exports.
- Private model, corpus, adapter, endpoint, prompt, harness, or toolchain details.
- Private infrastructure, account, organization, or service configuration.

## Sealed

- YOSO-YAi model development internals.
- Private DGX topology or runtime substrate.
- Private model weights, corpora, prompts, harnesses, endpoint routes, and agent workflows.
- Internal DGX/NVIDIA operational routes that could reconstruct a private system.

## Replacement Rule

If a source detail identifies a real environment, replace it with a synthetic role:

| Unsafe detail type | Public-safe replacement |
| --- | --- |
| Real machine identity | `workstation-placeholder` |
| Real project path | `synthetic-project-folder` |
| Real model store | `artifact-review-bucket` |
| Real service route | `review-gate-placeholder` |
| Real run record | `synthetic-run-note` |

## Publication Gate

Before any real-detail publication, a human must confirm that the repo contains only synthetic examples, generic workflow notes, and public-safe review checklists. Any real screenshot, log, topology diagram, model artifact, dataset artifact, or service route is blocked unless explicitly reviewed and approved.
