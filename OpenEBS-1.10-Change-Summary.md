## Release Summary

The theme for OpenEBS v1.10 has been about polishing the new OpenEBS Storage engines Mayastor, ZFS Local PV, and preparing them for Beta. This release also includes several supportability enhancements and fixes for the existing engines. 

For a detailed change summary, please refer to [Release 1.10 Change Summary](https://github.com/openebs/openebs/wiki/Change-Summary-v1.10). 

Here are some of the key highlights in this release:

### New capabilities:

- The first release of OpenEBS Mayastor developed using NVMe based architecture, targeted at addressing performance limitations reported on Jiva and cStor is ready for alpha testing. For detailed instructions on how to get started with Mayastor please refer to this [Quickstart guide](https://github.com/openebs/Mayastor/blob/master/doc/quick.md).
- Enhancements to OpenEBS ZFS Local PV that includes resolving issues found during scale testing, fully functional CSI driver, and sample Grafana Dashboard for monitoring metrics on ZFS Volumes and Pools. For detailed instructions on how to get started with ZFS Local PV please refer to the [Quick start guide](https://github.com/openebs/zfs-localpv).

### Key Improvements:

- Added support for cloning a cStor volume into a different namespace using remote Backup.  (https://github.com/openebs/velero-plugin/pull/72) ( @SVronskiy, @mynktl )
- Added support to enable/disable the installations of CRDs from within the OpenEBS containers. (https://github.com/helm/charts/pull/22410) ( @surajssd, @akhilerm, @kmova )
- Optimizing the Helm values for air-gapped environments. (https://github.com/helm/charts/pull/22372) ( @obeyler )
- Add support for specifying custom node labels in StorageClass allowedTopologies. Supported by ZFS Local PV. (https://github.com/openebs/zfs-localpv/issues/47) ( @freym, @pawanpraka1 )


### Key Bug Fixes:

- Fixes an issue BlockDevice objects where getting created for transient devices. (https://github.com/openebs/openebs/issues/3020) ( @Icedroid, @akhilerm )
- Fixes an issue where the deletion of a failed Backup would cause a Panic to the Velero Plugin. (https://github.com/openebs/velero-plugin/issues/78) ( @cortopy, @mynktl )
- Fixes an issue with ZFS Local PV driver registration on microk8s snap. (https://github.com/openebs/zfs-localpv/issues/113) ( @chornlgscout, @pawanpraka1 )
- Fixes an issue with pod creation problems due to slow mounting/attaching. (https://github.com/openebs/zfs-localpv/issues/79) ( @spencergilbert, @pawanpraka1 )
 
### Shout outs!

_MANY THANKS_ for everyone helping OpenEBS Community Slack going and very special thanks to the following people who joined us on GitHub for this release:
- As **first-time** contributions: @AntonioCarlini, @blaisedias, @chriswldenyer, @cjones1024, @filippobosi, @gahag, @GlennBullingham, @jamie-0, @jonathan-teh, @paulyoong, @tiagolobocastro, @tjoshum, @yannis218
- As **users** finding issues and testing the fixes:  @chornlgscout, @cortopy, @freym, @Icedroid, @ppodolsky, @spencergilbert, @surajssd @erbiao3k, @sgielen, @vishal-biyani, @willzhang, @xUnholy
- As **contributors** to code, tests, and docs: @akhilerm, @gila, @gprasath, @IsAmrish, @jkryl, @kmova, @ksatchit, @mittachaitu, @muratkars, @mynktl, @obeyler, @nsathyaseelan, @pawanpraka1, @payes, @prateekpandey14, @ranjithwingrider, @slalwani97, @somesh2905, @sonasingh46, @utkarshmani1997, @vishnuitta, @w3aman

### Show your Support

You can help OpenEBS in its journey towards becoming a CNCF Incubation project by sharing your OpenEBS story and joining the league of [OpenEBS Adopters](https://github.com/openebs/openebs/issues/2719).

Thank you @aretakisv @alexjmbarton for adding your OpenEBS usage story to [ADOPTERS.md](https://github.com/openebs/openebs/blob/master/ADOPTERS.md)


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

## Major Limitations and Notes

For a more comprehensive list of [open issues](https://github.com/openebs/openebs/labels/release-note%2Fopen) uncovered through e2e and community testing, please refer to open issues. If you are using the cStor Storage Engine, please review the following before upgrading to this release.

- The recommended approach for deploying cStor Pools is to specify the list of block devices to be used in the StoragePoolClaim (SPC). The automatic selection of block devices has very limited support. Automatic provisioning of cStor pools with block devices of different capacities is not recommended.
- When using cStor Pools, make sure that raw block devices are available on the nodes. If the block devices are formatted with a filesystem, partitioned, or mounted, then cStor Pool will not be created on the block device. In the current release, there are [manual steps](https://docs.openebs.io/docs/next/troubleshooting.html#cstor-pool-pod-not-running) that could be followed to clear the filesystem or use partitions for creating cStor Pools, please reach out to the community at https://slack.openebs.io.
- If you are using cStor pools with ephemeral devices, starting with 1.2 - upon node restart, cStor Pool will not be automatically re-created on the new devices. This check has been put to make sure that nodes are not accidentally restarted with new disks. The steps to recover from such a situation are provided [here](https://github.com/openebs/maya/pull/1401#issue-308355304), which involve changing the status of the corresponding CSP to `Init`.
- Capacity over-provisioning is enabled by default on the cStor pools. If you don’t have alerts set up for monitoring the usage of the cStor pools, the pools can be fully utilized and the volumes can get into a read-only state. To avoid this, set up resource quotas as described in https://github.com/openebs/openebs/issues/2855.
- The new version of cStor Schema is being worked on to address the user feedback in terms of ease of use for cStor provisioning as well as to make it easier to perform Day 2 Operations on cStor Pools using GitOps. Note that existing StoragePoolClaim pools will continue to function as-is. Along with stabilizing the new schema, we have also started working on migration features - which will easily migrate the clusters to the new schema in the upcoming releases. Once the proposed changes are complete, seamless migration from older CRs to new will be supported. To track the progress of the proposed changes, please refer to this [design proposal](https://github.com/openebs/openebs/blob/master/contribute/design/1.x/cstor-operator/). Note: We recommend users to try out the new schema on greenfield clusters to provide feedback. Get started with these (instructions)[https://blog.mayadata.io/openebs/cstor-pool-operations-via-cspc-in-openebs].
