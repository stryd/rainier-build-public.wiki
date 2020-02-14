# Overview
Rainier is a docker-based ecosystem for performing builds of our system firmware in the cloud.

It is currently in development.  As it progresses, additional information will be captured here.

# Planned Approach
Github provides actions for automation support.  Rainier uses this infrastructure and a docker image to provide our build tools to the cloud.  By using cloud builds triggered off successful merges, we can produce firmware binaries with a known development ecosystem.  This doesn't just buy us the ability to reproduce our builds, but eventually setup a baseline test suite for ensuring our code meets a fixed bar.

[Github Documentation - Actions](https://help.github.com/en/actions)

# Manuals
[Github Documentation - Action Syntax](https://help.github.com/en/actions/reference/workflow-syntax-for-github-actions)

[Docker Documentation - Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)

# Challenges
* Docker can produce large images.  We're limited to 1GB of storage, 5GB transfer/mo.  This means we need to keep our image size down as low as possible.

# Issue management
For the build ecosystem itself, I'm setting up a project.

[Github Documentation - Project Boards](https://help.github.com/en/github/managing-your-work-on-github/about-project-boards)

# Financial Information
## Github Approach
[Github Documentation - General Billing Info](https://help.github.com/en/github/setting-up-and-managing-billing-and-payments-on-github)

[Github Documentation - Spending Limits](https://help.github.com/en/github/setting-up-and-managing-billing-and-payments-on-github/about-billing-for-github-actions#about-spending-limits) - Configured to $0 by default.

[Github Documentation - Billing for Actions](https://help.github.com/en/github/setting-up-and-managing-billing-and-payments-on-github/about-billing-for-github-actions)

[Github Documentation - Billing for Packages](https://help.github.com/en/github/setting-up-and-managing-billing-and-payments-on-github/about-billing-for-github-packages)

## CircleCI Approach
[CircleCI Documentation - Open Source Credit Usage](https://circleci.com/docs/2.0/credits/#open-source-credit-usage)
[CircleCI Documentation - Docker Layer Caching](https://circleci.com/docs/2.0/faq/#why-does-circleci-charge-for-docker-layer-caching)