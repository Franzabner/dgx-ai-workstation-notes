# Runbook Template

Status: Template only.

Use this template for synthetic workstation notes. Do not use it to publish a real DGX or studio procedure without separate human approval.

## Objective

State the documentation goal without identifying a real machine, private route, endpoint, corpus, prompt, harness, model artifact, or customer context.

## Scope

| Field | Public-safe value |
| --- | --- |
| Workstation role | Synthetic placeholder |
| Workload category | Synthetic placeholder |
| Artifact status | Scaffolded, template, mock, or blocked |
| Review owner | Human review required |
| External claim status | None |

## Inputs

| Input | Public-safe description | Boundary note |
| --- | --- | --- |
| Workload category | Synthetic placeholder | No real job or model route |
| Artifact | Template or mock note | No private logs, private corpora, or weights |
| Tooling category | High-level compatibility topic | No private runtime config |
| Review gate | Human checklist | No automatic release claim |

## Procedure

1. Confirm all source material is public-safe or synthetic.
2. Classify each artifact as public, private, sealed, or blocked.
3. Document the workflow category in generic terms.
4. Replace environment identifiers with synthetic placeholders.
5. Record blocked claims.
6. Send the packet through human review.

## Artifact Status Table

| Artifact | Status | Public note |
| --- | --- | --- |
| Synthetic runbook | Public scaffold | May publish after review |
| Real topology note | Blocked | Keep private/sealed |
| Model output | Blocked | No public claim |
| Dataset or corpus note | Blocked | No public claim |
| HF card handoff | Planned/template-only | Requires Franzabner HF auth and approval |

## Output Status

No benchmark, eval result, accuracy, model release, dataset release, Space, deployment, hosted model, hosted dataset, hosted artifact, client, customer, revenue, or production claim is made.

## Human Review Decision

- [ ] Public-safe.
- [ ] Needs redaction.
- [ ] Keep private.
- [ ] Keep sealed.
- [ ] Requires license review.
- [ ] Requires HF auth review.
- [ ] Requires proof-stack routing review.
