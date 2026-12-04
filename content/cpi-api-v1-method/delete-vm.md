# delete_vm

Deletes the VM.

This method will be called while the VM still has persistent disks attached. It's important to make sure that IaaS behaves appropriately in this case and properly disassociates persistent disks from the VM.

To avoid losing track of VMs, make sure to raise an error if VM deletion is not absolutely certain.

## Arguments

- **vm_cid** [String]: Cloud ID of the VM to delete; returned from `create_vm`.

## Result

No return value

## Examples

### Implementations

- [cloudfoundry/bosh-docker-cpi-release](https://github.com/cloudfoundry/bosh-docker-cpi-release/blob/main/src/bosh-docker-cpi/cpi/delete_vm.go)

## Related

- [create_vm](../cpi-api-v2-method/create-vm.md)
