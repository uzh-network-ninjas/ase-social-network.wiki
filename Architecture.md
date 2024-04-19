# Microservices Architecture Overview

Our system is developed using a microservices architecture, with our current setup including the following microservices: "ms-authenticate", "ms-user", "ms-review", and "ms-frontend". These services are routed through an API gateway in our development environment, which directs requests to the appropriate microservice based on route matching.

Kong, our chosen API gateway, supports JWT-based authentication, enhancing the security and accessibility of the microservices. In a production environment, this architecture would ideally be hosted on a Kubernetes cluster to benefit from easier administration, improved error handling, and robust fault tolerance. While Kong is effective as an API gateway at the ingress level, it can also be replaced by any suitable API gateway depending on the service provider and usage scenario.

# Rationale for Choosing an API Gateway

- An API gateway simplifies the integration of multiple microservices by providing a single entry point. This makes the system easier to scale and manage.
- It allows the frontend application—or any application—to communicate through a single point that manages authentication, logging, security, and other critical functions.
- We chose Kong because it is a leading open-source solution for API gateways, known for its robustness and flexibility.
- We opted not to use the API gateway solutions offered by AWS (or those mimicked by Localstack) due to their ambiguous distinctions between free and paid features. Instead, we selected a fully open-source solution that is compatible with any cloud provider and is well-suited for Kubernetes integration.
- This approach minimizes our dependency on any single cloud provider, mitigating vendor lock-in and facilitating easier transitions if we decide to change providers. If hosted on a Kubernetes cluster, our application can manage its entire architecture provisioning in the cloud, thereby simplifying the process of switching providers.
