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

**5. Update .env file in app directory**

Add env variables to specify URL of the app and the keycloak server:
```
VITE_KEYCLOAK_URL=https://keycloak-autopilot-dashboard-f3dc9e.apps.shift.nerc.mghpcc.org
VITE_DASHBOARD_URL=https://prod-autopilot-dashboard-f3dc9e.apps.shift.nerc.mghpcc.org
```

For dev purposes, if you would like to define your list of users and admins within your .env, add the following env variables:
```
VITE_USERS=github-user-1,github-user-2,github-user-3
VITE_ADMINS=github-user-2,github-user-3
```
VITE_USERS is the list of github usernames for approved users separated by commas. VITE_ADMINS is the same thing except it is a list of admins.