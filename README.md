# Rancher Prime on the Google Cloud Marketplace

## Command-line instructions

Comprehensive installation and usage documentation can be found at https://documentation.suse.com/cloudnative/rancher-manager/v2.16/en/installation-and-upgrade/installation-and-upgrade.html - this guide covers any differences for the GCP marketplace. After following these steps, refer to the documentation for further configuration and to complete your registration in the SUSE Customer Center.

### Prerequisites

Before you begin, make sure you have the following ready:

- `git`, `kubectl`, and `helm` (v3) installed and connected to your Kubernetes cluster
- A DNS hostname pointing to your load balancer or ingress (for example, `rancher.example.com`)

### Clone this repo

Clone this repo:

```shell
git clone https://github.com/rancher/rancher-prime-gcm
cd rancher-prime-gcm
```

### Install the Application resource definition (CRD)

An `Application` resource is a collection of individual Kubernetes components,
such as Services, Deployments, and so on, that you can manage as a group in Google Cloud Marketplace.

Because `Application` is a Custom Resource Definition (CRD) rather than a built-in Kubernetes type, register it in your cluster before running Helm (otherwise Helm cannot create the `Application` object included in this chart):

```shell
kubectl apply -f "https://raw.githubusercontent.com/GoogleCloudPlatform/marketplace-k8s-app-tools/master/crd/app-crd.yaml"
```

You only need to run this command once per cluster (re-running it is safe if it is already installed).

The Application resource is defined by the
[Kubernetes SIG-apps](https://github.com/kubernetes/community/tree/master/sig-apps)
community. The source code can be found on
[github.com/kubernetes-sigs/application](https://github.com/kubernetes-sigs/application).

### Define install variables

Set the release name, target namespace, chart version, and the hostname you will use to access SUSE Rancher Prime:

```shell
export NAME="rancher"
export NAMESPACE="cattle-system"
export VERSION="2.16.1"
export HOSTNAME="rancher.example.com" # Replace with your actual domain
```

### Download and install a license key

1. Create the target namespace if it does not already exist:

   ```shell
   kubectl create namespace "$NAMESPACE"
   ```

2. In the Google Cloud Console, click **Generate license key** to download your license Secret file and save it in your current directory (typically as `service-account-key.yaml`). This Secret is used by the chart's metering agent (`ubagent`) to report usage to Google Cloud.

   ![GCP Console license example](./images/licence.png)

3. By default, the Rancher chart expects this Secret to be named `rancher-reporting-secret`. We recommend updating `metadata.name` in your license key file to `rancher-reporting-secret` before applying it:

   ```shell
   kubectl -n "$NAMESPACE" apply -f ./service-account-key.yaml
   ```

   If you keep a different Secret name, pass `--set global.gcp.reportingSecret=<your-secret-name>` during the Helm installation below.

### Perform helm install

A helm installation and subsequent management can now be performed as per the default Rancher Prime documentation, sourcing the chart from this repository.

```shell
helm upgrade --install "$NAME" "./charts/$VERSION" \
  --namespace "$NAMESPACE" \
  --set hostname="$HOSTNAME"
```

### Verify the installation

Check that the Rancher server and usage-reporting pods have rolled out:

```shell
kubectl -n "$NAMESPACE" rollout status deploy/rancher
kubectl -n "$NAMESPACE" rollout status deploy/ubagent
```

To retrieve the initial setup URL and auto-generated bootstrap password for your first login, run:

```shell
echo "https://${HOSTNAME}/dashboard/?setup=$(kubectl get secret --namespace "$NAMESPACE" bootstrap-secret -o go-template='{{.data.bootstrapPassword|base64decode}}')"
```
