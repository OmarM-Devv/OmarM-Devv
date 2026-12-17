<h1 align="center">Hi, I'm Omar 👋</h1>

<p align="center">
  <strong>Incoming Forward Deployment Engineer Apprentice at Cisco</strong> · building towards AI security<br>
  London, UK · Starting <strong>23 February 2027</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/omar-m-16a052236/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://github.com/OmarM-Devv?tab=repositories"><img src="https://img.shields.io/badge/All_repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="All my repositories"></a>
</p>

---

## 👤 About me

- **Where I started:** 19 months as a **degree apprentice design engineer** in building services at Introba. The part I liked most was the automation: I configured and tested **three Dynamo and Ideate workflows** used on **four live projects by five teams**, saving each project about **four hours of manual checking a week**.
- **How I moved into tech:** I started learning **computer science fundamentals in December 2025** and have been **building projects since June 2026**. One of them is **deployed to Amazon Web Services (AWS)** and **redeploys itself** every time I push a change.
- **What's next:** I join **Cisco** on **23 February 2027** as a **Forward Deployment Engineer Apprentice** (Level 6 degree apprenticeship), building AI workflows and automation for teams across Cisco IT.
- **Where I'm heading:** I want to be **T-shaped**. That means a broad base in cloud, data and automation, with depth in **AI security**: stopping AI agents from going rogue, and helping defenders respond when one does.

