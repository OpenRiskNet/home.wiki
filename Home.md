Welcome to the OpenRiskNet wiki!

This is the main resource for developer documentation in the
[OpenRiskNet](https://openrisknet.org) project.

## Getting started, helpdesk and FAQ
This type of support is available on
[OpenRiskNet Helpdesk](https://openrisknet.freshdesk.com)

## OpenRiskNet Virtual Environment
The OpenRiskNet VE is based on OpenShift [OKD](https://www.okd.io),
a community distribution of Kubernetes that powers RedHat OpenShift.

>   As well as the community (open source) distribution, RedHat offer
    subscription-based services of the platform, described
    [here](https://www.openshift.com).

Currently the OpenRiskNet project has production and development clusters
of OpenShift, running as a courtesy on the Swedish Science Cloud (SCC) in the
UPPMAX and HPC2N regions with the consoles available at the following URLs: -

-   [https://prod.openrisknet.org/console/](https://prod.openrisknet.org/console/)
-   [https://dev.openrisknet.org/console/](https://dev.openrisknet.org/console/)

These clusters were crafted by hand using the OpenShift installation
guide and related Ansible playbooks but for future VEs the
formation of the cluster has been encapsulated by the OpenRiskNet
**OKD Orchestrator**, a convenient utility designed to simplify the
creation of OpenShift OKD compute environments.

The [OKD Orchestrator](https://github.com/InformaticsMatters/okd-orchestrator)
allows you to define the topology of your cluster using _deployment configurations_
that are designed to simplify and automate cluster formation. The _configurations_
are YAML files that the orchestrator interprets, uses to create your compute
instances and deploy and finally configure OpenShift OKD v3.11. More information can be found
in this [webinar](https://openrisknet.org/events/57/).

The orchestrator contains two example cluster definitions
and initial support for AWS and _Bare Metal_ cluster hardware.
Comprehensive documentation can be found in the repository's _GitHib Pages_.

## OpenRiskNet application deployments
OpenRiskNet applications are deployed into the VE using container images
that are managed by OpenShift YAML-based template files that describe the
application's _Pod_ (container image) its _Services_ (and external _Routes_ if
required) and any _persistent storage_.

>   Eventually services should be installed using either the Template
    Broker (TSB) or Ansible Broker (ASB). For the time-being applications
    are deployed by individual groups using their own template files.

*   [Working with Docker](https://github.com/OpenRiskNet/home/tree/master/docker)
*   [Working with OpenShift](https://github.com/OpenRiskNet/home/tree/master/openshift),
    including a suite of [Recipes](https://github.com/OpenRiskNet/home/tree/master/openshift/recipes)
    for getting started, different types of OpenShift [Environments](https://github.com/OpenRiskNet/home/tree/master/openshift/environments),
    and various [Deployments](https://github.com/OpenRiskNet/home/tree/master/openshift/deployments),
    which are infrastructure or end-user applications that can be deployed to
    an OpenRiskNet Virtual Environment (VE).
*   [[CI-CD-environment]]: Description of the Continuous Integration / Continuous Deployment environment
*   [[Development-Guidelines]]: Developer guidelines
*   [[Deployment-Guidelines]]: Guidelines for deploying applications to an ORN VE
*   [[Glossary]] of the terms used in the project
*   [[Tips-and-tricks]]

A list of applications running on the ORN reference environment can be found [here](https://home.prod.openrisknet.org/).

A catalog of all ORN applications can be found on the [ORN web site](https://openrisknet.org/e-infrastructure/services/).

## Inter-operable OpenRiskNet Services

OpenRiskNet is defining a mechanism for describing services and data that facilitates inter-operability between services deployed to an OpenRiskNet VE. The mechanism for this is to:

1.  Define OpenAPI 3.0 (previously known as Swagger) descriptors for REST web
    services, supplemented with JSON-LD annotations that enhance those
    ontological descriptions with semantic meaning.
2.  Annotate your service's and/or route's OpenShift deployment template with
    annotations that describes it as an OpenRiskNet compliant service which
    will result in it being recognised by the OpenRiskNet registry,
    incorporated into the list of available services and being searchable
    with semantic queries (e.g. for services that generate a particular type
    of output).

* [[Writing OpenAPI and JSON-LD descriptors]]
* [[Annotating your service to make it discoverable]]
* [[Annotating API to make it queryable]]

## Developer sections for use cases and case studies
* [Case study descriptions](https://openrisknet.org/e-infrastructure/development/case-studies/)
* [Jupyter notebooks](https://github.com/OpenRiskNet/notebooks)
* [UseCase-2-Pseudocode](https://github.com/OpenRiskNet/home/wiki/UseCase-2-Pseudocode)
* [e-Infrastructure for developers](https://openrisknet.org/e-infrastructure/developers/)

## Reports

This work is described in the following deliverable reports to the EU:

* [D2.1](https://doi.org/10.5281/zenodo.1479139) - Development infrastructure online
* [D2.2](https://doi.org/10.5281/zenodo.1479444) - Initial API version provided to providers of services
* [D2.3](https://doi.org/10.5281/zenodo.1479475) - Report on deployment of virtual infrastructures with service discovery and container orchestration
* [D2.4](https://doi.org/10.5281/zenodo.2597061) - Final API available for internal and external service providers
* [D2.5](https://doi.org/10.5281/zenodo.3256306) - Compute and data federation
* D2.6 - Reference OpenRiskNet system available online (*this report will be publicly available after the approval by the EC*)

All reports can be accessed also from the [OpenRiskNet Library](https://openrisknet.org/library/?category=Report&audience=&organisation=).
