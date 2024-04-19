# Application Structure Overview

Our application architecture is structured as follows:
- Each folder prefixed with `ms` represents a microservice that is deployed.
- The `support` folder contains auxiliary data and scripts that are not essential for the application's operation but assist in provisioning the architecture and launching testing processes.

## Microservices Folder Structure
- Each microservice folder contains three Dockerfiles: `.dev`, `.build`, and `.test`, each tailored for different stages of the development process:
  - `.dev` Dockerfile: Configured for the development phase, including necessary structures like hot reloading and development dependencies.
  - `.test` Dockerfile: Outlines the testing architecture, which is often similar to `.build` but may include specific differences, especially for languages that require separate environments for testing dependencies, like npm with dev-only dependencies.
  - `.build` Dockerfile: Designed for the final production build, typically excluding hot reloading and development dependencies.

- Additionally, each microservice folder includes a `test.sh` script which accepts a `--with-coverage` flag to generate a coverage report. This script is crucial as it ensures proper testing across microservices that may be written in different programming languages.

## Support Folder
- The Support folder contains the following subfolders: `testing`, `kong`, `localstack`, and various helper scripts.
  - **Testing**: Houses all testing-related details. The `e2etesting` subfolder contains the entire Cypress repository for end-to-end testing of our application.
  - **Kong**: Includes a Kong configuration YAML file used in our DB-less Kong setup. This file does not support `.env` variables; therefore, a custom entry point is required to replace values in the template accordingly.
  - **LocalStack**: Functions as a local AWS environment, utilizing LocalStack for S3 storage. This includes scripts for provisioning and configuring buckets as needed.

## Other scripts in root
- other scripts and configuration ensure proper run of the development infrastructure
