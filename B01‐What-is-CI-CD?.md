## What is CI/CD?
* CI = Continuous Integration
* CD = Continuous Delivery / Continuous Deployment

>CI/CD is a practice and automation pipeline (that builds, tests, and deploys code) used in software development

## Continuous Integration (CI)
* Developers frequently push code to a shared repository (e.g., GitHub).
* Each push triggers:
  * Automatic build
  * Automated testing

>Goal: Detect errors early.

### Example tools:
* GitHub Actions
* GitLab CI
* Jenkins

## Continuous Delivery (CD)
After CI passes, the code is:
* Automatically packaged
* Ready for release
* Deployment still requires manual approval.

## Continuous Deployment
* Fully automated.
* Every successful change is deployed automatically to production.