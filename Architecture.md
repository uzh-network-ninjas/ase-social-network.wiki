 # 🌐 Microservices Architecture Overview

Our system employs a microservices architecture, currently comprising the following components:
- **ms-authenticate:** Handles authentication processes.
- **ms-user:** Manages user information and interactions.
- **ms-review:** Processes reviews and related functionalities.
- **ms-frontend:** Serves the user-facing frontend application.

These services are seamlessly integrated through Kong, our chosen API gateway, which directs requests based on route matching. Kong not only facilitates JWT-based authentication for enhanced security but is also ideally suited for deployment in a Kubernetes environment, offering benefits like simplified administration and robust fault tolerance.

## 🚀 Rationale for Choosing an API Gateway

- **Unified Access Point:** Provides a single entry for integrating multiple microservices, simplifying scalability and management.
- **Centralized Functions:** Manages critical operations like authentication, logging, and security through one hub.
- **Flexibility and Robustness:** Kong's open-source nature makes it adaptable for various deployment scenarios, including cloud environments and Kubernetes.
- **Independence from Cloud Providers:** Our selection prioritizes minimizing vendor lock-in, enabling easier transitions between cloud services if needed.

## 📊 Supporting Infrastructure

### Loki
- **Purpose:** Facilitates logging across our decentralized architecture by capturing and aggregating logs from various microservices.
- **Deployment Benefits:** Loki's lightweight design is ideal for cloud deployment, supporting efficient log management without complex configurations.

### Grafana
- **Integration with Loki:** Provides a visual interface for monitoring logs and system health, seamlessly integrating with Loki.
- **Dashboards:** Currently, our system includes two primary dashboards:
  - **Access Monitoring:** Tracks endpoint access patterns.
  - **Error Tracking:** Focuses on identifying and analyzing errors within the application.

### LocalStack
- As an local AWS, we use LocalStack in E2E testing and in local development to be able to develop with the advantage of cloud applications without need to connect to AWS services in the development stage.

Our approach leverages these tools to ensure a robust, scalable, and efficient microservices environment, enhancing both developer and operator experiences. This strategic choice of tools and architecture underpins our commitment to building a resilient and flexible system that adapates to evolving business needs and technological advancements.