# Contributing

## Prerequisites

- [uv](https://docs.astral.sh/uv/) for dependency management

Install dev dependencies:

```bash
uv sync --group dev
```

---

## Schema

The schema lives at `schemas/omop.yaml` as a LinkML YAML file. It holds every OMOP CDM table in the dataset.

> **Note:** The schema has no tables yet. Until it has at least one `tree_root` class, the Gateway check fails and `scripts/gen_datadict.py` stops with an error.

### Adding a table

Each OMOP CDM table is a LinkML class with `tree_root: true`. The data dictionary CSVs and the HDR UK Gateway metadata make one table from each `tree_root` class.

1. Add a class under `classes:` in `schemas/omop.yaml`. Use the OMOP CDM table name (for example `person` or `visit_occurrence`). Give it a `description` and set `tree_root: true`.
2. List its columns under the class's `slots:`, with the OMOP CDM field names.
3. Reuse a slot that already exists (for example `person_id`) when the column means the same thing. Add a new slot under `slots:` only for a new column.
4. Do not give the class the same name as the schema (`omop`). The generated docs then miss some `.md` files.
5. Add the table to `docs/index.md`.

### Linting the schema

```bash
uv run linkml lint --ignore-warnings schemas/
```

Warnings about empty `description` fields are expected — per-field documentation is added incrementally. CI uses `--ignore-warnings` so these do not block merges.

> **Note:** You may also see a warning that prefix `ICD` should be `ICF`. This is a false positive in the linter — ICD (International Classification of Diseases) and ICF (International Classification of Functioning) are different standards. Ignore it.

### Generating the data dictionary CSVs

```bash
uv run python scripts/gen_datadict.py
```

Writes `omop-datadict.csv` and `omop-metadataworks.csv` to `dist/` (gitignored).

### Previewing the docs

```bash
uv run gen-doc -d docs/schema schemas/omop.yaml
uv run mkdocs serve
```

---

## HDR UK Gateway metadata

`gateway/` holds what is published to the [HDR UK Health Data Research Gateway](https://healthdatagateway.org):

- `gateway/metadata.yaml`: the catalogue fields (title, abstract, coverage, access and so on), written by hand in the HDRUK 4.1.0 schema's shape. The tables and columns are generated from `schemas/omop.yaml`, so they aren't repeated there.
- `gateway/gateway.yaml`: the Gateway team, the status to publish with (`DRAFT` or `ACTIVE`), and the Gateway's dataset ID once the dataset has been created.

Everything in `gateway/metadata.yaml` is public once published, including as a draft.

### Publishing

The [HDR UK Gateway workflow](https://github.com/Health-Informatics-UoN/workflows/blob/main/docs/workflows/gateway.md) does the publishing:

- On every PR, `check.gateway.yml` builds the metadata and validates it with HDR UK's TRASER service.
- After each release, `release.yml` publishes the metadata as a new version of the Gateway dataset, with the status in `gateway/gateway.yaml`. The job waits for approval in the `gateway` environment.
- `gateway-create.yml` creates the dataset on the Gateway. Run it once from the Actions tab, then add the `dataset_id` and `pid` from the job log to `gateway/gateway.yaml` and commit. Releases fail to publish until `dataset_id` is set.

Setup, once: a `gateway` environment (Settings → Environments) with required reviewers, and the Gateway Private App's credentials as the environment secrets `GATEWAY_APP_ID` and `GATEWAY_CLIENT_ID`. Create the environment before the first release: GitHub creates a missing environment without protection.

To make the dataset public, or take it back to draft, change `status` in `gateway/gateway.yaml` in a PR. The next release applies it. The Gateway does not allow edits to the dataset in its web UI.

---

## CI

Two checks run on every PR:

| Check         | Command                                  | Fails on                               |
| ------------- | ---------------------------------------- | -------------------------------------- |
| Schema lint   | `linkml lint --ignore-warnings schemas/` | Schema errors (not warnings)           |
| Gateway check | HDR UK Gateway workflow, `validate`      | Metadata that TRASER rejects, or TODOs |
