# Docker
Docker is in many ways like a VM.  It provides a thin abstraction layer above an operating system for executable code to run.  It notably relies on the underlying kernel, keeping execution speed relatively high.  On the outside, docker looks like a normal executable.  You start it, it runs, and it returns a result.

A docker image is the template for execution.  It contains a collection of files for execution, and a defined entry point.  Images may be based on other images, allowing the bulk of an image to be shared and reused.  

A container is an instance of an image.  If an image is analogous to an application, a container is the application's running process.

Docker containers may be run with limited exposure to the outside environment.  The use of --volume exposes input directories or output directories.  Caution should be taken when opening up access permissions in a container when it runs.

## The Base Image
The tools we're building are tested in ubuntu 18.06.

Docker provides a collection of canonical [base images](https://hub.docker.com/_/ubuntu) from Canonical.  Deriving our base image from this ensures we have control over if we adopt a feature, when we adopt a feature, and how we want to roll back.

## The Build Image
A second image, derived from the Base Image with the appropriate GCC toolchains added to it is responsible for actually performing our builds.