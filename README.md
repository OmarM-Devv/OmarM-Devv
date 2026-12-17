<h1 align="center">Hi, I'm Omar 👋</h1>

<p align="center">
  <strong>Incoming Forward Deployment Engineer Apprentice at Cisco, starting February 2027</strong><br>
  London, UK · working towards AI security
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/omar-m-16a052236/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://github.com/OmarM-Devv?tab=repositories"><img src="https://img.shields.io/badge/All_repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="All my repositories"></a>
</p>

---

## About me

I spent 19 months as a degree apprentice design engineer, and the part I liked most was the automation. That's what pulled me into tech.

I started learning computer science fundamentals in December 2025 and I've been building projects since June 2026. One of them runs on AWS and redeploys itself every time I push a change.

In February 2027 I'm joining Cisco as a Forward Deployment Engineer Apprentice, building AI workflows and automation.

Long term I want to be T-shaped, with a broad base across cloud and data and real depth in AI security. For me that means stopping AI agents from going rogue, and helping the defence when one already has.

If you've only got a minute, have a look at [MatchLens](https://github.com/OmarM-Devv/matchlens-analysis) first (a football data engine), then the [rail data pipeline and API](https://github.com/OmarM-Devv/rail-data-pipeline-api), which serves official station usage data from AWS.

---

## What I'm working on now

I'm in the middle of building an AI agent that has to ask before it changes anything. When an AWS alarm goes off, it reads the metrics and logs and suggests a fix, but it can't make the change itself. My code checks the suggestion against a short list of allowed actions and a size limit, I approve or reject it in Slack, and only then does Terraform apply it.

The guardrails are the part I care about most. The tests will cover the ways it could go wrong: the model sending back rubbish, asking for an action that isn't allowed, going past the size cap, making a second suggestion while one's still open, and someone hiding instructions in the logs (prompt injection).

---

## Projects

