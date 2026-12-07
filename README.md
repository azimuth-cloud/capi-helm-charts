# capi-helm-charts
![Test](https://github.com/azimuth-cloud/capi-helm-charts/actions/workflows/main.yaml/badge.svg?branch=main)
![Publish](https://github.com/azimuth-cloud/capi-helm-charts/actions/workflows/publish-charts.yaml/badge.svg)

This repository contains [Helm charts](https://helm.sh/) for deploying [Kubernetes](https://kubernetes.io/)
clusters using [Cluster API](https://cluster-api.sigs.k8s.io/).

Install the `openstack-cluster` chart on the **management cluster** where Cluster API and its OpenStack provider are running.
It creates the Cluster API resources there and includes `cluster-addons` by default.
The [Cluster API addon provider](https://github.com/azimuth-cloud/cluster-api-addon-provider) reads the addon resources on the management cluster and installs the addons on the **workload cluster**.

To list published versions:

```sh
helm repo add capi https://azimuth-cloud.github.io/capi-helm-charts
helm repo update capi
helm search repo capi/openstack-cluster --versions
```

Choose a version from the list and pass it to Helm with `--version` when you install or upgrade the chart.
Follow the [OpenStack chart prerequisites](./charts/openstack-cluster/README.md#prerequisites) to prepare credentials and images for your cloud.

## Charts

| Chart | Description |
| --- | --- |
| [cluster-addons](./charts/cluster-addons) | Deploys addons into a Kubernetes cluster, e.g. CNI. |
| [etcd-defrag](./charts/etcd-defrag/) | Installs a `CronJob` for running [etcd defragmentation](https://etcd.io/docs/v3.5/op-guide/maintenance/#defragmentation). |
| [openstack-cluster](./charts/openstack-cluster) | Deploys a Kubernetes cluster on an OpenStack cloud. |
