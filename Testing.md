To automatically run all unit tests for each microservices separately: `./run_tests.sh '*'` or select one by `./run_tests.sh {microservice_name}`
- This script automatically triggers all `test.sh` scripts under each microservice under `./support/testable_microservice.conf`
- Each script generated automatically report and saved this into `/reports/coverage_{microservice_name}.xml`


# CI
- supporting CI we integrate automatic testing where we use codecov
- Automatic script uses `./run_tests.sh` and afterwards uploads them separately into codecov by flag my given microservice