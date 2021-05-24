UEMS is structured into 7 microservices across 11 docker containers. The following systems are in use:

* HAproxy
  * Used to divide requests between the gateway and the file microservice depending on the file path, anything prefixed with /fs/ is routed through the file webserver. This will eventually support scaling to multiple file providers but this is currently not considered
* Keycloak
  * Handles all authentication and authoriation for the system. This is currently hosted via cloud-iam due to its high requirements and difficulty in setting up a docker image
* RabbitMQ
  * The message broker for the system which is designed to decouple the components and allow advanced scaling through message routing. All communication between micro-services takes place through this
* MongoDB
  * A shared data storage for the entire system, currently a single instance is run that all modules share but it is designed such that each system can run independently
* MongoExpress
  * A debugging view to the mongoDB database
* [`uems-frontend-themis`](/ents-crew/uems-frontend-themis)
  * The React frontend source code which is provide through the gateway 
* [`uems-gateway`](/ents-crew/uems-gateway)
  * Proxies web requests into stateless RabbitMQ messages. This also handles serving the frontend and all authentication and authorization issues through Keycloak. This will be expanded to support multiple hosts but right now does not
* [`uems-files-hermes`](/ents-crew/uems-files-hermes)
  * This handles file hosting for the system. It hosts its own web server which only supports file upload and download which reduces the strain on the gateway but this may need to be revisited when adding scaling
* [`uems-equipment-hephaestus`](/ents-crew/uems-equipment-hephaestus)
  * Microservice to provide CRUD operations on pieces of equipment
* [`uems-event-micro-dionysus`](/ents-crew/uems-event-micro-dionysus)
  * Microservice to provide CRUD operations on events, comments and signups all in one service due to their interlinked nature
* [`uems-state-athena`](/ents-crew/uems-state-athena)
  * Microservice to provide CRUD operations on event and building states for events
* [`uems-user-hera`](/ents-crew/uems-user-hera)
  * Microservice to provide CRUD operations on user metadata that is not stored within keycloak. This may be migrated to a different system later but this handles additional information and properties which are coupled to a keycloak identifier
* [`uems-venues-tartarus`](/ents-crew/uems-venues-tartarus)
  * Microservice to provide CRUD operations on venues

A diagram version of the system is shown below which demonstrates how the components connect.


![UEMS Structure](https://i.imgur.com/zTK3OWu.png)