# DevOpsBootcamp
 
Jenkins pipelines, a Jenkins shared library and Bash scripts I built during the **Accenture DevOps Bootcamp** (2026). The labs ran on an AWS EC2 instance in `eu-west-1`.
 
The bootcamp's capstone project, a full CI/CD pipeline to AWS ECS Fargate, is in a separate repo: [bootcamp-capstone-pipeline](https://github.com/Jaguanas/bootcamp-capstone-pipeline).
 
## Repository structure
 
| Path | Description |
| --- | --- |
| `jenkins/` | Declarative Jenkins pipelines |
| `vars/` | Jenkins shared library steps (`deployApp`, `notifySlack`) |
| `scripts/` | Bash scripts that the pipelines validate, run and deploy |
 
## Jenkins pipelines
 
| Pipeline | What it does |
| --- | --- |
| [`Jenkinsfile.basic`](jenkins/Jenkinsfile.basic) | Checks out the repo, validates every script with `bash -n`, runs the non-interactive scripts, deploys them to `/opt/bootcamp-labs` only from `main`, and archives them as build artifacts |
| [`Jenkinsfile.multibranch`](jenkins/Jenkinsfile.multibranch) | Multibranch pipeline with branch-based environments: `feature/*` and `ec2-development` → dev, `ec2-staging` → staging, `main` → production behind a manual approval step. Reads the instance ID from EC2 metadata (IMDSv2), takes build parameters and runs tests in parallel stages |
| [`Jenkinsfile.health`](jenkins/Jenkinsfile.health) | Scheduled health check that runs every ~15 minutes on a cron trigger and archives the report |
| [`Jenkinsfile.ec2-info`](jenkins/Jenkinsfile.ec2-info) | Collects EC2 instance details and saves them as a build artifact |
| [`Jenkinsfile.library`](jenkins/Jenkinsfile.library) | Example pipeline that uses the shared library below |
 
## Shared library
 
The [`vars/`](vars/) folder is a Jenkins shared library, registered in Jenkins as `devops-shared-library`. It gives every pipeline the same reusable steps:
 
- `deployApp(appName, environment, version)` – a standard deployment step
- `notifySlack(message)` – a notification step (a placeholder for a real Slack API call)
```groovy
@Library('devops-shared-library') _
 
deployApp([appName: 'web-app', environment: 'staging', version: '1.0.0'])
notifySlack("Deployment completed for build ${env.BUILD_NUMBER}")
```
 
## Scripts
 
| Script | What it does |
| --- | --- |
| [`system-info.sh`](scripts/system-info.sh) | Prints the host, user, kernel, uptime, memory and disk usage |
| [`health-check.sh`](scripts/health-check.sh) | Reports uptime, disk, memory and CPU load |
| [`ec2-info.sh`](scripts/ec2-info.sh) | Reads instance ID, type, IP addresses, region and availability zone from the EC2 metadata service using IMDSv2 tokens |
 
## Git workflow
 
The repo was also used to practise a Git workflow: feature branches, merging and rebasing, and pull requests into `main`.
 
## Tech
 
Jenkins (declarative and multibranch pipelines, shared libraries) · Bash · AWS EC2 · Git and GitHub
