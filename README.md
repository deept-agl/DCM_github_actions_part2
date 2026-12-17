# Snowflake CI/CD with GitHub Actions: DCM + dbt deployed to PROD on every merge

**Part 2 of the Snowflake DCM series. Pull requests get an automatic `snow dcm plan` and a dbt build in a throwaway CI project. Merging to `main` deploys DCM to PROD, loads data, deploys the dbt project object and builds it. Login is keyless: GitHub OIDC to a Snowflake service user, no passwords or private keys in GitHub.**

[![Watch the build on YouTube](https://img.youtube.com/vi/ZczFn_cnvgo/maxresdefault.jpg)](https://youtu.be/ZczFn_cnvgo)

▶️ **Video walkthrough:** [Snowflake DCM + dbt GitHub Actions CI/CD](https://youtu.be/ZczFn_cnvgo) · Part 1 (DCM + dbt basics): [repo](https://github.com/deept-agl/DCM_DBT_Snowflake_Project) · [video](https://youtu.be/3a9PKow2Vjw)

---

## What this project does

It takes the Employee Analytics project from Part 1 (DCM definitions + dbt project, same files) and adds:

- **`setup/02_github_oidc_prod.sql`**: a `TYPE = SERVICE` user `SVC_EMP_DCM_PROD` with `WORKLOAD_IDENTITY` of type OIDC, trusted only for this repo's `DCM_PROD` GitHub environment.
- **`sources/definitions/platform/dbt_project_access.sql`** and a `DBT_PROJECTS` schema in `foundation.sql`, so `EMPLOYEE_DBT` can create dbt project objects.
- **Three workflows** in `.github/workflows/`:

| Workflow | Trigger | What it does |
|---|---|---|
| `01_test_prod_connection.yml` | manual | Tests the DCM connection to PROD with `snowflakedb/snowflake-actions/dcm/connection-test`. |
| `02_pr_prod_validation.yml` | PR to `main` | Runs `snow dcm plan --target DCM_PROD`, then deploys a CI copy of the dbt project (`EMPLOYEE_ANALYTICS_DBT_CI`) and runs `dbt build` against it. Nothing in PROD changes. |
| `03_deploy_prod.yml` | push to `main` (paths: `manifest.yml`, `sources/**`, PROD scripts, workflows) | `snow dcm plan` → `snow dcm deploy` → load PROD sample data → `snow dbt deploy EMPLOYEE_ANALYTICS_DBT` → `snow dbt execute ... build` → validation SQL. |

`part2_add_scripts/` holds the pieces that were added on top of Part 1, so you can see exactly what changed.

## Architecture

```mermaid
flowchart TB
    DEV["Developer"] -->|pull request| PR["02 · Validate PR"]
    PR -->|OIDC token| SF{{"Snowflake<br/>SVC_EMP_DCM_PROD"}}
    PR --> PLAN["snow dcm plan<br/>(no changes)"]
    PR --> CI["snow dbt deploy …_DBT_CI<br/>+ dbt build"]
    PR -->|approve + merge| MAIN["main"]
    MAIN --> DEP["03 · Deploy PROD"]
    DEP -->|OIDC token| SF
    DEP --> D1["snow dcm deploy --target DCM_PROD"]
    D1 --> D2["load sample data"] --> D3["snow dbt deploy EMPLOYEE_ANALYTICS_DBT"] --> D4["dbt build --target prod"] --> D5["04_validate_prod.sql"]
    D5 --> PROD[("EMPLOYEE_ANALYTICS_PROD")]
```

## Prerequisites

- Part 1 done, or at least `setup/00_bootstrap.sql` run (roles, `DCM_CONTROL`, DCM project objects).
- A Snowflake account with `ACCOUNTADMIN`, DCM Projects and dbt Projects on Snowflake.
- Your own GitHub copy of this repo (fork or new repo), with permission to create environments and variables.

## Setup and run order

```bash
git clone https://github.com/deept-agl/DCM_github_actions_part2.git
cd DCM_github_actions_part2
```

| # | Where | Step | What happens |
|---|---|---|---|
| 1 | Files | Replace `account_identifier` in `manifest.yml` and the user name in `setup/00_bootstrap.sql` | Points the project at your account. |
| 2 | Snowflake | `setup/00_bootstrap.sql` | Roles, `DCM_CONTROL.PROJECTS` and the three DCM project objects. |
| 3 | Snowflake | `setup/02_github_oidc_prod.sql` | Edit `SUBJECT` to `repo:<your-github-user>/<your-repo>:environment:DCM_PROD` first (no space in `DCM_PROD`). Creates the service user and grants it the deployer, engineer and dbt roles. Remove the `DROP USER` line on the first run. |
| 4 | GitHub | Settings > Environments > New environment `DCM_PROD` | The OIDC subject is tied to this environment. Add a required reviewer if you want manual approval before PROD. |
| 5 | GitHub | Settings > Secrets and variables > Actions > **Variables** | Add `SNOWFLAKE_ACCOUNT` = your account identifier. No secrets are needed. |
| 6 | GitHub | Actions > **01 - Test PROD DCM Connection** > Run workflow | Proves the OIDC login works. |
| 7 | GitHub | Change something under `sources/`, open a PR | Workflow 02 posts a DCM plan and builds dbt in the CI project. |
| 8 | GitHub | Merge the PR | Workflow 03 deploys to PROD end to end. |

## Expected output

- Workflow 01 is green: the service user can connect without a password.
- On a PR, the job log shows the DCM plan (what would be created or altered in `EMPLOYEE_ANALYTICS_PROD`) and a passing dbt build.
- After merge, workflow 03 is green, `SHOW DBT PROJECTS IN SCHEMA EMPLOYEE_ANALYTICS_PROD.DBT_PROJECTS` lists `EMPLOYEE_ANALYTICS_DBT`, and `04_validate_prod.sql` shows 8 employees, 4 departments, 8 events and the analytics tables filled.

## Troubleshooting

| Problem | Fix |
|---|---|
| OIDC login fails (`invalid subject` or similar) | `SUBJECT` in `02_github_oidc_prod.sql` must match exactly: `repo:<owner>/<repo>:environment:DCM_PROD`. Check case and that the job uses `environment: DCM_PROD`. |
| `SNOWFLAKE_ACCOUNT` is empty in the logs | Add it as an Actions **variable** (not a secret), or at environment level. |
| `snow dbt` commands not found | The workflows set `SNOWFLAKE_CLI_FEATURES_ENABLE_DBT: true` and pin a CLI version. Keep both. |
| `CREATE DBT PROJECT` privilege error | `dbt_project_access.sql` and the `DBT_PROJECTS` schema must be deployed by DCM first. |
| Deploy workflow didn't run after merge | It only triggers on the listed paths. Change a file under `sources/` or run it manually. |

## Cleanup

1. Run `99_teardown.sql` as `ACCOUNTADMIN`, and uncomment the `DROP USER SVC_EMP_DCM_*` lines in section 7.
2. In GitHub, delete the `DCM_PROD` environment and the `SNOWFLAKE_ACCOUNT` variable, or disable the workflows.

## What you'll learn

- Keyless GitHub Actions → Snowflake login with workload identity federation (OIDC)
- `snow dcm plan` on pull requests and `snow dcm deploy` on merge
- Deploying and running dbt Projects on Snowflake from CI with `snow dbt deploy` / `snow dbt execute`
- GitHub environments as a gate in front of PROD
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
