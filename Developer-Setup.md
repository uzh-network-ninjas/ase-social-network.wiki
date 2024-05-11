# 🛠️ Developer Setup Requirements
To set up the development environment, you will need Docker installed on your computer. Ensure your terminal is POSIX compatible, with options like Mintty or Cygwin being suitable.

# 🚀 Starting Development - Frontend or Backend
- **Set up your Google Cloud project:** If you already have a `Google API Key` and a `Google API Map Key` you can skip this step.
    - [Create a Google Cloud project](https://developers.google.com/maps/documentation/javascript/cloud-setup)
    - [Enable the Maps JavaScript API](https://console.cloud.google.com/apis/library/maps-backend.googleapis.com?utm_source=Docs_EnableAPIs&utm_content=Docs_maps-backend)
    - [Enable the Places API](https://developers.google.com/maps/documentation/javascript/places#enable_apis)
    - [Create a map ID](https://developers.google.com/maps/documentation/javascript/advanced-markers/start#create_a_map_id)
- **Environment Setup:** 
    - Begin by creating a custom `.env` file from the template:
  ```plaintext
  cp .env.example .env
  ```
    - Add your `Google API Key` and `Google API Map Key` to your newly created `.env` file:
  ```plaintext
  GOOGLE_API_KEY=<Google API Key>
  GOOGLE_API_MAP_ID=<Google API Map Key>
  ```
- **Initialization Script:** Execute `./init.sh` to:
  - **Provision Docker Infrastructure:** Uses Docker Compose in development mode.
  - **Compose Files Utilized:**
    - **Base:** Establishes the core architecture with database connections but without exposed ports.
    - **Kong:** Sets up the API gateway configurations.
    - **Dev:** Extends the base setup to expose ports for databases and microservices, enabling access to Swagger documentation and incorporating hot reloading for efficient development.
- **Shutdown:** Use `./down.sh` to gracefully stop all Docker instances post-development.

# 🧪 Development of Tests
## Backend Testing
- **IDE Integration:** Link each microservice's Python environment with an IDE (e.g., PyCharm) for test execution.
- **Script Usage:** If IDE integration is impractical, use `./run_tests.sh` with specific microservice arguments for targeted testing. Further details are available in the Testing section.

## End-to-End (E2E) Testing
- **Framework:** E2E testing is conducted using the Cypress framework.
- **Test Environment Setup:** Run `./init.sh test` to:
  - **Provision Test-Specific Infrastructure:** Mimics the 'dev' environment but omits port exposures and volume bindings to facilitate a controlled testing scenario.
  - **Database Seeding:** Ensures the database starts with predefined data for consistent test conditions.
- **Test Development:**
  - Navigate to the Cypress directory:
    ```plaintext
    cd /support/testing/e2etesting
    ```
  - Install dependencies locally:
    ```bash
    npm install
    ```
  - Launch Cypress's Electron interface for test creation and execution:
    ```bash
    npm run cypress:open
    ```
- **Test Execution:** Utilize `./run_tests.sh --e2e-tests` for running all E2E tests, typically suited for CI pipeline integrations. Note: Developing tests directly through this script is less efficient due to the complete setup each run requires.
- **Cleanup:** After test development, shut down the Docker infrastructure with `./down.sh`.