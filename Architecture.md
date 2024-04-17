Our System is developed using microservices architecture
our current setup has follwoing "ms-authenticate", "ms-user", "ms-review", "ms-frontend"

All of these are in development setup served via an API gateway which reroutes the requests to a given microservice mased on route matching.
Kong at the same time allows integration of an JWT-based signature and therefore allows much easier and more secure access to separate microservices. 
In real life setup this application should be most probably hosted by a kubernetes cluster, because of the easier administration as well as error handling and fault scenarios. Kong can still act as an API gateway on the ingress level or can be replaced by any API gateway suitable for the given service provider and usage scenario

# Why we have decided for an API gateway
- API gateway allows easier and scalable integration of multiple microservices with one single entrypoint
- Like that the frontend application or even applications can communicate via single point which can handle all authentification, logging, secruity and similar
- We decided for Kong, as currently one of the OSS applications for API gateways
- We decided against leveraging API gateway from AWS (respectively from Localstack), because of their unclear pro vs free features and decided to go with a full opensource solution, this would be applicable to any cloud provider and theoretically an kubenretes integration. 
 - Being less dependent on a cloud provider enables smaller vendor locing and easier change, if our application will be hosted via kbenteres kubenretes can handle the whole architecture provisioning on a cloud and thus allows very simple exchange of the provider
