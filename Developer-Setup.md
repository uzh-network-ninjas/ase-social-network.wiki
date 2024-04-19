# Developer Setup Requirements
The only tool required for the developer setup is Docker installed on the computer.

# Starting Development - Frontend or Backend
- Create a custom `.env` file, for example, use `cp .env.example .env`.
- Run the `./init.sh` command to:
  - Provision the Docker infrastructure in development mode using Docker Compose.
  - Utilize 3 Docker Compose files:
    - **Base**: Establishes the main architecture without exposed ports or services, only connections to the databases.
    - **Kong**: Configures our API gateway using its custom file.
    - **Dev**: Extends the base Docker Compose to expose ports for databases and microservices. This setup facilitates access to each microservice's Swagger documentation and adds hot reloading through volume connections for seamless startups.
- After development, execute `./down.sh` to automatically shut down all running Docker instances.

# Development of Tests (refer to the Testing section for more details)
## Backend Testing
- Connect each microservice's Python execution environment in an IDE such as PyCharm for executing tests.
- If direct interpreter binding is not feasible, the script `./run_tests.sh` allows specifying arguments to test only certain microservices (refer to the Testing section for more details).
## End-to-End (E2E) Testing
- E2E testing employs the Cypress framework.
- Use `./init.sh test` to:
  - Provision a similar infrastructure as the `dev` setting but removes all port exposures and volume bindings.
  - Seed the database to ensure it starts with seeded data for easier testing.
- To develop tests, navigate to `cd /support/testing/e2etesting` where the Cypress folder is located.
- Execute `npm install` to install locally needed dependencies.
- Run `npm run cypress:open` to launch the Electron interface of Cypress and start developing tests.
- All E2E tests can be executed using `./run_tests.sh --e2e-tests`, although this is recommended only for testing CI integration pipelines, as developing tests this way can be time-consuming due to the complete provisioning of the infrastructure.
- After completing development, execute `./down.sh` to shut down the entire Docker infrastructure.
