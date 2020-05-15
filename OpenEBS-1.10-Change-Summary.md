## Change Summary

OpenEBS v1.9 includes several enhancements and bug fixes to the underlying cStor, Jiva and Local PV data engines. The improvements to the cStor backup and restore can help with a significant reduction in storage capacity consumption and also in enabling faster CI/CD pipelines. Some long-requested features like support for bulk volume upgrades and ARM containers for all OpenEBS containers are also included in this release. 

For a detailed change summary, please refer to [Release 1.10 Change Summary](https://github.com/openebs/openebs/wiki/Change-Summary-v1.10). 

Special thanks to our first-time contributor @stevefan1999-personal in this release and also many thanks to  @jemershaw, @lfillmore, @pkavajin, @SVronskiy, @zzzuzik, @davidkarlsen for reporting issues and testing the fixes. 

Here are some of the key highlights in this release:

### Key Improvements:

- Added support for cloning a cStor volume into a different namespace. (#2844) (@SVronskiy, @mynktl)
- Added support to upgrade multiple volumes using a single command. (#2701) (@zzzuzik, @shubham14bajpai)
- Added support for reserving block devices that can be used by Local PV (#2916) (@briankmatheson, @akhilerm, @kmova)
- Added support to migrate Jiva related Kubernetes objects from PVC namespace to OpenEBS. After migration, the administrator can tighten RBAC policies for OpenEBS Service Account. (#2968)(@shubham14bajpai)
- Added support for taking out faulty Jiva replica without causing a restart to other healthy replicas. (#2967) (@shubham14bajpai)

### Key Bug Fixes:

- Fixes an issue where scheduled remote backups result in consuming extra capacity on the local storage pools. Support for re-claiming the capacity on the cStor Pools, by deleting the snapshots that have been successfully backed up to a remote location. (#2957) (@mynktl)
- Fixes an issue where some of the OpenEBS containers were using an older unsupported alpine image for base docker image. (#2991) (@mynktl, @prateekpandey14, @shubham14bajpai)
- Fixes an issue where the Backup of cStor volumes with 50G or higher capacity to MinIO or AWS can fail. (#2973) (@mynktl)
- Fixes an issue where Jiva replica can fail to initialize due to partially written metadata file, caused by node/pod restart. (#2950) (@payes, @utkarshmani1997)
- Fixes an issue where labels added to BlockDevices were not retained for NDM pod is restarted. (openebs/node-disk-manager#394) (@shovanmaity)
- Fixes an issue where Jiva cleanup jobs were not scheduled due to nodes being tainted. (#2912) (@pkavajin, @haijeploeg, @shubham14bajpai)
- Fixes a panic in Local PV provisioner, while processing a PV delete request with a hostname that is no longer present in the cluster. (#2993) (@lfillmore, @kmova)
- Fixes an issue where volumeBindingMode: WaitForFirstConsumer will make provisioning fail for cStor. (#2862)(@davidkarlsen, @mittachaitu)

### Alpha Features
Active development is underway on the following alpha features:
- [MayaStor](https://github.com/openebs/MayaStor)
- [ZFS Local PV](https://github.com/openebs/zfs-localpv/)
- CStor v1 schema and the stable operators are under active development at  [API](https://github.com/openebs/api) and [cstor-operators](https://github.com/openebs/cstor-operators)
- CSI Driver for [cStor](https://github.com/openebs/cstor-csi) and [Jiva](https://github.com/openebs/jiva-csi/pulls)
- ARM builds tracked under #1295

Some notable changes are:
- Support for generating automated ARM images cStor, Local PV provisioner and control plane components. (@akhilerm, @shubham14bajpai, @kmova)
- Support for generating ppc64le images for Local PV provisioner and Jiva components. (@pensu)
- Support for automated e2e testing for ZFS Local PV and fixing issues reported by the alpha users. (@w3aman, @pawanpraka1,@stevefan1999-personal, @jemershaw)


## Major Limitations and Notes

For a more comprehensive list of [open issues](https://github.com/openebs/openebs/labels/release-note%2Fopen) uncovered through e2e and community testing, please refer to open issues. If you are using the cStor Storage Engine, please review the following before upgrading to this release.

- The recommended approach for deploying cStor Pools is to specify the list of block devices to be used in the StoragePoolClaim (SPC). The automatic selection of block devices has very limited support. Automatic provisioning of cStor pools with block devices of different capacities is not recommended.
- When using cStor Pools, make sure that raw block devices are available on the nodes. If the block devices are formatted with a filesystem, partitioned, or mounted, then cStor Pool will not be created on the block device. In the current release, there are [manual steps](https://docs.openebs.io/docs/next/troubleshooting.html#cstor-pool-pod-not-running) that could be followed to clear the filesystem or use partitions for creating cStor Pools, please reach out to the community at https://slack.openebs.io.
- If you are using cStor pools with ephemeral devices, starting with 1.2 - upon node restart, cStor Pool will not be automatically re-created on the new devices. This check has been put to make sure that nodes are not accidentally restarted with new disks. The steps to recover from such a situation are provided [here](https://github.com/openebs/maya/pull/1401#issue-308355304), which involve changing the status of the corresponding CSP to `Init`.
- Capacity over-provisioning is enabled by default on the cStor pools. If you don’t have alerts set up for monitoring the usage of the cStor pools, the pools can be fully utilized and the volumes can get into a read-only state. To avoid this, set up resource quotas as described in https://github.com/openebs/openebs/issues/2855.
- The new version of cStor Schema is being worked on to address the user feedback in terms of ease of use for cStor provisioning as well as to make it easier to perform Day 2 Operations on cStor Pools using GitOps. Note that existing StoragePoolClaim pools will continue to function as-is. Along with stabilizing the new schema, we have also started working on migration features - which will easily migrate the clusters to the new schema in the upcoming releases. Once the proposed changes are complete, seamless migration from older CRs to new will be supported. To track the progress of the proposed changes, please refer to this [design proposal](https://github.com/openebs/openebs/blob/master/contribute/design/1.x/cstor-operator/). Note: We recommend users to try out the new schema on greenfield clusters to provide feedback. Get started with these (instructions)[https://blog.mayadata.io/openebs/cstor-pool-operations-via-cspc-in-openebs].

## Getting Started

### Prerequisite to install

- Kubernetes 1.14+ is installed
- Make sure that you run the below installation steps with the cluster-admin context. The installation will involve creating a new Service Account and assigning it to OpenEBS components.
- Make sure [iSCSI Initiator](https://docs.openebs.io/docs/next/prerequisites.html) is installed on the Kubernetes nodes.
- Node-Disk-Manager (NDM) helps in discovering the devices attached to Kubernetes nodes, which can be used to create storage pools. If you like to exclude some of the disks from getting discovered, update the filters in [NDM Config Map](https://docs.openebs.io/docs/next/ugndm.html) to exclude paths before installing OpenEBS.
- NDM runs as a privileged pod since it needs to access the device information. Please make the necessary changes to grant access to run in privileged mode. For example, when running in RHEL/CentOS, you may need to set the security context appropriately. Refer [Configuring OpenEBS with selinux=on](https://blog.openebs.io/configuring-openebs-to-run-with-security-enhanced-linux-1e5a90a91da2)

### Install using kubectl

```
kubectl apply -f https://openebs.github.io/charts/openebs-operator-1.10.0.yaml
```

### Install using helm stable charts

```
helm repo update
helm install --namespace openebs --name openebs stable/openebs --version 1.10.0
```

For more details refer to the documentation at https://docs.openebs.io/

## Upgrade

Upgrade to 1.10 is supported only from 1.0 or higher and follows a similar process like earlier releases. The detailed steps are provided [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades).
- Upgrade OpenEBS Control Plane components.
- Upgrade Jiva PVs to 1.10, either one at a time or multiple volumes. 
- Upgrade CStor Pools to 1.10 and its associated Volumes, either one at a time or multiple volumes. 

For upgrading from releases prior to 1.0, please refer to the respective release upgrade [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades).

## Support

If you are having issues in setting up or upgrade, you can contact us via:

- [OpenEBS on CNCF Slack community](https://slack.cncf.io)
  - Already signed up? Head to our discussions at [#openebs](https://cloud-native.slack.com/messages/openebs/)
- [OpenEBS on Kubernetes Slack community](https://slack.k8s.io)
  - Already signed up? Head to our discussions at [#openebs](https://kubernetes.slack.com/messages/openebs/)
- Raise an [issue](https://github.com/openebs/openebs/issues/new)

