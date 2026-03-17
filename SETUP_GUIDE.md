# Setup Guide — Adapting This Bundle for Your Environment

This guide lists every value that must be changed when adopting this Databricks
Asset Bundle for a new workspace, or project. Follow the sections in order: bundle identity first, then workspace/catalog settings, then CI/CD.

---

## 1. Bundle Identity (`databricks.yml`)

These values identify the project across all environments.

| Field | Current value | What to change it to |
|---|---|---|
| `bundle.name` | `old_mutual_bundle` | Your project name (lowercase, underscores) |
| `bundle.uuid` | `994a1af6-ef1e-4250-b169-3fe08181bd3a` | Run `uuidgen` and paste the output — each bundle must have a unique UUID |

```yaml
# databricks.yml
bundle:
  name: your_project_name          # <-- change
  uuid: <output of uuidgen>        # <-- change
```

---

## 2. Workspace URLs (`databricks.yml`)

Both `dev` and `prod` targets point to a hardcoded workspace URL. Replace with
your own workspace URL(s). Dev and prod can point to the same workspace or
different workspaces.

```yaml
targets:
  dev:
    workspace:
      host: https://your-workspace.cloud.databricks.com   # <-- change

  prod:
    workspace:
      host: https://your-workspace.cloud.databricks.com   # <-- change
```

> **How to find your workspace URL:** Open your Databricks workspace in a
> browser. The URL in the address bar (up to and including `.com`) is the host.
> Example: `https://adb-1234567890123456.7.azuredatabricks.net`

---

## 3. Catalog & Schema (`databricks.yml`)

Catalogs and schemas are resolved at deploy time through bundle variables.

```yaml
targets:
  dev:
    variables:
      catalog: main          # <-- change to your Unity Catalog catalog name
      schema: ${workspace.current_user.short_name}   # keeps per-developer isolation; change if needed

  prod:
    variables:
      catalog: main          # <-- change to your production catalog name
      schema: prod           # <-- change to your production schema name
```

> **Note:** The catalog must already exist in your workspace. Schemas are
> created automatically by the DLT pipeline on first run.

---

## 4. Production Permissions & Deployment Path (`databricks.yml`)

The `prod` target pins the deployment to a specific user path and grants that
user `CAN_MANAGE`. Replace both with a service principal or the appropriate
admin account for your organisation.

```yaml
targets:
  prod:
    workspace:
      root_path: /Workspace/Users/your-admin@your-org.com/.bundle/${bundle.name}/${bundle.target}   # <-- change

    permissions:
      - user_name: your-admin@your-org.com   # <-- change (or use service_principal_name)
        level: CAN_MANAGE
```

Using a service principal (recommended for production):

```yaml
    permissions:
      - service_principal_name: your-sp-application-id   # <-- use this instead of user_name
        level: CAN_MANAGE
```

---

## 5. Python Package & Entry Point (`pyproject.toml`, `resources/sample_job.job.yml`)

The Python package name is set in two places.

**`pyproject.toml`**

```toml
[project]
name = "your_project_name"          # <-- change (must match your src/ package folder)
version = "0.0.1"                   # bump as needed
authors = [{ name = "your-email@your-org.com" }]   # <-- change
```

**`resources/sample_job.job.yml`**

```yaml
python_wheel_task:
  package_name: your_project_name   # <-- change to match pyproject.toml name
  entry_point: main                 # change if your entry point function is named differently
```

---

## 6. Source & Resource Folder Names

The `src/` and `resources/` directories mirror the bundle name. Rename them to
match your project:

| Current path | Rename to |
|---|---|
| `src/old_mutual_bundle/` | `src/your_project_name/` |
| `src/old_mutual_bundle_etl/` | `src/your_project_name_etl/` (or any name you prefer) |
| `resources/old_mutual_bundle_etl.pipeline.yml` | `resources/your_pipeline_name.pipeline.yml` |
| `resources/sample_job.job.yml` | `resources/your_job_name.job.yml` |

After renaming, update the import statements in `src/`, `tests/`, and the
`root_path` in the pipeline YAML to reflect the new names.

---

