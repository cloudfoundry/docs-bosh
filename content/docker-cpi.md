This topic describes cloud properties for different resources created by the [Docker CPI](https://bosh.io/releases/github.com/cloudfoundry/bosh-docker-cpi-release). The Docker CPI uses containers to represent VMs and Docker volumes to represent disks. It works with OCI container stemcells: [`bosh-oci-container-ubuntu-resolute`](https://bosh.io/stemcells/bosh-oci-container-ubuntu-resolute) for Ubuntu Resolute. Noble and earlier stemcell lines publish the same kind of stemcell under their original name, e.g. [`bosh-warden-boshlite-ubuntu-noble`](https://bosh.io/stemcells/bosh-warden-boshlite-ubuntu-noble). It is typically used to run a Director locally or in CI. See the [Quick Start](quick-start.md) to create a Director on Docker.

## AZs {: #azs }

Currently the CPI does not support any cloud properties for AZs.

Example:

```yaml
azs:
- name: z1
```

---
## Networks {: #networks }

Each BOSH network is backed by a Docker network. The CPI creates the Docker network if it does not already exist.

Schema for `cloud_properties` section used by network subnet:

* **name** [String, optional]: Name of the Docker network. Required for dynamic networks. Defaults to the subnet range for manual networks. Example: `bosh-net`.
* **driver** [String, optional]: Docker network driver used when creating the network. Default: `bridge`.
* **enable_ipv6** [Boolean, optional]: Enables IPv6 on the Docker network. Always enabled for manual networks with IPv6 addresses. Default: `false`.

Example of a manual network:

```yaml
networks:
- name: default
  type: manual
  subnets:
  - range: 10.245.0.0/16
    gateway: 10.245.0.1
    dns: [127.0.0.11]
    reserved: [10.245.0.2-10.245.0.10]
    static: [10.245.0.34]
    cloud_properties:
      name: bosh-net
```

!!! note
    `127.0.0.11` is Docker's embedded DNS resolver, which forwards to the Docker host's own resolvers.

Example of a dynamic network:

```yaml
networks:
- name: default
  type: dynamic
  cloud_properties:
    name: bosh-dynamic-net
```

The CPI does not support vip networks.

---
## VM Types / VM Extensions {: #resource-pools }

Schema for `cloud_properties` section:

* **ports** [Array, optional]: Ports to expose on the container, in `PORT/PROTOCOL` form. Example: `["22/tcp", "8443/tcp"]`.
* **force_start_with_systemd** [Boolean, optional]: Start the container with `/sbin/init` as its entry point, regardless of the CPI's `start_containers_with_systemd` setting. Default: `false`.
* **force_start_without_systemd** [Boolean, optional]: Start the container without systemd, regardless of the CPI's `start_containers_with_systemd` setting. Default: `false`.
* **force_lxcfs_enabled** [Boolean, optional]: Enable LXCFS for the container, regardless of the CPI's `enable_lxcfs_support` setting. Default: `false`.
* **force_lxcfs_disabled** [Boolean, optional]: Disable LXCFS for the container, regardless of the CPI's `enable_lxcfs_support` setting. Default: `false`.

Any [Docker `HostConfig`](https://docs.docker.com/reference/api/engine/version/v1.44/#tag/Container/operation/ContainerCreate) field can also be set, for example `privileged`, `memory`, or `mounts`.

Example:

```yaml
vm_extensions:
- name: ssh-access
  cloud_properties:
    ports:
    - 22/tcp
```

---
## Disk Types {: #disk-pools }

Currently the CPI does not support any cloud properties for disks.

Example of 10GB disk:

```yaml
disk_types:
- name: default
  disk_size: 10_240
```

---
## Global Configuration {: #global }

The CPI talks to a single Docker daemon, over a unix socket or over TCP with mutual TLS.

Example of a CPI configuration:

```yaml
properties:
  docker_cpi:
    docker:
      host: unix:///docker/docker.sock
    start_containers_with_systemd: true
    agent:
      mbus: nats://nats:((nats_password))@10.245.0.10:4222
      blobstore:
        provider: dav
        options:
          endpoint: http://10.245.0.10:25250
          user: agent
          password: ((blobstore_agent_password))
```

* **docker.host** [String, required]: Docker daemon address, either `unix://` or `tcp://`.
* **docker.tls** [Certificate, optional]: Mutual TLS client certificate for the Docker daemon. Required for `tcp://` hosts.
* **docker.api_version** [String, optional]: Docker API version. Default: `1.44`.
* **start_containers_with_systemd** [Boolean, optional]: Start containers with `/sbin/init` as their entry point. Required for Noble and later stemcells. Default: `false`.
* **mount_cgroupfs** [Boolean, optional]: Bind-mount the host's `/sys/fs/cgroup` into systemd containers. Required on cgroups v2 hosts; set to `false` on cgroups v1 hosts to avoid `runc delete` failures. Default: `true`.
* **enable_lxcfs_support** [Boolean, optional]: Enable LXCFS for containers. Default: `false`.

See the [job spec](https://github.com/cloudfoundry/bosh-docker-cpi-release/blob/main/jobs/docker_cpi/spec) for all properties.

---
## Example Cloud Config {: #cloud-config }

See [bosh-deployment](https://github.com/cloudfoundry/bosh-deployment/blob/main/docker/cloud-config.yml).

---
## Running a Director in a container {: #docker-cpi-image }

The BOSH team publishes the [`ghcr.io/cloudfoundry/bosh/docker-cpi`](https://ghcr.io/cloudfoundry/bosh/docker-cpi) image. It contains Docker, the bosh and credhub CLIs, and the releases needed to create a Director, so a Director can be started inside a CI task without downloading anything:

```shell
source start-bosh
source /tmp/local-bosh/director/bosh-env

bosh upload-stemcell stemcell.tgz
bosh -d my-dep deploy manifest.yml
```

See the image's [README](https://github.com/cloudfoundry/bosh/blob/main/ci/dockerfiles/docker-cpi/README.md) for details, and [bosh-package-nginx-release](https://github.com/cloudfoundry/bosh-package-nginx-release/blob/main/ci/tasks/test.sh) for an example task.

---
## Notes {: #notes }

* On macOS, Docker networks live inside a Linux VM and are not reachable from the host. bosh-deployment's `docker/create-env` starts a SOCKS5 proxy container on the Director's network and sets `BOSH_ALL_PROXY` in `bosh-env`, so the `bosh` CLI (including `bosh ssh`) reaches the Director and deployed VMs through it.
* Containers can be inspected with the regular `docker` CLI, e.g. `docker ps` and `docker exec`.
