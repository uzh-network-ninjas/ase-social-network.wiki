# 🏗️ Application Structure Overview

Our application's architecture is meticulously organized to support development, testing, and deployment efficiently:

## 📦 Microservices Structure
- **Microservice Prefix:** Each folder beginning with `ms` is a deployed microservice.
- **Dockerfiles:**
  - **`.dev` Dockerfile:** Configured for development, includes hot reloading and necessary development dependencies.
  - **`.test` Dockerfile:** Tailored for testing; similar to `.build` but includes specific setups for test dependencies.
  - **`.build` Dockerfile:** Prepared for production builds, it strips out non-essential features like hot reloading.

- **Testing Script:** Each microservice includes a `test.sh` script that accepts a `--with-coverage` flag for generating detailed testing coverage across different programming environments.

## 🛠️ Support Folder
- **Subfolders:**
  - **Testing:** Contains all testing scripts and frameworks, including the `e2etesting` subfolder, which is the root for the Cypress framework used for end-to-end testing.
  - **Kong:** Hosts the Kong API gateway configuration files necessary for our DB-less setup, requiring custom scripts to inject environment variables into configurations.
  - **LocalStack:** Emulates AWS services locally, such as S3 storage, with scripts for setting up and configuring necessary buckets.
  - **Grafana:** Includes dashboards and configurations for monitoring and visualizing application metrics and logs seamlessly.

## 📑 Other Scripts in Root
- **Utility Scripts:** Additional scripts and configurations are present to ensure the smooth running of the development infrastructure, integrating all components effectively.

This structure provides a robust framework for our microservices-based application, supporting seamless transitions between development phases and ensuring efficient operations across various environments.