**Start here:** [MatchLens](https://github.com/OmarM-Devv/matchlens-analysis) for a football data engine, then [Rail data pipeline and API](https://github.com/OmarM-Devv/rail-data-pipeline-api) for an API serving official station usage data, deployed to AWS.

---

## 🔭 What I'm working on now

- **In progress: an approval-gated AI agent.** When an AWS alarm fires, the agent reads the metrics and logs and **proposes** a fix, but it can't make the change itself. Code checks the proposal against a short allowlist and size limits, a human approves or rejects it in Slack, and only then does Terraform apply it.
- **Guardrails tested like features.** The tests will cover malformed model output, actions that aren't allowed, changes beyond the cap, a second proposal while one is still open, and **instructions hidden in the logs** (prompt injection).

---

## 🚀 Projects

| Project | What it is | Main skills |
|---|---|---|
| **[MatchLens](https://github.com/OmarM-Devv/matchlens-analysis)** | Loads all **1,042 shots** from Leicester City's **38 matches** in their 2015/16 title-winning season into a database, and turns them into match reports and form tables | **SQL**, PostgreSQL, Python, FastAPI, Docker, automated tests |
| **[Rail data pipeline and API](https://github.com/OmarM-Devv/rail-data-pipeline-api)** | Cleans official figures on how many people use each of Great Britain's **2,589 railway stations**, and serves them through an API deployed to **AWS**, redeploying on every change | Python, pandas, **AWS**, **Terraform**, Docker, **CI/CD** |
| **[Rail station usage pipeline](https://github.com/OmarM-Devv/rail-data-pipeline)** | The first version of the rail project: downloads, cleans and checks the data | Python, pandas, data cleaning |
| **[AWS EC2 web server lab](https://github.com/OmarM-Devv/aws-ec2-ubuntu-web-server-lab)** | Set up a Linux web server in the cloud, locked down who could reach it, tested it and removed it afterwards | AWS, Linux, SSH, networking |
| **[Linux SSH lab](https://github.com/OmarM-Devv/linux-ssh-verification-lab)** | Connected two virtual machines, switched a remote-login service on and off, and checked it from the other machine | Linux, networking, Nmap |

### [MatchLens](https://github.com/OmarM-Devv/matchlens-analysis): football analysis on a database

[![ci](https://github.com/OmarM-Devv/matchlens-analysis/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/OmarM-Devv/matchlens-analysis/actions/workflows/ci.yml)

**In short:** I took StatsBomb's free match data for Leicester City's 2015/16 Premier League season, loaded it into a PostgreSQL database and built a small web app that reports on each match, rolling form and home vs away results.

- **Safe data loading:** the data is **checked before anything is saved**. If anything goes wrong, **nothing is saved**, so the database is never left half-updated.
- **Analysis in SQL:** form and home vs away results are **calculated in SQL**, and **tests check the totals are right**.
- **Tested on every change:** **16 automated tests** run against a real database each time I push code.

<a href="https://github.com/OmarM-Devv/matchlens-analysis"><img src="https://raw.githubusercontent.com/OmarM-Devv/matchlens-analysis/main/docs/images/match-report.png" width="640" alt="MatchLens match report: Manchester City 1–3 Leicester City, 6 February 2016"></a>

<details>
<summary><strong>Technical details</strong> (architecture and design decisions)</summary>
<br>

```mermaid
flowchart LR
    src[StatsBomb open data<br/>38 matches] --> load[Loader<br/>validate, then one transaction]
    load --> db[(PostgreSQL 16<br/>teams, matches, shots)]
    db --> api[FastAPI<br/>read-only database role]
    api --> out[Match reports, rolling form,<br/>home vs away]
    sql[sql/ folder] -.->|schema| load
    sql -.->|named queries| api
```

- **Transaction boundaries:** each import is validated first, then written in one PostgreSQL transaction under an advisory lock. A failure rolls everything back, and two imports at once queue instead of clashing. ([ADR 0001](https://github.com/OmarM-Devv/matchlens-analysis/blob/main/docs/adr/0001-single-transaction-with-advisory-lock.md))
- **Query layer isolation:** the schema and named queries live in `sql/`. The Python app loads them by name and contains no SQL of its own. ([ADR 0004](https://github.com/OmarM-Devv/matchlens-analysis/blob/main/docs/adr/0004-keep-sql-in-named-sql-files.md))
- **Window functions, measured:** rolling form uses `ROWS` window frames, shots are aggregated before joining so points are never double-counted, and query plans were checked with `EXPLAIN ANALYZE`. ([ADR 0003](https://github.com/OmarM-Devv/matchlens-analysis/blob/main/docs/adr/0003-aggregate-shots-before-joining.md))
- **Error handling:** a shot missing its xG value is set aside and logged instead of failing the whole batch. Anything else malformed rejects the snapshot before a single row is written. ([ADR 0002](https://github.com/OmarM-Devv/matchlens-analysis/blob/main/docs/adr/0002-set-aside-shots-missing-xg.md))
- **Tested and drilled:** 16 integration tests (31 assertions) against real PostgreSQL in CI, and a recorded outage exercise that found and fixed a 130-second hang.

</details>

### [Rail data pipeline and API](https://github.com/OmarM-Devv/rail-data-pipeline-api): data pipeline deployed on AWS

[![CI/CD](https://github.com/OmarM-Devv/rail-data-pipeline-api/actions/workflows/deploy.yml/badge.svg?branch=main)](https://github.com/OmarM-Devv/rail-data-pipeline-api/actions/workflows/deploy.yml)

**In short:** I took the Office of Rail and Road's station usage figures (April 2024 to March 2025), cleaned and checked them, and deployed an API that answers questions such as "which are the busiest stations?". I deployed it to an AWS server, and GitHub deploys every change to it automatically.

**Live demo:** [health check](http://16.61.66.47:8000/health) · [API docs](http://16.61.66.47:8000/docs). This demo may be switched off to save costs; the repository keeps screenshots of it running.

- **Defined in code:** the server and everything around it are **defined in code with Terraform**, so the whole setup can be rebuilt the same way every time.
- **Deploys itself safely:** every change is **tested, packaged and deployed automatically**. If the new version fails its health check, it **rolls back to the previous one**.
- **No stored passwords:** GitHub gets **short-lived AWS access** for each deploy, so **no AWS keys are kept** in the repository.

<a href="https://github.com/OmarM-Devv/rail-data-pipeline-api#system-verification"><img src="https://raw.githubusercontent.com/OmarM-Devv/rail-data-pipeline-api/main/docs/images/05-deploy-remote-output.png" width="640" alt="Deploy log from AWS: health check ok with 2,589 rows loaded, then the pipeline run on the real ORR file"></a>

<details>
<summary><strong>Technical details</strong> (architecture and design decisions)</summary>
<br>

```mermaid
flowchart LR
    ci[GitHub Actions<br/>ruff and 15 tests] -->|OIDC, no stored keys| role[AWS IAM role]
    role --> ecr[(ECR<br/>keeps last 3 images)]
    role -->|SSM Run Command| ec2[EC2 t3.micro<br/>1 GiB]
    ecr --> ec2
    ec2 --> pipe[Pipeline container<br/>700 MiB limit]
    pipe -->|2,589 stations| api[API container<br/>700 MiB limit, /health]
```

- **Multi-container deploys:** each deploy runs a one-off pipeline container to refresh the data, then replaces the API container, waits for `/health`, and rolls back automatically if the check fails. ([ADR 0001](https://github.com/OmarM-Devv/rail-data-pipeline-api/blob/main/docs/adr/0001-deploy-with-ssm-run-command.md))
- **Sized to the hardware:** a `t3.micro` (1 GiB) locked in by a Terraform validation rule, a 700 MiB memory limit on each container, and an ECR policy that keeps only the last 3 images. ([ADR 0003](https://github.com/OmarM-Devv/rail-data-pipeline-api/blob/main/docs/adr/0003-single-t3-micro-with-docker.md))
- **Keyless cloud identity:** GitHub Actions gets short-lived AWS credentials through OIDC. The IAM trust policy is pinned to GitHub's immutable subject claim, which uses numeric owner and repository IDs, so only `main` of this repository can deploy. ([ADR 0002](https://github.com/OmarM-Devv/rail-data-pipeline-api/blob/main/docs/adr/0002-github-oidc-with-immutable-subject.md))
- **Windows-safe infrastructure:** Terraform strips Windows line endings from the server's start-up script, so a checkout on Windows doesn't make Terraform replace the server.
- **Verified data on every deploy:** the pipeline validates the whole dataset before writing and replaces files atomically. The deploy log records 2,589 stations and 7,767 ticket rows, and `/health` reports the rows loaded. ([ADR 0004](https://github.com/OmarM-Devv/rail-data-pipeline-api/blob/main/docs/adr/0004-validate-before-writing-keep-last-good-data.md))

</details>

---

## 🔐 Security in what I've built

The habits I want to bring to AI security, already in my projects:

- **No stored cloud keys:** GitHub Actions gets short-lived AWS credentials through OIDC, and only `main` of one repository can deploy. ([Rail API, ADR 0002](https://github.com/OmarM-Devv/rail-data-pipeline-api/blob/main/docs/adr/0002-github-oidc-with-immutable-subject.md))
- **Least privilege:** the MatchLens web app connects to the database with a **read-only role**, so a bug in the app can't change the data.
- **Check before trusting:** both pipelines validate the whole dataset before writing anything, and the rail API rolls back to the previous version if a new one fails its health check.
- **Verify from the outside:** in the EC2 and Linux labs I restricted who could connect, then checked from another machine (including with Nmap) that only what I intended was open.

---

## 🛠️ Tech stack

| Area | Tools | Where I've used them |
|---|---|---|
| Languages | Python, SQL | Both main projects |
| Data | pandas, PostgreSQL 16, SQLAlchemy 2.0 | Rail pipeline cleaning and reshaping; MatchLens schema, loader and queries |
| APIs | FastAPI, Pydantic, Jinja2 | Both main projects |
| Testing and quality | pytest, pytest-cov, ruff | MatchLens: 16 integration tests. Rail: 15 tests, 85% coverage, lint and format checks |
| Containers | Docker, Docker Compose | Multi-stage, non-root images; a hardened Compose stack |
| Infrastructure as code | Terraform | EC2, ECR, IAM, the GitHub OIDC provider and security groups |
| AWS | EC2, ECR, IAM, Systems Manager, Elastic IP | Rail deployment; EC2 web server lab |
| CI/CD | GitHub Actions, OIDC | Tests on every push; build, push and deploy on `main` |
| Linux and networking | Ubuntu, systemctl, SSH, Nmap, VirtualBox | Linux SSH and AWS EC2 labs |
