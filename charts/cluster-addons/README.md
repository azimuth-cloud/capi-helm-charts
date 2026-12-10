# cluster-addons chart <!-- omit in toc -->

This [Helm chart](https://helm.sh/) manages the deployment of addons for a
[Kubernetes](https://kubernetes.io) cluster deployed using
[Cluster API](https://cluster-api.sigs.k8s.io/). It is a dependency of the cluster management
charts from this repository, e.g. [openstack-cluster](../openstack-cluster).

Addons are managed using custom resources provided by the
[Cluster API Addon Provider](https://github.com/azimuth-cloud/cluster-api-addon-provider),
which must be installed. Please also read the documentation for the addon provider to
see how addons are defined.

## Contents <!-- omit in toc -->

- [Container Network Interface (CNI) plugins](#container-network-interface-cni-plugins)
- [OpenStack integrations](#openstack-integrations)
  - [Cinder CSI and storage class](#cinder-csi-and-storage-class)
  - [Manila CSI and storage class](#manila-csi-and-storage-class)
  - [Keystone authenticating webhook](#keystone-authenticating-webhook)
- [Ingress controllers](#ingress-controllers)
- [Metrics server](#metrics-server)
- [Monitoring and logging](#monitoring-and-logging)
- [Custom addons](#custom-addons)

## Container Network Interface (CNI) plugins

This chart can install either [Calico](https://docs.projectcalico.org/about/about-calico) or
[Cilium](https://cilium.io/) as a
[CNI plugin](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
to provide the pod networking in a Kubernetes cluster. By default, the Calico CNI will be
installed.

To switch the CNI to Cilium, use the following in your Helm values:

```yaml
cni:
  type: cilium
```

> **NOTE**
>
> When Cilium is used, the
> [Cilium kube-proxy replacement](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)
> is configured by default with no further action required.

To disable the installation of a CNI completely, use:

```yaml
cni:
  enabled: false
```

When using Calico there is a one off `Job` deployed to the tenant cluster to install the necessary CRDs.
This is defined as a `Manifest` in the management cluster and can be found in `calico.yaml`.
The container image that installs the CRDs is `scripts/Dockerfile.calico` and the script itself is
`scripts/install-calico-crds.sh`.
The container image should use the same tag as the Calico CRD chart version it installs eg
`quay.io/azimuth/install-calico-crds:v3.33.0`.
The image is built and pushed manually because CRD updates are rare and must be managed carefully.

Additional configuration options are available for each - see [values.yaml](./values.yaml).

## OpenStack integrations

Kubernetes allows cloud providers to provide various plugins to integrate with the
underlying infrastructure, for example
[Cloud Controller Managers (CCMs)](https://kubernetes.io/docs/concepts/architecture/cloud-controller/),
[Container Storage Interface (CSI) implementations](https://kubernetes-csi.github.io/docs/)
and [authenticating webhooks](https://kubernetes.io/docs/reference/access-authn-authz/webhook/).

This chart is able to deploy the CCM, the Cinder and Manila CSI plugins and the Keystone
authenticating webbook from the
[Kubernetes OpenStack cloud provider](https://github.com/kubernetes/cloud-provider-openstack),
which allows your Kubernetes cluster to integrate with the OpenStack cloud on which it is deployed.
This enables features like automatic labelling of nodes with OpenStack information (e.g. server ID
and flavor), automatic configuration of hostnames and IP addresses, managed load balancers for
services and dynamic provisioning of RWO and RWX volumes.

By default, the OpenStack integrations are not enabled. To enable OpenStack integrations on the
target cluster, use the following in your Helm values:

```yaml
openstack:
  enabled: true
```

> **TIP**
>
> When using the [openstack-cluster chart](../openstack-cluster/), the OpenStack integrations
> are enabled by default in the values for the chart.

To configure options for the `[Networking]`, `[LoadBalancer]`, `[BlockStorage]` and `[Metadata]`
sections of the cloud-config file, you can use Helm values, e.g.:

```yaml
openstack:
  cloudConfig:
    Networking:
      public-network-name: public-internet
    LoadBalancer:
      lb-method: LEAST_CONNECTIONS
      create-monitor: true
    BlockStorage:
      ignore-volume-az: true
    Metadata:
      search-order: metadataService
```

The `[Globals]` section is populated such that the credential used by the `OpenStackCluster`
object is also used by OpenStack integration on the cluster.

For the available options, consult the documentation for the
[CCM](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/openstack-cloud-controller-manager/using-openstack-cloud-controller-manager.md#config-openstack-cloud-controller-manager)
and the
[Cinder CSI plugin](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/cinder-csi-plugin/using-cinder-csi-plugin.md#block-storage).

Additional configuration options are available for the OpenStack integrations - see
[values.yaml](./values.yaml) for more details.

### Cinder CSI and storage class

The [Cinder service](https://docs.openstack.org/cinder/latest/) in an OpenStack cloud provides
[block volumes](https://en.wikipedia.org/wiki/Block-level_storage) for workloads. These volumes
can only be attached to a single pod at once, referred to as read-write-one (RWO).

Cinder is available on the vast majority of OpenStack clouds, and so the Cinder CSI is installed
by default whenever the OpenStack integrations are enabled. As part of this, a default
[storage class](https://kubernetes.io/docs/concepts/storage/storage-classes/) is installed that
allows Cinder volumes to be requested and attached to pods using
[persistent volume claims](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).
This storage class uses the default Cinder volume type and the `nova` availability zone, and
is configured as the default storage class for the cluster.

To change the Cinder availability zone or volume type for the default storage class, use the
following values:

```yaml
openstack:
  csiCinder:
    defaultStorageClass:
      availabilityZone: az1
      volumeType: fast-ssd
```

### Manila CSI and storage class

In contrast to Cinder, the [Manila service](https://docs.openstack.org/manila/latest/) provides
shared filesystems for cloud workloads. These volumes can be attached to multiple pods
simultaneously, referred to as read-write-many (RWX).

Because Manila is often not deployed on OpenStack clouds, it is not enabled by default even when
the OpenStack integrations are enabled. To enable the Manila CSI, set the following variable:

```yaml
openstack:
  csiManila:
    enabled: true
```

The Openstack Manila CSI driver currently supports [CephFS](https://docs.ceph.com/en/latest/cephfs/) and NFS backends.

#### CephFS

To utilise the CephFS support in the Manila CSI, the CephFS CSI plugin must
also be enabled:

```yaml
csi:
  cephfs:
    enabled: true
```

By default, this will result in the Manila CSI creating volumes using the `cephfs` share type. If
you need to use a different share type, use the following:

```yaml
openstack:
  csiManila:
    defaultStorageClass:
      parameters:
        type: cephfs_type
```

Any of the storage class parameters
[specified in the Manila CSI docs](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/manila-csi-plugin/using-manila-csi-plugin.md) can be given under
`openstack.csiManila.defaultStorageClass.parameters`. For example, to use the `kernel` mounter
rather than the default `fuse` mounter, which can help performance, use the following:

```yaml
openstack:
  csiManila:
    defaultStorageClass:
      parameters:
        cephfs-mounter: kernel
```

#### NFS

If the NFS backend is enabled with

```
csi:
  csiNfs:
    enabled: true
```

the Manila addon's StorageClass will default to using it as a provisioner.

As with the CephFS backend, any of the storage class parameters
[specified in the Manila CSI docs](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/manila-csi-plugin/using-manila-csi-plugin.md) can be given under
`openstack.csiManila.defaultStorageClass.parameters`.

To set access rules for the share, the CIDR block of allowed clients can be set
with e.g

```
csi:
  csiNfs:
    shareClient: 0.0.0.0/0
```

Unlike the CephFS backend, the Manila share type is not set by default, as due
to the network segementation required to control access to NFS backed Manila
shares, there is unlikely to be a single public share type for all users. In
order to deploy the NFS backend into clusters across projects with
(Azimuth,)[https://github.com/azimuth-cloud/azimuth-config] which assumes
homogenous capi-helm-charts values for clusters across all projects, the option
to set

```
openstack:
  csiManila:
    defaultStorageClass:
      projectIdShareType: true
```

has been included. This will assume that each project has a share type that's
name is the project's ID.

### Keystone authenticating webhook

The [k8s-keystone-auth](https://github.com/heytrav/helm-charts/tree/main/charts/k8s-keystone-auth)
webhook can be installed by enabling the `k8sKeystoneAuth` subchart. Note that you will need to provide
the **auth url** and **project id** for the Openstack tenant where you are deploying your cluster.

```yaml
openstack:
  k8sKeystoneAuth:
    enabled: true
    values:
      openstackAuthUrl: $OS_AUTH_URL
      projectId: $OS_PROJECT_ID
```

## Ingress controllers

Running an
[Ingress Controller](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
on your Kubernetes cluster enables the use of
[Ingress resource](https://kubernetes.io/docs/concepts/services-networking/ingress/)
to manage HTTP(S) traffic flowing in and out of the cluster. This allows your web applications
to take advantage of load-balancing, name-based virtual hosting, path-based routing and
TLS termination using the same declarative approach as other Kubernetes resources.
When combined with a cert-manager issuer (see above) this provides an almost frictionless way
to secure your web services.

It is possible to install multiple Ingress Controllers and select the preferred one for a
particular Ingress resource using
[Ingress Classes](https://kubernetes.io/docs/concepts/services-networking/ingress/#ingress-class).

This chart supports two ingress controllers:

- **[Traefik](https://traefik.io/traefik/)** — the default when `ingress.enabled=true`
- **[Nginx Ingress Controller](https://kubernetes.github.io/ingress-nginx/)** — Now deprecated and scheduled for removal

Both are disabled by default. To enable **Traefik**, use:

```yaml
ingress:
  enabled: true
```

To enable **Nginx** instead of Traefik, use:

```yaml
ingress:
  enabled: true
  nginx:
    enabled: true
  traefik:
    enabled: false
```

> **Note:** Nginx and Traefik are mutually exclusive. Enabling both simultaneously will cause the
> Helm chart to fail with an explicit error, unless `ingress.allowNginxAndTraefik` is `true`.
> That is only intended for migrating from Nginx to Traefik.
> The release values must stop the two controllers from conflicting.

To customise the chart version or release values for either controller, use the nested
`chart` and `release` keys. For example, to pin a specific Traefik version and set a
`LoadBalancer` source IP:

```yaml
ingress:
  enabled: true
  nginx:
    enabled: false
  traefik:
    enabled: true
    chart:
      version: v39.0.5
    release:
      values:
        service:
          spec:
            loadBalancerIP: "1.2.3.4"
```

## Metrics server

In order to use features like `kubectl top` to observe resource usage, and also to use
[Horizontal Pod Autoscalers](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/),
the [metrics server](https://github.com/kubernetes-sigs/metrics-server) must be installed.

This chart is able to install the metrics server, and it is enabled by default. To disable
it, use the following Helm values:

```yaml
metricsServer:
  enabled: false
```

## Monitoring and logging

This chart is able to deploy a monitoring and logging stack using
[Prometheus](https://prometheus.io/), [Grafana](https://grafana.com/) and
[Loki](https://github.com/grafana/loki).

The monitoring stack is installed using the
[kube-prometheus-stack chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack),
which makes sure many useful exporters are installed and dashboards available for them.
It also configures alerts for the cluster, _but does not configure any alert sinks by default_.

Loki is installed using the
[loki-stack](https://github.com/grafana/helm-charts/tree/main/charts/loki-stack) chart,
that also installs and configures [promtail](https://grafana.com/docs/loki/latest/clients/promtail/)
to ship logs to Loki. A simple dashboard is installed into the Grafana provided by
`kube-prometheus-stack` to make the logs available for browsing.

The monitoring stack is not enabled by default. To enable it, use the following Helm values:

```yaml
monitoring:
  enabled: true
```

By default, Grafana is only available from within the cluster and must be accessed using
[port forwarding](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/):

```sh
kubectl -n monitoring-system port-forward svc/kube-prometheus-stack-grafana 3000:80
```

## Intel Device Plugin

Deploys in the Intel Device Plugin operator for managing Intel devices,
alongside GPU plugin CRDs for the operator to add Intel GPU resources to nodes.
[Upstream GPU options](https://github.com/intel/helm-charts/tree/main/charts/gpu-device-plugin#configuration)
can be modified by overriding the defaults in `intelDevicePlugin.gpuPlugin.release.values`.
Prometheus exporters and service monitors are also provided by Intel XPU Manager, which is
managed by FluxCD resources on the CAPI management cluster. Note that if XPU monitoring is enabled,
a Flux controller must be installed on the management cluster. See the upstream
[installation docs.](https://fluxcd.io/flux/installation/)

## AMD GPU Operator

Deploys the AMD GPU Operator for managing AMD GPU allocation for pods. Assumes that it is detecting in-box
drivers, such as those
[installed by the Kubernetes image builder](https://github.com/kubernetes-sigs/image-builder/blob/main/images/capi/ansible/roles/gpu/tasks/amd.yml).
To configure to build and use out-of-tree drivers, the `.Values.amdGPUOperator.release.values.deviceConfig`
override will need to be reconfigured in line with the
[upstream docs,](https://instinct.docs.amd.com/projects/gpu-operator/en/latest/installation/kubernetes-helm.html#install-out-of-tree-amd-gpu-drivers-with-operator)
as well as set `.Values.amdGPUOperator.release.values.kmm.enable` and
`.Values.amdGPUOperator.release.values.kmm.watch` to `true`.

### VGPU support

If using VM worker nodes, the
[overrides given in the upstream docs](https://instinct.docs.amd.com/projects/gpu-operator/en/latest/usage.html#typical-deployment-scenarios)
to select virtual-function devices don't work with the `capi-addon-provider` due to `null` values being
treated as their upstream defaults. Instead set `.Values.amdGPUOperator.vgpuSelector.enabled: true`, which works around this issue by deploying a
`NodeFeatureRule` to set `feature.node.kubernetes.io/amd-gpu: "false"` if VGPUs are detected and explicitly
sets `deviceConfig.spec.selector` to look for this `false` value.

## Custom addons

This chart is able to manage the deployment of custom addons.

For example, to manage the deployment of a custom Helm chart:

```yaml
custom:
  # This is the name of the Helm release
  my-custom-helm-release:
    kind: HelmRelease
    spec:
      # The namespace for the release
      namespace: my-namespace
      # The chart to use
      chart:
        repo: https://my-project/charts
        name: my-chart
        version: 1.5.0
      # The values to use for the release
      values:
        name1: value1
        name2:
          complex:
            nested:
              - value
```

It is also possible to manage the deployment of arbitrary manifests to the cluster. The manifests
are managed by creating a Helm chart and release using them, and the Helm release manages the
lifecycle of the resulting resources. To specify custom manifests to install:

```yaml
custom:
  # The name of the Helm release that will contain the resources
  my-custom-manifests:
    kind: Manifests
    spec:
      # The namespace for the Helm release that will contain the resources
      # For namespace-scoped resources, this is the namespace that the resources will be created
      # in (unless overridden in the manifest itself)
      namespace: my-namespace
      manifests:
        secret.yaml: |-
          apiVersion: v1
          kind: Secret
          metadata:
            name: my-secret
          stringData:
            secret-file: "secret-data"
```
