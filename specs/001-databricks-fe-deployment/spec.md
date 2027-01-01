**EN** | [RU](spec.ru.md)

# 001 — databricks-fe deployment

- Status: draft
- Created: 2026-12-25
- Owner: repository owner
- Related: [architecture](../../docs/architecture.md), [deployment runbook](../../docs/runbooks/deploy.md); milestone M3 of the parent's `docs/ROADMAP.md`

## Why

The README of this repository promises: "Standalone Databricks Free Edition setup. Validate edition limits and document optional AWS IAM, Kafka, and Iceberg integrations."
Nothing is deployable yet. This spec defines what "deployed" means for this setup before any
technology detail is fixed, and collects what the README leaves open.

## Users and scenarios

### S1 — Deploy from a clean clone (P1)

As an engineer who cloned only this repository, I want one command that deploys the setup and
shows where everything is, so that I do not need the parent project.

Acceptance:
- Given a filled `.env` and access to the platform, when I run `make run`, then the setup is deployed and
  `scripts/run/index.html` opens with the service URLs.

### S2 — Same data, same answers (P1)

As an analyst, I want the datasets and metrics of this setup to match the local core, so that
setups can be compared.

Acceptance:
- Given the same source data, when the pipeline has run, then the served datasets pass the
  same data contracts as in the local core.
- The raw tables follow the contract of the shared core, and the models come from its dbt package
  (submodule `core/`, parent ADR-0009).

### S3 — Tear down and know the cost (P1)

As the owner, I want one command that removes the deployment, and the cost drivers written down before the first run.

### S4 — Know the limits before designing (P1)

As the owner, I want the limits of the edition tested and written down, so that the design does
not rest on a capability that does not exist.

Acceptance:
- Given the limits record, then each capability the setup wants (external storage, Kafka
  connectivity, Iceberg, AWS IAM) has a test result and the date of the test.

## Requirements

- **FR-001** The setup deploys the stack named in its README.
- **FR-002** It runs when cloned alone: `make run` is the entry point and generates
  `scripts/run/index.html`.
- **FR-003** Settings come from `.env` without defaults; secrets never enter the repository.
- **FR-004** The served datasets are validated against the shared data contracts.
- **FR-005** One command tears the deployment down; cost drivers and a spending ceiling are documented before the first deployment.
- **FR-006** The limits of the edition are tested and recorded before the plan is written.
- **FR-007** Every optional integration is documented with its preconditions and can be left out without breaking the rest.

## Out of scope

- The shared core itself (data model, contracts, metric definitions): the repository [olist-lakehouse-core](https://github.com/dataengy/olist-lakehouse-core).
- Production concerns: high availability, backups, fine-grained access control.

## Open questions

- [NEEDS CLARIFICATION: The limits of the edition for external storage, Kafka connectivity, Iceberg and AWS IAM: partly documented, not tested; see the architecture page (parent question 11).]
- [NEEDS CLARIFICATION: Whether the SQL of the shared core runs on Databricks: it was checked on DuckDB and ClickHouse only.]
- [NEEDS CLARIFICATION: Orchestration, serving, the semantic layer and BI: the README names none.]
- [NEEDS CLARIFICATION: What `make run` means for a hosted workspace: which objects it creates and how it is repeated.]
- [NEEDS CLARIFICATION: Contracts of the served marts. FR-004 needs them; the core covers only the raw tables (parent question 17).]

## Done when

- [ ] The limits record has a dated test result for each capability the setup wants (FR-006).
- [ ] Every optional integration is documented, and the setup passes without it (FR-007).
- [ ] From a clean clone, `make init`, `make doctor` and `make run` succeed.
- [ ] Every URL on the run page answers.
- [ ] The served datasets pass the shared data contracts.
- [ ] The teardown leaves nothing running; no cost driver shows a resource after it.
- [ ] The deployment runbook contains only commands that were run.

**EN** | [RU](spec.ru.md)
