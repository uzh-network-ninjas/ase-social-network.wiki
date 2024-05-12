# 🤖 Automated Unit Testing for Microservices

## 🚀 Execution Instructions
- **All Microservices:** To execute unit tests across all microservices, use:
  ```
  ./run_tests.sh --unit-tests '*'
  ```
- **Specific Microservice:** For testing a particular microservice:
  ```
  ./run_tests.sh --unit-tests {microservice_name}
  ```

## 📄 Test Script Execution
- The `./run_tests.sh` script initiates the `test.sh` scripts found in each specified microservice, as listed in `./support/testable_microservice.conf`.
- Each `test.sh` script outputs a report saved as `/reports/coverage_{microservice_name}.xml`.

# 🖐️ Manual Testing

## 🧪 Testing Individual Microservices
- Each microservice is equipped with a `test.sh` script tailored to its specific testing requirements, capable of generating detailed reports.
- The script supports an optional `--with-coverage` flag and necessitates a report path to produce a coverage report.
- Running the script without flags conducts a basic test routine.

## 🌐 Testing the Entire Application
- **Full Application Tests:** Execute tests across all components with:
  ```
  ./run_tests.sh
  ```
- **Unit Tests:** For focused unit testing of all or specific microservices:
  ```
  ./run_tests.sh --unit-tests '*' or {microservice_name}
  ```
- **Coverage Reports:** Include the `--with-coverage` flag to generate and store coverage reports in `./reports`.
- **E2E Tests:** For end-to-end tests, run:
  ```
  ./run_tests.sh --e2e-tests
  ```
- By employing e2e testing, we assess all components in our stack, thereby reducing the necessity for partial integration tests specifically targeting the repositories within our microservices. Furthermore, Pymongo undergoes thorough testing to ensure both functionality and security. Given these factors, we refrain from explicitly writing tests for the repositories.

## ℹ️ Important Information
- The configuration for testable microservices is specified in `/support/testable_services.conf`, guiding the execution of tests.

# 🛠️ Developing Tests

## 🌟 For Frontend
- Set up the test environment with all dependencies:
  ```
  ./init.sh test -b
  ```
- Navigate to the testing directory:
  ```
  cd /support/testing/e2etesting
  ```
- Install necessary node dependencies:
  ```
  npm install
  ```
- Initialize and run Cypress for interactive tests:
  ```
  npm run cypress:open
  ```
- **Note:** The database is pre-seeded with test data by `./init.sh test`, available for subsequent testing.

# ⚙️ Continuous Integration (CI)

- Our CI workflow integrates automated tests using `./run_tests.sh`, with results uploaded to Codecov.
- Test results from each microservice are managed individually, distinguished by specific flags linked to each service.