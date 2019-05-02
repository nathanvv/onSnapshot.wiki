Skip to content
 
Search or jump to…

Pull requests
Issues
Marketplace
Explore
 
@nathanvv 
10
31 9 jamesdaniels/onSnapshot
 Code  Issues 0  Pull requests 0  Projects 0  Wiki  Insights
Workshop
Jason Dobry edited this page an hour ago · 6 revisions
ng-conf 2019 workshop
Things you need
Node.js
Google account
Firebase Tools
Google Cloud SDK
Note: If you use the Google Cloud Shell for this tutorial then you don't need to install anything locally.

Getting Started
Clone the repository:

git clone git@github.com:jamesdaniels/onSnapshot.git \
  && cd onSnapshot
Read about Firebase:

https://firebase.google.com

Read about Google Cloud Run:

https://cloud.google.com/run

Take a look at our demo Angular Universal application:

https://github.com/jamesdaniels/onSnapshot

Do the Cloud Run quickstart:

https://cloud.google.com/run/docs/quickstarts/prebuilt-deploy

Running our app
Do the Before you Begin in the Google Cloud Source Repositories quickstart:

https://cloud.google.com/source-repositories/docs/quickstart#before-you-begin

Go to https://console.cloud.google.com and open the Cloud Shell.

Create a new repository:

gcloud source repos create onSnapshot
Clone the new repository:

gcloud source repos clone onSnapshot && cd onSnapshot
Add https://github.com/jamesdaniels/onSnapshot as a remote:

git remote add upstream https://github.com/jamesdaniels/onSnapshot
Pull from upstream:

git pull upstream
Checkout master:

git checkout master
Push master to origin:

git push origin master
Install app dependencies:

npm install
Build the app:

npm run build:all
Run the app:

npm run serve:ssr
Change Web Preview port to 4200.

Open the Web Preview.

Note: The Service Worker takes over and we don't get server-side rendering.

Try curling the preview from Mac (hint: it doesn't work).

Open a 2nd Cloud Shell to curl the app:

curl localhost:4200
Note: We get a fully server-side rendered response.

Stop the app.

Deploying our app
Do the 2nd Cloud Run quickstart, except use the onSnapshot code:

https://cloud.google.com/run/docs/quickstarts/build-and-deploy

Add this .gcloudignore file:

dist
node_modules
public

functions/node_modules
functions/lib
Add this Dockerfile:

# Use the official Node.js 10 image.
# https://hub.docker.com/_/node
FROM node:10

# Create and change to the app directory.
WORKDIR /usr/src/app

# Copy application dependency manifests to the container image.
# A wildcard is used to ensure both package.json AND package-lock.json are copied.
# Copying this separately prevents re-running npm install on every code change.
COPY package.json package*.json ./

# Install dependencies.
RUN npm i

# Copy local code to the container image.
COPY . .

# Build the application
RUN npm run build:all

# # Run the web service on container startup.
CMD [ "npm", "run", "serve:ssr" ]
Use these commands to deploy:

gcloud builds submit --tag gcr.io/[PROJECT_ID]/universal
gcloud beta run deploy --image gcr.io/[PROJECT-ID]/universal
where [PROJECT_ID] is your Cloud project ID. Choose to allow unauthenticated requests.

Open the URL printed to the terminal to see the app.

Note: Again notice that the Service worker takes over and we don't get the server-side rendered HTML.

Curl the app:

curl [YOUR_APP_URL]
Note: Notice that when curling you do get the server-side rendered HTML.

Deploying our app using Cloud Build
Read https://cloud.google.com/run/docs/continuous-deployment.

Add a cloudbuild.yaml file:

steps:
# build the base image using Kaniko for caching
- name: 'gcr.io/kaniko-project/executor:latest'
  waitFor: ['-']
  id: DOCKER_BUILD
  args:
  - --destination=gcr.io/$PROJECT_ID/universal:$BUILD_ID
  - --cache=true

# deploy the container to Cloud Run
- name: 'gcr.io/cloud-builders/gcloud'
  args:
  - beta
  - run
  - deploy
  - universal
  - --image=gcr.io/$PROJECT_ID/universal:$BUILD_ID
  - --region=us-central1
  id: DEPLOY_CLOUD_RUN
  waitFor: [DOCKER_BUILD]

images: ['gcr.io/$PROJECT_ID/universal']
Deploy with the following command:

gcloud builds submit --config cloudbuild.yaml .
Setup a Build Trigger for automatic deployments:

https://cloud.google.com/cloud-build/docs/running-builds/automate-builds

Debugging the app
Install the Google Stackdriver agents:

npm i --save @google-cloud/trace-agent @google-cloud/debug-agent @google-cloud/profiler
Add them to the top of server.ts:

import * as TraceAgent from '@google-cloud/trace-agent';
TraceAgent.start();

import * as Profiler from '@google-cloud/profiler';
Profiler.start();

import * as DebugAgent from '@google-cloud/debug-agent';
DebugAgent.start();
Appendix
Enable the Stackdriver Profiler API:

https://console.cloud.google.com/apis/library/cloudprofiler.googleapis.com

Enable the Stackdriver Error Reporting API:

https://console.cloud.google.com/apis/library/clouderrorreporting.googleapis.com

Enable the Cloud Build API

https://console.cloud.google.com/apis/library/cloudbuild.googleapis.com

 Pages 2
Find a Page…
Home
Workshop
Clone this wiki locally
https://github.com/jamesdaniels/onSnapshot.wiki.git
© 2019 GitHub, Inc.
Terms
Privacy
Security
Status
Help
Contact GitHub
Pricing
API
Training
Blog
About
