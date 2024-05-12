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
- **Rationale for Selection:** As application based on microservices architecture have distributed logic, their debugging and logging is therefore much more complicated than in monolith application. We use Loki as a lightweight logs collector for decentralized services. Its compatibility with microservices, ease of use, possible scalability and compatibility with our desired dashboard interface were the critical decision points.

### Grafana
- **Integration with Loki:** Provides a visual interface for monitoring logs and system health, seamlessly integrating with Loki.
- **Dashboards:** Currently, our system includes two primary dashboards:
  - **Access Monitoring:** Tracks endpoint access patterns.
  - **Error Tracking:** Focuses on identifying and analyzing errors within the application.
- **Rationale for Selection:** Grafana is one of the most used dashboarding interfaces, next to ELK stack. Since we decided to use Loki, it makes more sense to go with Grafana than with ELK stack. Grafana further enables easier integration of not ELK components, which makes our application less dependent on any vendors.

### LocalStack
- As an local AWS, we use LocalStack in E2E testing and in local development to be able to develop with the advantage of cloud applications without need to connect to AWS services in the development stage.
- LocalStack was recommended as a suitable alternative for simulating cloud applications locally, although we encountered some challenges with integrating certain services, such as the Elastic Docker repository and API gateway, due to their complexity in pricing. At the end, we implemented S3 storage to facilitate faster local development without requiring an AWS account. This approach also allows us to provision individual instances for each developer at their machine, thus avoiding the use of cloud services in local development.

## Open Ports and Routing Configuration
- In our architecture, we have intentionally hardcoded ports and URLs in Kong and Docker Compose to maintain compatibility with the course administration and ensure portability. While these ports could be moved to environment (ENV) settings for greater flexibility, doing so would increase the operator's responsibility and risk of disrupting the application's functionality.
- As a result, our current configuration strictly adheres to the defined ports. In scenarios where deployment extends to distributed environments (e.g., Kubernetes, multiple VMs), each deployment model may vary. Consequently, routing between applications will need appropriate adjustments.
- Adjustments can be efficiently implemented through modifications to our API gateway.
- The main application is hosted on port 8000, with other services being accessible in development and testing environments as required.

Our approach leverages these tools to ensure a robust, scalable, and efficient microservices environment, enhancing both developer and operator experiences. This strategic choice of tools and architecture underpins our commitment to building a resilient and flexible system that adapates to evolving business needs and technological advancements.