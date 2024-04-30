# Automated Unit Testing for Microservices

## Execution Instructions

- To execute all unit tests for each microservice individually, use the command `./run_tests.sh '*'`.
- To test a specific microservice, input `./run_tests.sh {microservice_name}`.

## Test Script Execution

This script triggers the execution of `test.sh` scripts located within each microservice specified in `./support/testable_microservice.conf`. Each `test.sh` script produces a report that is automatically saved as `/reports/coverage_{microservice_name}.xml`.

# Manual Testing

## Testing Individual Microservices

- Each microservice contains a `test.sh` script tailored to perform tests specific to that microservice and generate a corresponding report.
- The script accepts an optional `--with-coverage` flag and requires the path to the reports directory to generate a coverage report.
- Executing the script without flags performs a basic test.

## Testing the Entire Application

- The entire application can be tested using the command `./run_tests.sh`.
- To focus exclusively on unit tests, utilize `./run_tests.sh --unit-tests '*'` to test all microservices or `./run_tests.sh --unit-tests {microservice_name}` for a specific microservice.
- The `--with-coverage` flag allows for coverage report generation, which is automatically stored in `./reports`.
- For running only e2e tests, execute `./run_tests.sh --e2e-tests`.

## Important Information

- The list of testable microservices is detailed in `/support/testable_services.conf`, and tests are executed based on this configuration.

# Developing tests

## for Frontend
- setup test infrastructure `./init.sh test -b` (to ensure that all new dependencies are fetched)
- switch to `/support/testing/e2etesting` 
- install node dependencies `npm install`
- setup cypress `npm run cypress:open` and test
- !important information - `./init.sh test` already partially seeds the database with some data, which are further available for testing

# Continuous Integration (CI)

- Our CI process includes automated testing using `./run_tests.sh`, followed by uploading the results to Codecov.
- Results from each microservice are uploaded individually, identified by a specific flag corresponding to that microservice.
