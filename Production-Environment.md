## Philosophy

* Treat infrastructure as code
* Leverage Kubernetes to stay highly available and scalable
* Leverage a managed Kubernetes service to reduce complexity
* Stay Kubernetes service provider agnostic

## Architecture

The entire Openshiksha application is deployed into a single Kubernetes cluster on Google Kubernetes Engine (GKE). All incoming traffic is handled by an **nginx ingress** which functions as a LoadBalancer. The following components are encapsulated as Kubernetes services and together comprise the entire application:

1. **openshiksha** - the django stateless app - runs the business logic and serves the web pages
2. **openshiksha-cabinet** - the stateful file server that provides access to assignment and submission files
3. **mysql** - the stateful database that backs the openshiksha django app

TODO:

4. **cert-manager** - uses a ClusterIssuer to fetch and renew SSL certificates from Let's Encrypt and plugs into the nginx ingress to provide https support
5. **rancher** - admin UI for kubernetes
6. **prometheus** - monitoring tool
7. **graylog** - logging

TODO: Architecture Diagram

## DevOps Environment Setup

To perform DevOps and to update the deployment, the following tools must be installed:

1. [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl)
2. [helm (v3)](https://helm.sh/docs/intro/install/)
3. [gcloud](https://cloud.google.com/sdk/install) - If updating deployment in GKE
4. Local Kubernetes runtime - If testing the kubernetes deployment locally, such as minikube

## Deployment

### Prerequisites

Setup kubectl context to point to the cluster that you plan to deploy to. For gcloud this requires:

```
gcloud config set project <project-name>
gcloud container clusters get-credentials <cluster-name> --zone <zone-name>
```

### Setup secrets

```bash
kubectl create secret generic mysql-credentials --from-literal mysql-root-password='<root-password>' --from-literal mysql-password='<app-password>' --from-literal mysql-replication-password='<replication-password>'

kubectl create secret generic openshiksha-secret --from-literal secret-key='<secret-key>' --from-literal email-host-password='<email-host-password>' --from-literal superuser-password='<superuser-password>' --from-literal school-admin-password='<openshiksha-school-admin-password>'

# this will only work if local docker installation is authenticated with github packages. See https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-docker-for-use-with-github-packages#authenticating-with-a-personal-access-token
kubectl create secret generic regcred --from-file=.dockerconfigjson=$HOME/.docker/config.json --type=kubernetes.io/dockerconfigjson      
```

### Install Helm Charts

First install the cert-manager helm chart provided by [openshiksha-helm](https://github.com/openshiksha/openshiksha-helm) into a `cert-manager` namespace

```
kubectl create namespace cert-manager

# From repo root dir
helm install cert-manager cert-manager --namespace cert-manager --render-subchart-notes
```

Then install the openshiksha helm chart provided by [openshiksha-helm](https://github.com/openshiksha/openshiksha-helm)

```
# From repo root dir
helm install <release-name> openshiksha --render-subchart-notes --set host=<website-hostname> --set tag=<qa|prod>
```

### Update Helm Chart

```
# From repo root dir
helm upgrade <release-name> openshiksha --render-subchart-notes --set host=<website-hostname> --set tag=<qa|prod>
```

### Check the External IP address exposed by the nginx-ingress to access the Application

```
kubectl get services
```

### DNS setup

The External IP address obtained in the previous step should be set as the DNS A Record value. The default openshiksha helm chart configuration enables access at the `www.` subdomain. If the default configuration is deployed, ensure that another DNS A Record is created for the `www.` subdomain, pointing to the same IP address.

### CI/CD Integration

To automatically deploy openshiksha and openshiksha-cabinet builds to a newly deployed cluster, update the following secrets in Github with the values for the new cluster:

* `GKE_<ENV>_CLUSTER_NAME` - cluster name in GKE for new cluster 
* `GKE_<ENV>_CLUSTER_RELEASE` - release name used while installing openshiksha helm chart
* `GKE_<ENV>_PROJECT_ID` - project ID in GKE for the project that the cluster resides in
* `GKE_<ENV>_SA_KEY` - JSON key file contents for the GKE project's default service account (this key should be generated from GKE)
* `GKE_<ENV>_ZONE_ID` - GKE zone that the cluster is deployed in

**NOTE**: Make sure the above secrets are accessible to both the openshiksha and openshiksha-cabinet repos 

