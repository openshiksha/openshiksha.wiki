## Philosophy

* Treat infrastructure as code
* Leverage Kubernetes to stay highly available and scalable
* Leverage a managed Kubernetes service to reduce complexity
* Stay Kubernetes service provider agnostic

## Architecture

The entire Openshiksha application is deployed into a single Kubernetes cluster on DigitalOcean Managed Kubernetes. All incoming traffic is handled by an **nginx ingress** which functions as a LoadBalancer. The following components are encapsulated as Kubernetes services and together comprise the entire application:

1. **openshiksha** - the django stateless app - runs the business logic and serves the web pages
2. **openshiksha-cabinet** - the stateful file server that provides access to assignment and submission files
3. **mysql** - the stateful database that backs the openshiksha django app
4. **cert-manager** - uses a ClusterIssuer to fetch and renew SSL certificates from Let's Encrypt and plugs into the nginx ingress to provide https support

TODO:

5. **prometheus** - monitoring tool
6. **graylog** - logging

TODO: Architecture Diagram

## DevOps Environment Setup

To perform DevOps and to update the deployment, the following tools must be installed:

1. [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl)
2. [helm (v3)](https://helm.sh/docs/intro/install/)
3. [doctl](https://github.com/digitalocean/doctl#installing-doctl)

## Deployment

### Prerequisites

Setup kubectl context to point to the cluster that you plan to deploy to. For doctl this requires:

```
doctl auth init
# login with digitalocean access token
doctl kubernetes cluster kubeconfig save <cluster-name>
```

### Create namespace for deployment

```bash
kubectl create namespace <qa|prod>
# use the namespace for subsequent commands
kubectl config set-context --current --namespace=<qa|prod>
```

### Setup secrets

```bash
kubectl create secret generic mysql-credentials --from-literal mysql-root-password='<root-password>' --from-literal mysql-password='<app-password>' --from-literal mysql-replication-password='<replication-password>' && \
kubectl create secret generic openshiksha-secret --from-literal secret-key='<secret-key>' --from-literal email-host-password='<email-host-password>' --from-literal superuser-password='<superuser-password>' --from-literal school-admin-password='<openshiksha-school-admin-password>' && \
kubectl create secret generic redis-credentials --from-literal redis-password='<redis-password>' && \
kubectl create secret generic regcred --from-file=.dockerconfigjson=$HOME/.docker/config.json --type=kubernetes.io/dockerconfigjson      
```

### Install Helm Charts

First install the nginx-ingress-controller chart into the `nginx` namespace

```bash
kubectl create namespace nginx
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install nginx bitnami/nginx-ingress-controller -n nginx
```

Then install the cert-manager helm chart provided by [openshiksha-helm](https://github.com/openshiksha/openshiksha-helm) into a `cert-manager` namespace

```
kubectl create namespace cert-manager
# From repo root dir
helm install cert-manager charts/cert-manager --namespace cert-manager --render-subchart-notes
```

Then install the openshiksha helm chart provided by [openshiksha-helm](https://github.com/openshiksha/openshiksha-helm)

```
# From repo root dir
helm install <qa|prod> charts/openshiksha --render-subchart-notes --set host=<website-hostname> --set tag=<qa|prod>
```

### Deploy Updated Helm Chart

```
# From repo root dir
helm upgrade <qa|prod> charts/openshiksha --render-subchart-notes --set host=<website-hostname> --set tag=<qa|prod>
```

### DNS setup

Check the External IP address exposed by the nginx-ingress to access the Application

```bash
kubectl get services -n nginx
```

The External IP address obtained in the previous step should be set as the DNS A Record value.

### Test Deployment (Optional)

```bash
helm test <qa|prod>
```

### CI/CD Integration

To automatically deploy openshiksha and openshiksha-cabinet builds to a newly deployed cluster, update the following secrets in Github with the values for the new cluster:

* `<ENV>_CLUSTER_NAME` - cluster name in DigitalOcean for new cluster 
* `DIGITALOCEAN_ACCESS_TOKEN` - Personal Access Token generated from DigitalOcean Cloud Console

**NOTE**: Make sure the above secrets are accessible to both the openshiksha and openshiksha-cabinet repos

## Local Reproduction of Production Environment (Ubuntu)

1. Install microk8s

```
sudo snap install microk8s --classic
```

2. Configure group membership for microk8s

```
sudo usermod -a -G microk8s $USER
```

3. Logout and Login to activate new group membership
4. Enable microk8s add-ons

```
microk8s enable dns storage helm3 rbac
```

5. Pull down the latest docker images for openshiksha and openshiksha-cabinet and import them into microk8s  (This will only work if local docker installation is authenticated with github packages. See https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-docker-for-use-with-github-packages#authenticating-with-a-personal-access-token)

```
# choose tag
export ENV_TAG=<qa|prod>

docker pull docker.pkg.github.com/openshiksha/openshiksha/openshiksha:$ENV_TAG && docker pull docker.pkg.github.com/openshiksha/openshiksha-cabinet/openshiksha-cabinet:$ENV_TAG && docker save docker.pkg.github.com/openshiksha/openshiksha/openshiksha:$ENV_TAG > openshiksha.tar && docker save docker.pkg.github.com/openshiksha/openshiksha-cabinet/openshiksha-cabinet:$ENV_TAG > openshiksha-cabinet.tar && microk8s ctr image import openshiksha.tar && microk8s ctr image import openshiksha-cabinet.tar && rm openshiksha.tar && rm openshiksha-cabinet.tar

# verify that images are imported
microk8s ctr images ls
```

6. Install the nginx-ingress-controller chart into the `nginx` namespace

```bash
microk8s kubectl create namespace nginx
microk8s helm3 repo add bitnami https://charts.bitnami.com/bitnami
microk8s helm3 install nginx bitnami/nginx-ingress-controller -n nginx
```

7. Create namespace for deployment

```bash
microk8s kubectl create namespace local
# use the namespace for subsequent commands
microk8s kubectl config set-context --current --namespace=local
```

8. Setup secrets

```bash
microk8s kubectl create secret generic mysql-credentials --from-literal mysql-root-password='<root-password>' --from-literal mysql-password='<app-password>' --from-literal mysql-replication-password='<replication-password>'

microk8s kubectl create secret generic openshiksha-secret --from-literal secret-key='<secret-key>' --from-literal email-host-password='<email-host-password>' --from-literal superuser-password='<superuser-password>' --from-literal school-admin-password='<openshiksha-school-admin-password>'

microk8s kubectl create secret generic redis-credentials --from-literal redis-password='<redis-password>'
```

9. Install the openshiksha helm chart provided by [openshiksha-helm](https://github.com/openshiksha/openshiksha-helm)

```
# From repo root dir
microk8s helm3 install local charts/openshiksha --set host=openshiksha-local.org --set tag=<qa|prod> --set ingress.tls=false --set image.pullPolicy=IfNotPresent
```

10. Add host override for Load Balancer IP Address exposed by the nginx-ingress to access the Application

```
microk8s kubectl get services -n nginx
# copy the Cluster IP value for the Load Balancer
sudo vi /etc/hosts
# Add the following line at the end of the file
<copied-IP-address> openshiksha-local.org
```

11. Access the local deployment at http://openshiksha-local.org

### Kubernetes Dashboard for monitoring local cluster (Optional)

```
microk8s kubectl create namespace kubernetes-dashboard

# From repo root dir
microk8s helm3 install dash charts/kubernetes-dashboard -n kubernetes-dashboard --set kubernetes-dashboard.ingress.hosts[0]=k8s.openshiksha-local.org
```

Then add host override for k8s.openshiksha-local.org in /etc/hosts (same value as host override for openshiksha-local.org added above)

