We have set up an initial Jenkins environment as the "development environment" that is needed for the D2.1 deliverable due at month 6.
This is a stand-alone Jenkins running on a server at Scaleway. It can be found [here](http://212.47.254.16:8080/), but note that the location may change in future and the server may not be running continuously in the initial stages.

This Jenkins environment is configured to authenticate against GitHub so you will be prompted for your GitHub login, and you must have been added to the OpenRiskNet GitHub organisation. Specific named users are configured as admins. If you think you need to be an admin contact Tim Dudgeon or another admin.

Instructions for setting up the environment (work in progress) can be found here:
[here](https://github.com/OpenRiskNet/home/blob/master/jenkins/setup.sh)

These documents contain general information of the purpose of the ORN [GitHub](https://docs.google.com/document/d/1VPPHCWEw_XrzyFYN8khnPZDoON4qz3Epnw7_DmWKJCo/edit) and [Development infrastructure](https://docs.google.com/document/d/1lnO8cbewxOqh2EjmoCnxHDht-f3ssC4mlm_TQKQJHrU/edit) environments.

## Back up and restore policies
**TODO**: describe how the Jenkins data is stored and how the environment can be restored in case of a failure.