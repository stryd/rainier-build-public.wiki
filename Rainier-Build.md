# Overview
Rainier is a docker-based ecosystem for performing builds of our system firmware in the cloud.

It is currently in development.  As it progresses, additional information will be captured here.

# Planned Approach
Github provides actions for automation support.  Rainier uses this infrastructure and a docker image to provide our build tools to the cloud.  By using cloud builds triggered off successful merges, we can produce firmware binaries with a known development ecosystem.  This doesn't just buy us the ability to reproduce our builds, but eventually setup a baseline test suite for ensuring our code meets a fixed bar.

[Github Documentation - Actions](https://help.github.com/en/actions)

# Issue management
For the build ecosystem itself, I'm setting up a project.

[Github Documentation - Project Boards](https://help.github.com/en/github/managing-your-work-on-github/about-project-boards)