## 7. Pipeline Resource (`resources/old_mutual_bundle_etl.pipeline.yml`)

```yaml
resources:
  pipelines:
    old_mutual_bundle_etl:              # <-- rename the resource key
      name: old_mutual_bundle_etl       # <-- rename (displayed in the Databricks UI)
      root_path: "../src/old_mutual_bundle_etl"   # <-- update if you renamed the folder
```

---

## 8. CI/CD Pipeline (`azure-pipelines.yml`)

### 8a. Azure DevOps Variable Group

Create a variable group called **`databricks-credentials`** under
**Pipelines → Library** in your Azure DevOps project. Add the following
secrets:

| Variable name | Description |
|---|---|
| `DATABRICKS_HOST` | Your workspace URL, e.g. `https://adb-xxxx.azuredatabricks.net` |
| `DATABRICKS_CLIENT_ID` | Azure Service Principal (app registration) client ID |
| `DATABRICKS_CLIENT_SECRET` | Azure Service Principal client secret |

> The Service Principal must have **Contributor** (or equivalent) access to the
> Databricks workspace, and must be granted `CAN_MANAGE` on any catalogs and
> schemas it needs to write to.

### 8b. Azure DevOps Environments

The pipeline references two deployment environments: `dev` and `prod`. Create
these under **Pipelines → Environments** in Azure DevOps. On the `prod`
environment it is recommended to add an **approval gate** so production
deployments require a human sign-off before proceeding.

### 8c. Python Version

The default is `3.11`. If your project requires a different version, update the
variable at the top of `azure-pipelines.yml`:

```yaml
variables:
  - name: PYTHON_VERSION
    value: "3.11"   # <-- change if needed (must satisfy pyproject.toml requires-python)
```

---

## 9. `databricks-connect` Version (`requirements-ci.txt`, `pyproject.toml`)

The CI dependencies pin `databricks-connect` to a specific minor version that
matches the DBR (Databricks Runtime) version of your target cluster. Update
this whenever you upgrade your cluster runtime.

**`requirements-ci.txt`**
```
databricks-connect>=15.4,<15.5   # <-- change to match your cluster's DBR version
```

**`pyproject.toml`** (dev group)
```toml
[dependency-groups]
dev = [
    "databricks-connect>=15.4,<15.5",   # <-- change to match
    ...
]
```

> **Rule of thumb:** `databricks-connect` major+minor must equal the DBR
> version. DBR 15.4 → `databricks-connect>=15.4,<15.5`. DBR 16.0 →
> `databricks-connect>=16.0,<16.1`.

---

## 10. Job Schedule (`resources/sample_job.job.yml`)

The sample job runs daily. Adjust the trigger to suit your schedule:

```yaml
trigger:
  periodic:
    interval: 1
    unit: DAYS   # <-- HOURS, DAYS, or WEEKS
```

To add failure email notifications, uncomment and update:

```yaml
email_notifications:
  on_failure:
    - your-team@your-org.com   # <-- change
```

---

## Quick Reference Checklist

Use this checklist when setting up a new environment:

- [ ] `databricks.yml` — `bundle.name` updated
- [ ] `databricks.yml` — `bundle.uuid` replaced with a fresh UUID (`uuidgen`)
- [ ] `databricks.yml` — `workspace.host` updated for both `dev` and `prod`
- [ ] `databricks.yml` — `catalog` variables updated for both targets
- [ ] `databricks.yml` — `schema` variables updated for both targets
- [ ] `databricks.yml` — `prod` `root_path` updated to correct user/SP path
- [ ] `databricks.yml` — `prod` `permissions` updated to correct user or service principal
- [ ] `pyproject.toml` — `name` and `authors` updated
- [ ] Source folders renamed from `old_mutual_bundle` to your project name
- [ ] Pipeline and job YAML resource keys/names updated
- [ ] `databricks-connect` version pinned to your cluster's DBR version
- [ ] Azure DevOps variable group `databricks-credentials` created with the three secrets
- [ ] Azure DevOps `dev` and `prod` environments created (approval gate on `prod` recommended)
- [ ] `PYTHON_VERSION` in `azure-pipelines.yml` matches your project requirements
