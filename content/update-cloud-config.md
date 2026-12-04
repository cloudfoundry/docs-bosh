# Updating Cloud Config

The [cloud config](terminology.md#cloud-config) is a YAML file that defines IaaS specific configuration used by all deployments. It allows to separate IaaS specific configuration into its own file and keep deployment manifests IaaS agnostic.

Here is an example cloud config used with the [Docker CPI](docker-cpi.md):

```yaml
---
azs:
- name: z1
- name: z2
- name: z3

vm_types:
- name: default

disk_types:
- name: default
  disk_size: 1024

networks:
- name: default
  type: manual
  subnets:
  - azs: [z1, z2, z3]
    range: 10.245.0.0/16
    dns: [127.0.0.11]
    reserved: [10.245.0.2-10.245.0.10]
    gateway: 10.245.0.1
    static: [10.245.0.34]
    cloud_properties:
      name: ((network))

compilation:
  workers: 5
  az: z1
  reuse_compilation_vms: true
  vm_type: default
  network: default
```

(Taken from <https://github.com/cloudfoundry/bosh-deployment/blob/main/docker/cloud-config.yml>)

Without going into much detail, above cloud config defines three [availability zones](terminology.md#az), one `default` [VM type](terminology.md#vm-type) and one `default` [disk types](terminology.md#disk-type) and a `default` [network](networks.md). All of these definitions will be referenced by the deployment manifest.

See [cloud config schema](cloud-config.md) for detailed breakdown.

To configure Director with above cloud config use [`bosh update-cloud-config` command](cli-v2.md#update-cloud-config):

```shell
bosh -e my-env update-cloud-config cloud-config.yml -v network=bosh-net
```