| Project | What it is | Main skills |
|---|---|---|
| [MatchLens](https://github.com/OmarM-Devv/matchlens-analysis) | Loads all 1,042 shots from Leicester City's 38 matches in their 2015/16 title winning season into a database, then turns them into match reports and form tables | SQL, PostgreSQL, Python, FastAPI, Docker, automated tests |
| [Rail data pipeline and API](https://github.com/OmarM-Devv/rail-data-pipeline-api) | Cleans official figures on how many people use each of Great Britain's 2,589 railway stations and serves them through an API on AWS that redeploys on every change | Python, pandas, AWS, Terraform, Docker, CI/CD |
| [Rail station usage pipeline](https://github.com/OmarM-Devv/rail-data-pipeline) | The first version of the rail project. It downloads, cleans and checks the data | Python, pandas, data cleaning |
| [AWS EC2 web server lab](https://github.com/OmarM-Devv/aws-ec2-ubuntu-web-server-lab) | I set up a Linux web server in the cloud, locked down who could reach it, tested it, then took it down | AWS, Linux, SSH, networking |
| [Linux SSH lab](https://github.com/OmarM-Devv/linux-ssh-verification-lab) | Two virtual machines on one network. I switched a remote login service on and off and checked it from the other machine | Linux, networking, Nmap |

### [MatchLens](https://github.com/OmarM-Devv/matchlens-analysis): football analysis on a database

[![ci](https://github.com/OmarM-Devv/matchlens-analysis/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/OmarM-Devv/matchlens-analysis/actions/workflows/ci.yml)

I took StatsBomb's free match data for Leicester City's 2015/16 Premier League season, loaded it into PostgreSQL and built a small web app that reports on each match, plus rolling form and home vs away results.

The data gets checked before anything's saved. If something goes wrong nothing is saved at all, so the database never ends up half updated. Form and home vs away results are worked out in SQL, and 16 automated tests run against a real database every time I push, including checks that the totals add up.

<a href="https://github.com/OmarM-Devv/matchlens-analysis"><img src="https://raw.githubusercontent.com/OmarM-Devv/matchlens-analysis/main/docs/images/match-report.png" width="640" alt="MatchLens match report: Manchester City 1–3 Leicester City, 6 February 2016"></a>

<details>
<summary><strong>Technical details</strong> (how it's built and why)</summary>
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

- Each import is validated first, then written in one PostgreSQL transaction under an advisory lock. If it fails, everything rolls back, and if two imports run at once the second one waits instead of clashing. ([ADR 0001](https://github.com/OmarM-Devv/matchlens-analysis/blob/main/docs/adr/0001-single-transaction-with-advisory-lock.md))
- The schema and named queries live in `sql/`. The Python app loads them by name and has no SQL of its own. ([ADR 0004](https://github.com/OmarM-Devv/matchlens-analysis/blob/main/docs/adr/0004-keep-sql-in-named-sql-files.md))
- Rolling form uses `ROWS` window frames. Shots are aggregated before joining so points never get double counted, and I checked the query plans with `EXPLAIN ANALYZE`. ([ADR 0003](https://github.com/OmarM-Devv/matchlens-analysis/blob/main/docs/adr/0003-aggregate-shots-before-joining.md))
- A shot with no xG value gets set aside and logged rather than failing the whole batch. Anything else that's malformed rejects the snapshot before a single row is written. ([ADR 0002](https://github.com/OmarM-Devv/matchlens-analysis/blob/main/docs/adr/0002-set-aside-shots-missing-xg.md))
- 16 integration tests (31 assertions) run against real PostgreSQL in CI. I also ran an outage drill, which found a 130 second hang that I then fixed.

</details>

### [Rail data pipeline and API](https://github.com/OmarM-Devv/rail-data-pipeline-api): data pipeline on AWS

[![CI/CD](https://github.com/OmarM-Devv/rail-data-pipeline-api/actions/workflows/deploy.yml/badge.svg?branch=main)](https://github.com/OmarM-Devv/rail-data-pipeline-api/actions/workflows/deploy.yml)

I took the Office of Rail and Road's station usage figures (April 2024 to March 2025), cleaned and checked them, and put an API on top that answers questions like "which are the busiest stations?". It runs on an AWS server, and GitHub deploys every change to it automatically.

You can try the [health check](http://16.61.66.47:8000/health) and the [API docs](http://16.61.66.47:8000/docs). I switch the server off when I'm not using it to save money, so if the links are dead that's why. The repo has screenshots of it running as well.

The whole setup is defined in code with Terraform, so I can rebuild it exactly the same way each time. Every change gets tested and deployed automatically, and if the new version fails its health check it rolls back to the old one. There are no AWS keys stored in the repo either. GitHub gets short-lived access for each deploy instead.

<a href="https://github.com/OmarM-Devv/rail-data-pipeline-api#system-verification"><img src="https://raw.githubusercontent.com/OmarM-Devv/rail-data-pipeline-api/main/docs/images/05-deploy-remote-output.png" width="640" alt="Deploy log from AWS: health check ok with 2,589 rows loaded, then the pipeline run on the real ORR file"></a>

<details>
<summary><strong>Technical details</strong> (how it's built and why)</summary>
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

- Each deploy runs a one-off pipeline container to refresh the data, then swaps the API container, waits for `/health` and rolls back if the check fails. ([ADR 0001](https://github.com/OmarM-Devv/rail-data-pipeline-api/blob/main/docs/adr/0001-deploy-with-ssm-run-command.md))
- It's sized for a `t3.micro` (1 GiB), which a Terraform validation rule locks in. Each container has a 700 MiB memory limit, and ECR only keeps the last 3 images. ([ADR 0003](https://github.com/OmarM-Devv/rail-data-pipeline-api/blob/main/docs/adr/0003-single-t3-micro-with-docker.md))
- GitHub Actions gets short-lived AWS credentials through OIDC. The IAM trust policy is pinned to GitHub's immutable subject claim, which uses numeric owner and repo IDs, so only `main` of this repo can deploy. ([ADR 0002](https://github.com/OmarM-Devv/rail-data-pipeline-api/blob/main/docs/adr/0002-github-oidc-with-immutable-subject.md))
- Terraform strips Windows line endings from the server's start-up script. Without that, a checkout on Windows makes Terraform want to replace the server (found that one out the hard way).
- The pipeline validates the whole dataset before writing and swaps the files in atomically. The deploy log shows 2,589 stations and 7,767 ticket rows, and `/health` reports how many rows are loaded. ([ADR 0004](https://github.com/OmarM-Devv/rail-data-pipeline-api/blob/main/docs/adr/0004-validate-before-writing-keep-last-good-data.md))

</details>

---

## Security in what I've built

These are the habits I want to take into AI security, and they're already in my projects.

- No cloud keys are stored anywhere. GitHub Actions gets short-lived AWS credentials through OIDC, and only `main` of one repo can deploy. ([Rail API, ADR 0002](https://github.com/OmarM-Devv/rail-data-pipeline-api/blob/main/docs/adr/0002-github-oidc-with-immutable-subject.md))
- The MatchLens web app connects to the database with a read-only role, so a bug in the app can't change the data.
- Both pipelines check the whole dataset before writing anything, and the rail API goes back to the previous version if a new one fails its health check.
- In the EC2 and Linux labs I restricted who could connect, then checked from another machine (with Nmap as well) that only what I meant to leave open was open.

---

## Tech stack

Where I've actually used each tool:

| Area | Tools | Where I've used them |
|---|---|---|
| Languages | Python, SQL | Both main projects |
| Data | pandas, PostgreSQL 16, SQLAlchemy 2.0 | Cleaning and reshaping the rail data; the MatchLens schema, loader and queries |
| APIs | FastAPI, Pydantic, Jinja2 | Both main projects |
| Testing and quality | pytest, pytest-cov, ruff | MatchLens has 16 integration tests. Rail has 15 tests, 85% coverage, plus lint and format checks |
| Containers | Docker, Docker Compose | Multi-stage images that don't run as root, and a locked down Compose stack |
| Infrastructure as code | Terraform | EC2, ECR, IAM, the GitHub OIDC provider and security groups |
| AWS | EC2, ECR, IAM, Systems Manager, Elastic IP | The rail deployment and the EC2 web server lab |
| CI/CD | GitHub Actions, OIDC | Tests on every push, then build, push and deploy on `main` |
| Linux and networking | Ubuntu, systemctl, SSH, Nmap, VirtualBox | The Linux SSH and AWS EC2 labs |
