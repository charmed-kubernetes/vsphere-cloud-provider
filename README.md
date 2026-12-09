# vsphere-cloud-provider

## Description

This subordinate charm manages the cloud-provider and vsphere-csi-driver components in vSphere.

## Requirements
* vSphere infrastructure must support version 15+ VMs (tested on version 17)
   * See [vmware compatibility docs](https://docs.vmware.com/en/VMware-vSphere/6.7/com.vmware.vsphere.vm_admin.doc/GUID-789C3913-1053-4850-A0F0-E29C3D32B6DA.html)

### Component compatibility

When `provider-release` and `storage-release` are unset, the charm deploys CPI
`v1.36` and CSI `v3.8.0`, targeting Charmed Kubernetes 1.36. CPI is
[supported only on the matching Kubernetes minor](https://github.com/kubernetes/cloud-provider-vsphere/blob/v1.36.0/README.md#compatibility-with-kubernetes).
CSI `v3.8.0` [supports Kubernetes 1.34 through 1.36](https://github.com/kubernetes-sigs/vsphere-csi-driver/releases/tag/v3.8.0)
but is not yet listed in the
[vendor compatibility matrix](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/container-storage-plugin/3-0/getting-started-with-vmware-vsphere-container-storage-plug-in-3-0/vsphere-container-storage-plug-in-concepts/compatibility-matrix-for-vsphere-container-storage-plug-in.html).
Pin both options before upgrading the charm on an older Kubernetes cluster.

## Usage

The charm requires vSphere credentials and connection information, which
can be provided either directly, via config, or via the `vsphere-integration`
relation to the [vSphere Integrator charm](https://charmhub.io/vsphere-integrator).

## Deployment

### Quickstart
The vSphere Cloud Provider subordinate charm can be deployed alongside Charmed Kubernetes using the overlay provided in the [Charmed Kubernetes bundle repository](https://github.com/charmed-kubernetes/bundle/blob/main/overlays/vsphere-overlay.yaml):
```bash
juju deploy charmed-kubernetes --overlay vsphere-overlay.yaml
```

### The full process

```bash
juju deploy charmed-kubernetes
juju deploy vsphere-integrator --trust
juju deploy vsphere-cloud-provider

juju relate vsphere-cloud-provider:certificates            easyrsa
juju relate vsphere-cloud-provider:kube-control            kubernetes-control-plane
juju relate vsphere-cloud-provider:external-cloud-provider kubernetes-control-plane
juju relate vsphere-cloud-provider                         vsphere-integrator

##  wait for the vsphere controller daemonset to be running
kubectl describe nodes |egrep "Taints:|Name:|Provider"
```

### Details

* Requires a `charmed-kubernetes` deployment on a vsphere cloud launched by juju with the `allow-privileged` flag enabled.
* Deploy the `vsphere-integrator` charm into the model with `--trust` to use juju provided vsphere credentials.
* Deploy the `vsphere-cloud-provider` charm and relate to the integrator and charmed-kubernetes components.
* Once the model is active/idle, the cloud-provider charm will have successfully deployed the vsphere controller in the kube-system
  namespace
* Taint the existing nodes so the controller will apply the correct provider id to those nodes. 
* Confirm the `ProviderID` is set on each node

## Contributing

Please see the [Juju SDK docs](https://juju.is/docs/sdk) for guidelines
on enhancements to this charm following best practice guidelines, and
[CONTRIBUTING.md](https://github.com/canonical/vsphere-cloud-provider/blob/main/CONTRIBUTING.md)
for developer guidance.
