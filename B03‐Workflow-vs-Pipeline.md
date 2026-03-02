## What is a Workflow?
A workflow is a defined automation process triggered by an event.

Example triggers:
* push
* pull_request
* schedule
* manual

Example in GitHub Actions:
```yml
name: Java CI
on:
  push:
    branches: [ "main" ]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: mvn test
```
>That entire YAML file = workflow

It defines:
* When to run
* What jobs to run
* What steps to execute

## What is a Pipeline?
* A pipeline is the complete CI/CD process that code goes through.
* Typical pipeline stages:
  * Build
  * Test
  * Package
  * Deploy
  * Monitor

## Key Concept Difference
* Workflow = Implementation detail
* Pipeline = Process flow

| Aspect            | Workflow                       | Pipeline                      |
| ----------------- | ------------------------------ | ----------------------------- |
| Definition        | Automation instructions        | Full delivery process         |
| Scope             | Specific automation file       | Entire CI/CD lifecycle        |
| Level             | Technical configuration        | Conceptual + architectural    |
| Trigger           | Push, PR, schedule             | Code change lifecycle         |
| Example Tool Term | GitHub Actions uses “workflow” | GitLab/Jenkins use “pipeline” |


## Analogy (Airport)
* Pipeline = Entire journey (check-in → security → boarding → flight → landing)
* Workflow = Instructions for security officers on what to check

## Technical View
In GitHub:
* A repository can have multiple workflows
* Together, they form the CI/CD pipeline

Example:
* ci.yml → Build & test workflow
* deploy.yml → Deployment workflow
* security.yml → Code scanning workflow

>All combined = Your delivery pipeline

