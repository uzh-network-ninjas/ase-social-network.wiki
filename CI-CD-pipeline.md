# Our Application's Continuous Integration (CI) Pipeline
Our application utilizes a robust CI pipeline that operates at various stages.

# Code Checks
- Our CI pipeline incorporates SonarQube for automatic assessment of code quality. These checks are executed on each push to any branch.

# Unit Tests and Code Coverage
- As detailed in the Testing section, we generate coverage reports for each testable service.
- These reports are uploaded to Codecov and flagged by each microservice, allowing us to monitor the overall code coverage of our tests.
- This workflow is triggered upon each push to the repository. For pull requests, we also comment with summarized results on the pull requests.
- Unit tests are marked as failed if any test does not pass.

# End-to-End (E2E) Testing
- Instead of integration testing, we have implemented comprehensive E2E testing of the entire application.
- In GitHub, we provision the entire infrastructure via Docker Compose and test the entire application through the frontend.
- As this workflow is resource-intensive, it is automatically triggered only for pull requests to the main branch.

# Automatically Pushing Docker Containers
- On every tagged commit on the main branch (release), we also push the Docker builds to a publicly available Docker repository to facilitate easy deployment.

# Continuous Deployment (CD)
- Currently, our architecture does not support a formal CD phase, except for automatic pushing.
- This decision was primarily made because automation at this stage would not deliver significant additional value to the user and would only automate one step, although it is crucial in practice.
- Implementing CD would not necessarily enhance the code quality, nor is it directly visible to the user. Additionally, a CD component is relatively dependent on the provider.
- Following our `docker-compose.base.yaml` can lead to a relatively clear architecture. The `Kompose` project can utilize this deployment to generate Kubernetes deployment files, though adaptation to our Docker repository would be required. The main challenge remains with the API gateway, as Kong utilizes several possible layers for implementation, primarily through the Kong Ingress Controller, which adds an additional layer to the communication and allows routing to Kubernetes services.
- It is worth noting that the use of Kong in Kubernetes may eventually be replaced by a custom Kubernetes API gateway.
- For local testing of Kubernetes setups, we recommend using Minikube. For deployments to AWS, Google Cloud, or Azure, we suggest using `kops`.
