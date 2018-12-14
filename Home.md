Welcome to the OpenRiskNet wiki!

This is the main resource for developer documentation in the [OpenRiskNet](https://openrisknet.org) project.

## Getting started, helpdesk and FAQ
This type of support is available on [OpenRiskNet Helpdesk](https://openrisknet.freshdesk.com)

## OpenRiskNet VRE and application deployments
 
* [Working with Docker](https://github.com/OpenRiskNet/home/tree/master/docker)
* [Working with OpenShift](https://github.com/OpenRiskNet/home/tree/master/openshift), including a suite of [Recipes](https://github.com/OpenRiskNet/home/tree/master/openshift/recipes) for getting started, different types of OpenShift [Environments](https://github.com/OpenRiskNet/home/tree/master/openshift/environments), and various [Deployments](https://github.com/OpenRiskNet/home/tree/master/openshift/deployments), which are infrastructure or end-user applications that can be deployed to an OpenRiskNet environment (also know as a Virtual Research Environment, or VRE).
* [[CI-CD-environment]]: Description of the Continuous Integration / Continuous Deployment environment
* [[Development-Guidelines]]
* [[Glossary]] of the terms used in the project
* [[Tips-and-tricks]]
* [[Apache-Spring-Microservice]] a recipe for creating a java microservice with REST / OpenAPI 3.0 / docker (TODO - move this example to the `recipes` location in the second link)  

## Inter-operable OpenRiskNet Services

OpenRiskNet is defining a mechanism for describing services and data that facilitates inter-operability between services deployed to an OpenRiskNet VRE. The mechanism for this is to:

1. Define OpenAPI 3.0 (previously known as Swagger) descriptors for REST web services, supplemented with JSON-LD annotations that enhance those ontological descriptions with semantic meaning.
2. Annotate your service's and/or route's OpenShift deployment template with annotations that describes it as an OpenRiskNet compliant service which will result in it being recognised by the OpenRiskNet registry, incorporated into the list of available services and being searchable with semantic queries (e.g. for services that generate a particular type of output).

* [[Writing OpenAPI and JSON-LD descriptors]]
* [[Annotating your service to make it discoverable]]

## Developer sections for use cases
* [[UseCase-2-Pseudocode]]

## Reports

This work is described in the following deliverable reports to the EU:

* [D2.1](https://doi.org/10.5281/zenodo.1479139) - Development infrastructure online
* [D2.2](https://doi.org/10.5281/zenodo.1479444) - Initial API version provided to providers of services.
* [D2.3](https://doi.org/10.5281/zenodo.1479475) - Report on deployment of virtual infrastructures with service discovery and container orchestration
* [D2.4](https://docs.google.com/document/d/1Vh3WUeABf6ac5-sf4QLvEZKkzUdVceha3dM_ZWf9MfQ/edit) - Final API available for internal and external service providers. _Note: this report is not yet approved and only available to project members_.