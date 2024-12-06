The following is a thorough description of how we implemented Keycloak + GitHub OAuth login into the dashboard NERC deployment.

**1. NERC-prod-deployment Branch**

We store our code for the specific NERC deployment in a separate branch called NERC-prod-deployment. This branch contains a directory named keycloak which stores the Dockerfile used for deploying the Keycloak server and the JSON file specifying the Keycloak server settings.

`git checkout NERC-prod-deployment`

**2. Update keycloak/autopilot-dashboard-realm.json if necessary**

The autopilot-dashboard-realm.json file within the keycloak directory contains configuration settings for the keycloak server. The rootURL, adminURl, baseURL, redirectUris, and webOrigins are set to the current NERC deployment instance URL which is https://prod-autopilot-dashboard-f3dc9e.apps.shift.nerc.mghpcc.org. If you would like to change the main application which the keycloak server will serve, make sure to change these URLs accordingly. The easiest way is to ctrl+F the existing url (starting with prod) and replacing them with the new URL (there are only 5 instances which you must change).

**3. Build and push container image of Keycloak server**

We used Podman to build a container image of the Keycloak server, and we store it in our Quay repository.

```
cd keycloak
podman build -t keycloak .
podman login quay.io
podman tag keycloak quay.io/anish2sinha/autopilot-dashboard:keycloak
podman push quay.io/anish2sinha/autopilot-dashboard:keycloak
```

**4. Deploy Quay image to OpenShift**
Create a new project on your OpenShift topology which pulls the container image from the link. Input the image/tag as a URL: quay.io/anish2sinha/autopilot-dashboard:keycloak
This step is very similar to step 4 in the deployment instructions on the main README