The easiest way to get started with BOSH is by running a Director on your local workstation with [Docker](https://www.docker.com/), using the [Docker CPI](docker-cpi.md). If you are interested in bringing up a director in another environment, like [Google Cloud Platform](https://cloud.google.com/), choose your IaaS from the navigation for more detailed instructions.


## Prerequisites

Before trying to deploy the Director, make sure you have satisfied the following requirements:

1. For best performance, ensure you have at least 8GB RAM and 50GB of free disk space.

1. Install the [`bosh` CLI](cli-v2-install.md) and its [additional dependencies](cli-v2-install.md#additional-dependencies).

1. Install Docker. On Linux, use [Docker Engine](https://docs.docker.com/engine/install/). On macOS, use [Docker Desktop](https://docs.docker.com/desktop/) or [Colima](https://github.com/abiosoft/colima).


## Install

First, create a workspace for our `docker` environment. This directory will keep some state and configuration files that we will need.

```shell
mkdir -p ~/bosh-env/docker
cd ~/bosh-env/docker
```

Next, we'll use [bosh-deployment](https://github.com/cloudfoundry/bosh-deployment), the recommended installation method, to bootstrap our director.

```shell
git clone https://github.com/cloudfoundry/bosh-deployment.git
```

Now, we can run the [`docker/create-env`](https://github.com/cloudfoundry/bosh-deployment/blob/main/docker/create-env) script to create our test director and configure the environment with some defaults.

```shell
./bosh-deployment/docker/create-env
```

During the bootstrap process, you will see a few stages:

 * Preflight - checks that the `bosh` and `docker` CLIs are installed and the Docker daemon is running. On macOS, where Docker networks are not reachable from the host, it also starts a small SOCKS5 proxy container so the `bosh` CLI can reach the Director.
 * Creating the Director - dependencies are downloaded, the container is created, and BOSH is installed, configured, and started.
 * Writing `bosh-env` - a settings file is generated so you can easily connect to the environment later. On macOS it also sets `BOSH_ALL_PROXY` to use the proxy.
 * Updating the cloud config, uploading a stemcell, and updating the runtime config - default settings are applied to the Director so you can easily deploy software later.

Run `./bosh-deployment/docker/create-env --help` to see the available options, e.g. `--resolute` to use the Ubuntu Resolute stemcell.

After a few moments, BOSH should be started. To verify, first load your connection settings, and then run your first `bosh` command where you should see similar output.

```shell
source bosh-env
bosh env
```

Should result in:

```text
Using environment '10.245.0.10' as client 'admin'

Name      bosh-docker
UUID      7ce65259-471a-424b-88cb-9d3cee85db2c
Version   283.1.8 (00000000)
CPI       docker_cpi
User      admin
```

Congratulations - BOSH is running! Now you're ready to [deploy](#deploy)

!!! help "Troubleshooting"
    If you run into any trouble, re-run the script with `--recreate`, or see the [Docker CPI](docker-cpi.md#notes) notes.


## Deploy

The cloud config and stemcell are already uploaded, so you can deploy right away. Run through quick steps below or follow [deploy workflow](basic-workflow.md) that goes through the same steps but with more explanation.

1. Deploy example deployment

    ```shell
    bosh -d zookeeper deploy <(curl -sL https://raw.githubusercontent.com/cppforlife/zookeeper-release/master/manifests/zookeeper.yml) \
      -o <(echo '[{type: replace, path: /stemcells/alias=default/os, value: ubuntu-noble}]')
    ```

    If you created the director with `--resolute`, use `ubuntu-resolute` instead of `ubuntu-noble`.

1. Run Zookeeper smoke tests

    ```shell
    bosh -d zookeeper run-errand smoke-tests
    ```

## Clean up

First delete the example deployment, then delete the test director by running the same script with `--destroy`. Deleting the director does not delete its deployments, so their containers would otherwise keep running.

```shell
bosh -d zookeeper delete-deployment
./bosh-deployment/docker/create-env --destroy
```
