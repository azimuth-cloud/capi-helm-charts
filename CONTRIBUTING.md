# Contributing

We welcome contributions and suggestions for improvements to these Helm charts.
Please check for relevant issues and PRs before opening a new one of your own.

## Making a contribution

### Helm template snapshots

The CI in this repository uses the Helm [unittest](https://github.com/helm-unittest/helm-unittest)
plugin's snapshotting functionality to check PRs for changes to the templated manifests.
Therefore, if your PR makes changes to the manifest templates or values, you will need to update
the saved snapshots to allow your changes to pass the automated tests. The easiest way to do this
is to run the helm unittest command inside a docker container from the repo root.

```
helm dependency update charts/openstack-cluster
docker run -i --rm -v $(pwd):/apps helmunittest/helm-unittest charts/openstack-cluster -u
```

where the `-u` option is used to update the existing snapshots. If you receive
permissions errors when trying to update snapshots, ensure that you are using
the latest version of the `helmunittest/helm-unittest` image.

### Janitor in CI and local development

CI and `scripts/hacking-setup.sh` install the [Go Janitor](https://github.com/azimuth-cloud/capi-janitor-openstack-go) version pinned in [dependencies.json](dependencies.json).
The nightly dependency workflow checks that the chart is available on Quay before proposing an update.
If your development cluster runs the Python Janitor, follow the [Janitor upgrade guidance](https://github.com/azimuth-cloud/capi-janitor-openstack-go/blob/v0.1.1/docs/releasing.md) before running local setup.

The `latest` CI job creates a LoadBalancer Service and a Pod with a 1 GiB Cinder volume in a disposable workload cluster.
It records the load balancer, floating IP and volume IDs, deletes the cluster, then checks that OpenStack returns HTTP 404 for each ID.
If the job fails, use the IDs in the `janitor-cleanup-latest` artifact and the controller logs to investigate.

To run the cleanup script's tests locally without cloud access:

```sh
python3 -m unittest discover -s scripts/tests -p 'test_janitor_cleanup.py' -v
```
