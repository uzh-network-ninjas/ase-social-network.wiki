# Automated Unit Testing for Microservices

## Execution Instructions

- To automatically execute all unit tests for each microservice individually, use the command `./run_tests.sh '*'`.
- To test a specific microservice, use `./run_tests.sh {microservice_name}`.

## Test Script Execution

This script initiates the execution of all `test.sh` scripts found within each microservice listed in `./support/testable_microservice.conf`. Each `test.sh` script generates a report automatically, which is then saved to `/reports/coverage_{microservice_name}.xml`.

# Manual Testing

## Testing Individual Microservices:

- Each microservice is equipped with its own `test.sh` script, which is designed to conduct tests specific to the microservice and generate a report.
- The script accepts one optional flag (`--with-coverage`) and requires the path to the reports directory.
- Running the script without any flags conducts a basic test.
- When run with the `--with-coverage` flag, it generates a coverage report.

## Testing the Entire Application:

- The entire application can be tested by simply running `./run_tests.sh`.
- To exclusively run unit tests, use `./run_tests.sh --unit-tests '*'` for all microservices, or `./run_tests.sh --unit-tests {microservice_name}` to test a specific microservice.
- Adding the `--with-coverage` flag generates a coverage report, automatically saved in `./reports`.
- To run only integration tests, use `./run_tests.sh --integration-tests`.

## Important Information:

- The list of testable microservices is maintained in `/support/testable_services.conf`. These are executed and matched against the selected tests.

# Continuous Integration (CI):

- To support CI, we automate testing using `./run_tests.sh` and subsequently upload the results to codecov.
- Each microservice's results are uploaded separately using a specific flag for the given microservice.
