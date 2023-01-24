# Class structure
* Our **Api-Definitions** are maintained in Spring-Rest-Interface definitions living in the `api` module of the microservice project. The interface shoudl make use of extensive Annotations like @Operation, @ApiResponses. From those files, an `OpenApi.yaml` file will be generated. The main benefit is that we define the API in Kotlin, rather than another yaml-language, resulting in good IDE support. Adoption for other services is still easy, as OpenApi Files exist. 
No RequestMappings outside the module api should exist. The Interfaces should not contain default implementations.
* For each Interface in `api`, there exists a corresponding implementation in `controller`. Controller methods should be very short - in case of doubt, extract functionality to service classes
* `interfaces` contain microservice internal interfaces.
* `model`  contains data objects used in the service or the outside world
* `service` contains classes that implement a variety of (business-) functionalities

# Architecture
TODO: Backend, EDC, EuroDaT, External Systems, UI

## Architecture Diagram

The overall architecture is visualized in this diagram: https://github.com/d-fine/Dataland/blob/main/documentation/architecture.drawio 
