### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.utils_test.qemu.html "virttest.utils_test.qemu package") |
-   [previous](virttest.unittest_utils.html "virttest.unittest_utils package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

virttest.utils\_test package[¶](#virttest-utils-test-package "Permalink to this headline")
==========================================================================================

Subpackages[¶](#subpackages "Permalink to this headline")
---------------------------------------------------------

-   [virttest.utils\_test.qemu package](virttest.utils_test.qemu.html)
    -   [Submodules](virttest.utils_test.qemu.html#submodules)
    -   [virttest.utils\_test.qemu.migration module](virttest.utils_test.qemu.html#module-virttest.utils_test.qemu.migration)
    -   [Module contents](virttest.utils_test.qemu.html#module-virttest.utils_test.qemu)

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.utils\_test.libguestfs module[¶](#module-virttest.utils_test.libguestfs "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------

 *class*`virttest.utils_test.libguestfs.``GuestfishTools`(*params*)[¶](#virttest.utils_test.libguestfs.GuestfishTools "Permalink to this definition")  
Bases: [`virttest.utils_libguestfs.GuestfishPersistent`](virttest.html#virttest.utils_libguestfs.GuestfishPersistent "virttest.utils_libguestfs.GuestfishPersistent")

Useful Tools for Guestfish class.

Init a persistent guestfish shellsession.

 `analyse_release`()[¶](#virttest.utils_test.libguestfs.GuestfishTools.analyse_release "Permalink to this definition")  
Analyse /etc/redhat-release

 `copy_ifcfg_back`()[¶](#virttest.utils_test.libguestfs.GuestfishTools.copy_ifcfg_back "Permalink to this definition")  

 `create_fs`()[¶](#virttest.utils_test.libguestfs.GuestfishTools.create_fs "Permalink to this definition")  
Create filesystem of disk

Choose lvm or physical partition and create fs on it

 `create_msdos_part`(*device*, *start='1'*, *end='-1'*)[¶](#virttest.utils_test.libguestfs.GuestfishTools.create_msdos_part "Permalink to this definition")  
Create a msdos partition in given device. Default partition section is whole disk(1\~-1). And return its part name if part add succeed.

 `create_whole_disk_msdos_part`(*device*)[¶](#virttest.utils_test.libguestfs.GuestfishTools.create_whole_disk_msdos_part "Permalink to this definition")  
Create only one msdos partition in given device. And return its part name if part add succeed.

 `get_bootable_part`(*device='/dev/sda'*)[¶](#virttest.utils_test.libguestfs.GuestfishTools.get_bootable_part "Permalink to this definition")  

 `get_mbr_id`(*device='/dev/sda'*)[¶](#virttest.utils_test.libguestfs.GuestfishTools.get_mbr_id "Permalink to this definition")  

 `get_md5`(*path*)[¶](#virttest.utils_test.libguestfs.GuestfishTools.get_md5 "Permalink to this definition")  
Get files md5 value.

 `get_part_size`(*part\_num*)[¶](#virttest.utils_test.libguestfs.GuestfishTools.get_part_size "Permalink to this definition")  

 `get_part_type`(*device='/dev/sda'*)[¶](#virttest.utils_test.libguestfs.GuestfishTools.get_part_type "Permalink to this definition")  

 `get_partitions_info`(*device='/dev/sda'*)[¶](#virttest.utils_test.libguestfs.GuestfishTools.get_partitions_info "Permalink to this definition")  
Get disk partition’s information.

 `get_root`()[¶](#virttest.utils_test.libguestfs.GuestfishTools.get_root "Permalink to this definition")  
Get root filesystem w/ guestfish

 `params`[¶](#virttest.utils_test.libguestfs.GuestfishTools.params "Permalink to this definition")  

 `reset_interface`(*iface\_mac*)[¶](#virttest.utils_test.libguestfs.GuestfishTools.reset_interface "Permalink to this definition")  
Check interface through guestfish.Fix mac if necessary.

 `write_file`(*path*, *content*)[¶](#virttest.utils_test.libguestfs.GuestfishTools.write_file "Permalink to this definition")  
Create a new file to vm with guestfish

 *exception*`virttest.utils_test.libguestfs.``VTAttachError`(*cmd*, *output*)[¶](#virttest.utils_test.libguestfs.VTAttachError "Permalink to this definition")  
Bases: [`virttest.utils_test.libguestfs.VTError`](#virttest.utils_test.libguestfs.VTError "virttest.utils_test.libguestfs.VTError")

 *exception*`virttest.utils_test.libguestfs.``VTError`[¶](#virttest.utils_test.libguestfs.VTError "Permalink to this definition")  
Bases: `exceptions.Exception`

 *exception*`virttest.utils_test.libguestfs.``VTMountError`(*cmd*, *output*)[¶](#virttest.utils_test.libguestfs.VTMountError "Permalink to this definition")  
Bases: [`virttest.utils_test.libguestfs.VTError`](#virttest.utils_test.libguestfs.VTError "virttest.utils_test.libguestfs.VTError")

 *exception*`virttest.utils_test.libguestfs.``VTXMLParseError`(*cmd*, *output*)[¶](#virttest.utils_test.libguestfs.VTXMLParseError "Permalink to this definition")  
Bases: [`virttest.utils_test.libguestfs.VTError`](#virttest.utils_test.libguestfs.VTError "virttest.utils_test.libguestfs.VTError")

 *class*`virttest.utils_test.libguestfs.``VirtTools`(*vm*, *params*)[¶](#virttest.utils_test.libguestfs.VirtTools "Permalink to this definition")  
Bases: `object`

Useful functions for virt-commands.

Some virt-tools need an input disk and output disk. Main for virt-clone, virt-sparsify, virt-resize.

 `cat`(*filename*, *vm\_ref=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.cat "Permalink to this definition")  

 `clone_vm_filesystem`(*newname=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.clone_vm_filesystem "Permalink to this definition")  
Clone a new vm with only its filesystem disk.

:param newname:if newname is None,  
create a new name with clone added.

 `copy_in`(*filename*, *dest='/tmp'*, *vm\_ref=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.copy_in "Permalink to this definition")  

 `copy_out`(*file\_path*, *localdir='/tmp'*, *vm\_ref=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.copy_out "Permalink to this definition")  

 `define_vm_with_newdisk`()[¶](#virttest.utils_test.libguestfs.VirtTools.define_vm_with_newdisk "Permalink to this definition")  
Define the new vm with old vm’s configuration

Changes: 1.replace name 2.delete uuid 3.replace disk

 `expand_vm_filesystem`(*resize\_part\_num=2*, *resized\_size='+1G'*, *new\_disk=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.expand_vm_filesystem "Permalink to this definition")  
Expand vm’s filesystem with virt-resize.

 `format_disk`(*disk\_path=None*, *filesystem=None*, *partition=None*, *lvm=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.format_disk "Permalink to this definition")  
Parameters:

**disk\_path** – None for additional disk by update\_vm\_disk() only

 `get_filesystems_info`(*vm\_ref=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.get_filesystems_info "Permalink to this definition")  

 `get_primary_disk_fs_type`()[¶](#virttest.utils_test.libguestfs.VirtTools.get_primary_disk_fs_type "Permalink to this definition")  
Get primary disk filesystem type

 `get_vm_info_with_inspector`(*vm\_ref=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.get_vm_info_with_inspector "Permalink to this definition")  
Return a dict includes os information.

 `guestmount`(*mountpoint*, *disk\_or\_domain=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.guestmount "Permalink to this definition")  
Mount filesystems in a disk or domain to host mountpoint.

Parameters:

**disk\_or\_domain** – if it is None, use default vm in params

 `list_df`(*vm\_ref=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.list_df "Permalink to this definition")  

 `sparsify_disk`()[¶](#virttest.utils_test.libguestfs.VirtTools.sparsify_disk "Permalink to this definition")  
Sparsify a disk

 `tar_in`(*tar\_file*, *dest='/tmp'*, *vm\_ref=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.tar_in "Permalink to this definition")  

 `tar_out`(*directory*, *tar\_file='temp.tar'*, *vm\_ref=None*)[¶](#virttest.utils_test.libguestfs.VirtTools.tar_out "Permalink to this definition")  

 `update_vm_disk`()[¶](#virttest.utils_test.libguestfs.VirtTools.update_vm_disk "Permalink to this definition")  
Update oldvm’s disk, and then create a newvm.

 `write_file_with_guestmount`(*mountpoint*, *path*, *content=None*, *vm\_ref=None*, *cleanup=True*)[¶](#virttest.utils_test.libguestfs.VirtTools.write_file_with_guestmount "Permalink to this definition")  
Write content to file with guestmount

 `virttest.utils_test.libguestfs.``attach_additional_disk`(*vm*, *disksize*, *targetdev*)[¶](#virttest.utils_test.libguestfs.attach_additional_disk "Permalink to this definition")  
Create a disk with disksize, then attach it to given vm.

Parameters:

-   **vm** – Libvirt VM object.
-   **disksize** – size of attached disk
-   **targetdev** – target of disk device

 `virttest.utils_test.libguestfs.``cleanup_vm`(*vm\_name=None*, *disk=None*)[¶](#virttest.utils_test.libguestfs.cleanup_vm "Permalink to this definition")  
Cleanup the vm with its disk deleted.

 `virttest.utils_test.libguestfs.``define_new_vm`(*vm\_name*, *new\_name*)[¶](#virttest.utils_test.libguestfs.define_new_vm "Permalink to this definition")  
Just define a new vm from given name

 `virttest.utils_test.libguestfs.``get_primary_disk`(*vm*)[¶](#virttest.utils_test.libguestfs.get_primary_disk "Permalink to this definition")  
Get primary disk source.

Parameters:

**vm** – Libvirt VM object.

 `virttest.utils_test.libguestfs.``preprocess_image`(*params*)[¶](#virttest.utils_test.libguestfs.preprocess_image "Permalink to this definition")  
Create a disk which used by guestfish

params: Get params from cfg file

 `virttest.utils_test.libguestfs.``primary_disk_virtio`(*vm*)[¶](#virttest.utils_test.libguestfs.primary_disk_virtio "Permalink to this definition")  
To verify if system disk is virtio.

Parameters:

**vm** – Libvirt VM object.

virttest.utils\_test.libvirt module[¶](#module-virttest.utils_test.libvirt "Permalink to this headline")
--------------------------------------------------------------------------------------------------------

High-level libvirt test utility functions.

This module is meant to reduce code size by performing common test procedures. Generally, code here should look like test code.

More specifically:  
-   Functions in this module should raise exceptions if things go wrong
-   Functions in this module typically use functions and classes from lower-level modules (e.g. utils\_misc, qemu\_vm, aexpect).
-   Functions in this module should not be used by lower-level linux\_modules.
-   Functions in this module should be used in the right context. For example, a function should not be used where it may display misleading or inaccurate info or debug messages.

copyright:

2014 Red Hat Inc.

 *class*`virttest.utils_test.libvirt.``LibvirtNetwork`(*net\_type*, *\*\*kwargs*)[¶](#virttest.utils_test.libvirt.LibvirtNetwork "Permalink to this definition")  
Bases: `object`

Class to create a temporary network for testing.

 `cleanup`()[¶](#virttest.utils_test.libvirt.LibvirtNetwork.cleanup "Permalink to this definition")  
Clear up network.

 `create_bridge_xml`()[¶](#virttest.utils_test.libvirt.LibvirtNetwork.create_bridge_xml "Permalink to this definition")  
Create XML for a bridged network.

 `create_macvtap_xml`()[¶](#virttest.utils_test.libvirt.LibvirtNetwork.create_macvtap_xml "Permalink to this definition")  
Create XML for a macvtap network.

 `create_vnet_xml`()[¶](#virttest.utils_test.libvirt.LibvirtNetwork.create_vnet_xml "Permalink to this definition")  
Create XML for a virtual network.

 *class*`virttest.utils_test.libvirt.``MigrationTest`[¶](#virttest.utils_test.libvirt.MigrationTest "Permalink to this definition")  
Bases: `object`

Class for migration tests

 `cleanup_dest_vm`(*vm*, *srcuri*, *desturi*)[¶](#virttest.utils_test.libvirt.MigrationTest.cleanup_dest_vm "Permalink to this definition")  
Cleanup migrated vm on remote host.

 `do_migration`(*vms*, *srcuri*, *desturi*, *migration\_type*, *options=None*, *thread\_timeout=60*, *ignore\_status=False*, *func=None*, *\*\*args*)[¶](#virttest.utils_test.libvirt.MigrationTest.do_migration "Permalink to this definition")  
Migrate vms.

Parameters:

-   **vms** – migrated vms.
-   **srcuri** – local uri, used when migrate vm from remote to local
-   **descuri** – remote uri, used when migrate vm from local to remote
-   **migration\_type** – do orderly for simultaneous migration
-   **options** – migration options
-   **thread\_timeout** – time out seconds for the migration thread running
-   **ignore\_status** – determine if an exception is raised for errors
-   **func** – the function executed during migration thread is running
-   **args** – dictionary used by func, ‘func\_param’ is mandatory if no real func\_param, none is requested. ‘shell’ is optional, where shell=True(bool) can be used for process.run

 `thread_func_migration`(*vm*, *desturi*, *options=None*, *ignore\_status=False*)[¶](#virttest.utils_test.libvirt.MigrationTest.thread_func_migration "Permalink to this definition")  
Thread for virsh migrate command.

Parameters:

-   **vm** – A libvirt vm instance(local or remote).
-   **desturi** – Remote host uri.
-   **options** – The options for migration command.
-   **ignore\_status** – True, means no CmdError will be caught for the failure. False, means an CmdError will be caught for the failure.

 *class*`virttest.utils_test.libvirt.``PoolVolumeTest`(*test*, *params*)[¶](#virttest.utils_test.libvirt.PoolVolumeTest "Permalink to this definition")  
Bases: `object`

Test class for storage pool or volume

 `cleanup_pool`(*pool\_name*, *pool\_type*, *pool\_target*, *emulated\_image*, *\*\*kwargs*)[¶](#virttest.utils_test.libvirt.PoolVolumeTest.cleanup_pool "Permalink to this definition")  
Delete vols, destroy the created pool and restore the env

 `pre_pool`(*pool\_name*, *pool\_type*, *pool\_target*, *emulated\_image*, *\*\*kwargs*)[¶](#virttest.utils_test.libvirt.PoolVolumeTest.pre_pool "Permalink to this definition")  
Prepare(define or create) the specific type pool

Parameters:

-   **pool\_name** – created pool name
-   **pool\_type** – dir, disk, logical, fs, netfs or else
-   **pool\_target** – target of storage pool
-   **emulated\_image** – use an image file to simulate a scsi disk it could be used for disk, logical pool, etc
-   **kwargs** – key words for specific pool

 `pre_vol`(*vol\_name*, *vol\_format*, *capacity*, *allocation*, *pool\_name*)[¶](#virttest.utils_test.libvirt.PoolVolumeTest.pre_vol "Permalink to this definition")  
Preapare the specific type volume in pool

 `pre_vol_by_xml`(*pool\_name*, *\*\*vol\_params*)[¶](#virttest.utils_test.libvirt.PoolVolumeTest.pre_vol_by_xml "Permalink to this definition")  
Prepare volume by xml file

 `virttest.utils_test.libvirt.``alter_boot_order`(*vm\_name*, *pci\_id*, *boot\_order=0*)[¶](#virttest.utils_test.libvirt.alter_boot_order "Permalink to this definition")  
Alter the startup sequence of VM to PCI-device firstly

OS boot element and per-device boot elements are mutually exclusive, It’s necessary that remove all OS boots before setting PCI-device order

Parameters:

-   **vm\_name** – VM name
-   **pci\_id** – such as “0000:06:00.1”
-   **boot\_order** – order priority, such as 1, 2, ...

 `virttest.utils_test.libvirt.``attach_additional_device`(*vm\_name*, *targetdev*, *disk\_path*, *params*, *config=True*)[¶](#virttest.utils_test.libvirt.attach_additional_device "Permalink to this definition")  
Create a disk with disksize, then attach it to given vm.

Parameters:

-   **vm\_name** – Libvirt VM name.
-   **disk\_path** – path of attached disk
-   **targetdev** – target of disk device
-   **params** – dict include necessary configurations of device

 `virttest.utils_test.libvirt.``attach_disks`(*vm*, *path*, *vgname*, *params*)[¶](#virttest.utils_test.libvirt.attach_disks "Permalink to this definition")  
Attach multiple disks.According parameter disk\_type in params, it will create lvm or file type disks.

Parameters:

-   **path** – file type disk’s path
-   **vgname** – lvm type disk’s volume group name

 `virttest.utils_test.libvirt.``check_actived_pool`(*pool\_name*)[¶](#virttest.utils_test.libvirt.check_actived_pool "Permalink to this definition")  
Check if pool\_name exist in active pool list

 `virttest.utils_test.libvirt.``check_blockjob`(*vm\_name*, *target*, *check\_point='none'*, *value='0'*)[¶](#virttest.utils_test.libvirt.check_blockjob "Permalink to this definition")  
Run blookjob command to check block job progress, bandwidth, ect.

Parameters:

-   **vm\_name** – Domain name
-   **target** – Domian disk target dev
-   **check\_point** – Job progrss, bandwidth or none(no job)
-   **value** – Value of progress, bandwidth(with unit) or 0(no job)

Returns:

Boolean value, true for pass, false for fail

 `virttest.utils_test.libvirt.``check_exit_status`(*result*, *expect\_error=False*)[¶](#virttest.utils_test.libvirt.check_exit_status "Permalink to this definition")  
Check the exit status of virsh commands.

Parameters:

-   **result** – Virsh command result object
-   **expect\_error** – Boolean value, expect command success or fail

 `virttest.utils_test.libvirt.``check_iface`(*iface\_name*, *checkpoint*, *extra=''*, *\*\*dargs*)[¶](#virttest.utils_test.libvirt.check_iface "Permalink to this definition")  
Check interface with specified checkpoint.

Parameters:

-   **iface\_name** – Interface name
-   **checkpoint** – Check if interface exists, and It’s MAC address, IP address and State, also connectivity by ping. valid checkpoint: [exists, mac, ip, ping, state]
-   **extra** – Extra string for checking

Returns:

Boolean value, true for pass, false for fail

 `virttest.utils_test.libvirt.``check_result`(*result*, *expected\_fails=[]*, *skip\_if=[]*, *any\_error=False*)[¶](#virttest.utils_test.libvirt.check_result "Permalink to this definition")  
Check the result of a command and check command error message against expectation.

Parameters:

-   **result** – Command result instance.
-   **expected\_fails** – list of regex of expected stderr patterns. The check will pass if any of these patterns matches.
-   **skip\_if** – list of regex of expected patterns. The check will raise a TestSkipError if any of these patterns matches.
-   **any\_error** – Whether expect on any error message. Setting to True will will override expected\_fails

 `virttest.utils_test.libvirt.``clean_up_snapshots`(*vm\_name*, *snapshot\_list=[]*, *domxml=None*)[¶](#virttest.utils_test.libvirt.clean_up_snapshots "Permalink to this definition")  
Do recovery after snapshot

Parameters:

-   **vm\_name** – Name of domain
-   **snapshot\_list** – The list of snapshot name you want to remove
-   **domxml** – The object of domain xml for dumpxml command

 `virttest.utils_test.libvirt.``connect_libvirtd`(*uri*, *read\_only=''*, *virsh\_cmd='list'*, *auth\_user=None*, *auth\_pwd=None*, *vm\_name=''*, *status\_error='no'*, *extra=''*, *log\_level='LIBVIRT\_DEBUG=3'*, *su\_user=''*, *patterns\_virsh\_cmd='.\*Id\\\\s\*Name\\\\s\*State\\\\s\*.\*'*, *patterns\_extra\_dict=None*)[¶](#virttest.utils_test.libvirt.connect_libvirtd "Permalink to this definition")  
Connect to libvirt daemon

Parameters:

-   **uri** – the uri to connect the libvirtd
-   **read\_only** – the read only option for virsh
-   **virsh\_cmd** – the virsh command for virsh
-   **auth\_user** – the user used to connect
-   **auth\_pwd** – the password for the user
-   **vm\_name** – the guest name to operate
-   **status\_error** – if expect error status
-   **extra** – extra parameters
-   **log\_level** – logging level
-   **su\_user** – the user to su
-   **patterns\_virsh\_cmd** – the pattern to match in virsh command output
-   **patterns\_extra\_dict** – a mapping with extra patterns and responses

Returns:

True if success, otherwise False

 `virttest.utils_test.libvirt.``cpu_allowed_list_by_task`(*pid*, *tid*)[¶](#virttest.utils_test.libvirt.cpu_allowed_list_by_task "Permalink to this definition")  
Get the Cpus\_allowed\_list in status of task.

 `virttest.utils_test.libvirt.``cpus_parser`(*cpulist*)[¶](#virttest.utils_test.libvirt.cpus_parser "Permalink to this definition")  
Parse a list of cpu list, its syntax is a comma separated list, with ‘-‘ for ranges and ‘\^’ denotes exclusive. :param cpulist: a list of physical CPU numbers

 `virttest.utils_test.libvirt.``cpus_string_to_affinity_list`(*cpus\_string*, *num\_cpus*)[¶](#virttest.utils_test.libvirt.cpus_string_to_affinity_list "Permalink to this definition")  
Parse the cpus\_string string to a affinity list.

e.g host\_cpu\_count = 4 0 –\> [y,-,-,-] 0,1 –\> [y,y,-,-] 0-2 –\> [y,y,y,-] 0-2,\^2 –\> [y,y,-,-] r –\> [y,y,y,y]

 `virttest.utils_test.libvirt.``create_channel_xml`(*params*, *alias=False*, *address=False*)[¶](#virttest.utils_test.libvirt.create_channel_xml "Permalink to this definition")  
Create a XML contains channel information.

Parameters:

-   **params** – the params for Channel slot
-   **alias** – allow to add ‘alias’ slot
-   **address** – allow to add ‘address’ slot

 `virttest.utils_test.libvirt.``create_disk_xml`(*params*)[¶](#virttest.utils_test.libvirt.create_disk_xml "Permalink to this definition")  
Create a disk configuration file.

 `virttest.utils_test.libvirt.``create_hostdev_xml`(*pci\_id*, *boot\_order=0*)[¶](#virttest.utils_test.libvirt.create_hostdev_xml "Permalink to this definition")  
Create a hostdev configuration file.

Parameters:

**pci\_id** – such as “0000:03:04.0”

 `virttest.utils_test.libvirt.``create_local_disk`(*disk\_type*, *path=None*, *size='10'*, *disk\_format='raw'*, *vgname=None*, *lvname=None*)[¶](#virttest.utils_test.libvirt.create_local_disk "Permalink to this definition")  

 `virttest.utils_test.libvirt.``create_net_xml`(*net\_name*, *params*)[¶](#virttest.utils_test.libvirt.create_net_xml "Permalink to this definition")  
Create a new network or update an existed network xml

 `virttest.utils_test.libvirt.``create_nwfilter_xml`(*params*)[¶](#virttest.utils_test.libvirt.create_nwfilter_xml "Permalink to this definition")  
Create a new network filter or update an existed network filter xml

 `virttest.utils_test.libvirt.``create_scsi_disk`(*scsi\_option*, *scsi\_size='2048'*)[¶](#virttest.utils_test.libvirt.create_scsi_disk "Permalink to this definition")  
Get the scsi device created by scsi\_debug kernel module

:param scsi\_option. The scsi\_debug kernel module options. :return: scsi device if it is created successfully.

 `virttest.utils_test.libvirt.``define_new_vm`(*vm\_name*, *new\_name*)[¶](#virttest.utils_test.libvirt.define_new_vm "Permalink to this definition")  
Just define a new vm from given name

 `virttest.utils_test.libvirt.``define_pool`(*pool\_name*, *pool\_type*, *pool\_target*, *cleanup\_flag*, *\*\*kwargs*)[¶](#virttest.utils_test.libvirt.define_pool "Permalink to this definition")  
To define a given type pool(Support types: ‘dir’, ‘netfs’, logical’, iscsi’, ‘gluster’, ‘disk’ and ‘fs’).

Parameters:

-   **pool\_name** – Name of the pool
-   **pool\_type** – Type of the pool
-   **pool\_target** – Target for underlying storage
-   **cleanup\_flag** – A list contains 3 booleans and 1 string stands for need\_cleanup\_nfs, need\_cleanup\_iscsi, need\_cleanup\_logical, selinux\_bak and need\_cleanup\_gluster
-   **kwargs** – key words for special pool define. eg, glusterfs pool source path and source name, etc

 `virttest.utils_test.libvirt.``delete_local_disk`(*disk\_type*, *path=None*, *vgname=None*, *lvname=None*)[¶](#virttest.utils_test.libvirt.delete_local_disk "Permalink to this definition")  

 `virttest.utils_test.libvirt.``delete_scsi_disk`()[¶](#virttest.utils_test.libvirt.delete_scsi_disk "Permalink to this definition")  
Delete scsi device by removing scsi\_debug kernel module.

 `virttest.utils_test.libvirt.``device_exists`(*vm*, *target\_dev*)[¶](#virttest.utils_test.libvirt.device_exists "Permalink to this definition")  
Check if given target device exists on vm.

 `virttest.utils_test.libvirt.``do_migration`(*vm\_name*, *uri*, *extra*, *auth\_pwd*, *auth\_user='root'*, *options='--verbose'*, *virsh\_patterns='.\*100\\\\s%.\*'*, *su\_user=''*, *timeout=30*, *extra\_opt=''*)[¶](#virttest.utils_test.libvirt.do_migration "Permalink to this definition")  
Migrate VM to target host.

 `virttest.utils_test.libvirt.``exec_virsh_edit`(*source*, *edit\_cmd*, *connect\_uri='qemu:///system'*)[¶](#virttest.utils_test.libvirt.exec_virsh_edit "Permalink to this definition")  
Execute edit command.

:param source : virsh edit’s option. :param edit\_cmd: Edit command list to execute. :return: True if edit is successful, False if edit is failure.

 `virttest.utils_test.libvirt.``get_all_cells`()[¶](#virttest.utils_test.libvirt.get_all_cells "Permalink to this definition")  
Use virsh freecell –all to get all cells on host

    # virsh freecell --all
        0:     124200 KiB
        1:    1059868 KiB
    --------------------
    Total:    1184068 KiB

That would return a dict like:

    cell_dict = {"0":"124200 KiB", "1":"1059868 KiB", "Total":"1184068 KiB"}

Returns:

cell\_dict

 `virttest.utils_test.libvirt.``get_all_vol_paths`()[¶](#virttest.utils_test.libvirt.get_all_vol_paths "Permalink to this definition")  
Get all volumes’ path in host

 `virttest.utils_test.libvirt.``get_host_ipv4_addr`()[¶](#virttest.utils_test.libvirt.get_host_ipv4_addr "Permalink to this definition")  
Get host ipv4 addr

 `virttest.utils_test.libvirt.``get_ifname_host`(*vm\_name*, *mac*)[¶](#virttest.utils_test.libvirt.get_ifname_host "Permalink to this definition")  
Get the vm interface name on host

Returns:

interface name, None if not exist

 `virttest.utils_test.libvirt.``get_interface_details`(*vm\_name*)[¶](#virttest.utils_test.libvirt.get_interface_details "Permalink to this definition")  
Get the interface details from virsh domiflist command output

Returns:

list of all interfaces details

 `virttest.utils_test.libvirt.``get_iothreadsinfo`(*vm\_name*, *options=None*)[¶](#virttest.utils_test.libvirt.get_iothreadsinfo "Permalink to this definition")  
Parse domain iothreadinfo.

Parameters:

**vm\_name** – Domain name

Returns:

The dict of domain iothreads

::  
\# virsh iothreadinfo vm2 IOThread ID CPU Affinity ————————————————— 2 3 1 0-4 4 0-7 3 0-7

The function return a dict like:

::  
{‘2’: ‘3’, ‘1’: ‘0-4’, ‘4’: ‘0-7’, ‘3’: ‘0-7’}

 `virttest.utils_test.libvirt.``get_parts_list`(*session=None*)[¶](#virttest.utils_test.libvirt.get_parts_list "Permalink to this definition")  
Get all partition lists.

 `virttest.utils_test.libvirt.``get_vol_list`(*pool\_name*, *vol\_check=True*, *timeout=5*)[¶](#virttest.utils_test.libvirt.get_vol_list "Permalink to this definition")  
This is a wrapper to get all volumes of a pool, especially for iscsi type pool as the volume may not appear immediately after iscsi target login.

Parameters:

-   **pool\_name** – Libvirt pool name
-   **vol\_check** – Check if volume and volume path exist
-   **timeout** – Timeout in seconds.

Returns:

A dict include volumes’ name(key) and path(value).

 `virttest.utils_test.libvirt.``hotplug_domain_vcpu`(*domain*, *count*, *by\_virsh=True*, *hotplug=True*)[¶](#virttest.utils_test.libvirt.hotplug_domain_vcpu "Permalink to this definition")  
Hot-plug/Hot-unplug vcpu for domian

Parameters:

-   **domain** – Domain name, id, uuid
-   **count** – to setvcpus it’s the current vcpus number, but to qemu-monitor-command, we need to designate a specific CPU ID. The default will be got by (count - 1)
-   **by\_virsh** – True means hotplug/unplug by command setvcpus, otherwise, using qemu\_monitor
-   **hotplug** – True means hot-plug, False means hot-unplug

 `virttest.utils_test.libvirt.``mk_label`(*disk*, *label='msdos'*, *session=None*)[¶](#virttest.utils_test.libvirt.mk_label "Permalink to this definition")  
Set label for disk.

 `virttest.utils_test.libvirt.``mk_part`(*disk*, *size='100M'*, *session=None*)[¶](#virttest.utils_test.libvirt.mk_part "Permalink to this definition")  
Create a partition for disk

 `virttest.utils_test.libvirt.``mkfs`(*partition*, *fs\_type*, *options=''*, *session=None*)[¶](#virttest.utils_test.libvirt.mkfs "Permalink to this definition")  
Make a file system on the partition

 `virttest.utils_test.libvirt.``new_disk_vol_name`(*pool\_name*)[¶](#virttest.utils_test.libvirt.new_disk_vol_name "Permalink to this definition")  
According to BZ\#1138523, the new volume name must be the next created partition(sdb1, etc.), so we need to inspect the original partitions of the disk then count the new partition number.

Parameters:

**pool\_name** – Disk pool name

Returns:

New volume name or none

 `virttest.utils_test.libvirt.``pci_label_from_address`(*address\_dict*, *radix=10*)[¶](#virttest.utils_test.libvirt.pci_label_from_address "Permalink to this definition")  
Generate a pci label from a dict of address.

Parameters:

-   **address\_dict** – A dict contains domain, bus, slot and function.
-   **radix** – The radix of your data in address\_dict.

Example:

    address_dict = {'domain': '0x0000', 'bus': '0x08', 'slot': '0x10', 'function': '0x0'}
    radix = 16
    return = pci_0000_08_10_0

 `virttest.utils_test.libvirt.``remotely_control_libvirtd`(*server\_ip*, *server\_user*, *server\_pwd*, *action='restart'*, *status\_error='no'*)[¶](#virttest.utils_test.libvirt.remotely_control_libvirtd "Permalink to this definition")  
Remotely restart libvirt service

 `virttest.utils_test.libvirt.``set_controller_multifunction`(*vm\_name*, *controller\_type='scsi'*)[¶](#virttest.utils_test.libvirt.set_controller_multifunction "Permalink to this definition")  
Set multifunction on for controller device and expand to all function.

 `virttest.utils_test.libvirt.``set_domain_state`(*vm*, *vm\_state*)[¶](#virttest.utils_test.libvirt.set_domain_state "Permalink to this definition")  
Set domain state.

Parameters:

-   **vm** – the vm object
-   **vm\_state** – the given vm state string “shut off”, “running” “paused”, “halt” or “pm\_suspend”

 `virttest.utils_test.libvirt.``set_guest_agent`(*vm*)[¶](#virttest.utils_test.libvirt.set_guest_agent "Permalink to this definition")  
Set domain xml with guest agent channel and install guest agent rpm in domain.

Parameters:

**vm** – the vm object

 `virttest.utils_test.libvirt.``set_vm_disk`(*vm*, *params*, *tmp\_dir=None*, *test=None*)[¶](#virttest.utils_test.libvirt.set_vm_disk "Permalink to this definition")  
Replace vm first disk with given type in domain xml, including file type (local, nfs), network type(gluster, iscsi), block type(use connected iscsi block disk).

For all types, all following params are common and need be specified:

> disk\_device: default to ‘disk’ disk\_type: ‘block’ or ‘network’ disk\_target: default to ‘vda’ disk\_target\_bus: default to ‘virtio’ disk\_format: default to ‘qcow2’ disk\_src\_protocol: ‘iscsi’, ‘gluster’ or ‘netfs’

For ‘gluster’ network type, following params are gluster only and need be specified:

> vol\_name: string pool\_name: default to ‘gluster-pool’ transport: ‘tcp’, ‘rdma’ or ‘’, default to ‘’

For ‘iscsi’ network type, following params need be specified:

> image\_size: default to “10G”, 10G is raw size of jeos disk disk\_src\_host: default to “127.0.0.1” disk\_src\_port: default to “3260”

For ‘netfs’ network type, following params need be specified:

> mnt\_path\_name: the mount dir name, default to “nfs-mount” export\_options: nfs mount options, default to “rw,no\_root\_squash,fsid=0”

For ‘block’ type, using connected iscsi block disk, following params need be specified:

> image\_size: default to “10G”, 10G is raw size of jeos disk

Parameters:

-   **vm** – the vm object
-   **tmp\_dir** – string, dir path
-   **params** – dict, dict include setup vm disk xml configurations

 `virttest.utils_test.libvirt.``setup_or_cleanup_gluster`(*is\_setup*, *vol\_name*, *brick\_path=''*, *pool\_name=''*, *file\_path='/etc/glusterfs/glusterd.vol'*)[¶](#virttest.utils_test.libvirt.setup_or_cleanup_gluster "Permalink to this definition")  
Set up or clean up glusterfs environment on localhost :param is\_setup: Boolean value, true for setup, false for cleanup :param vol\_name: gluster created volume name :param brick\_path: Dir for create glusterfs :return: ip\_addr or nothing

 `virttest.utils_test.libvirt.``setup_or_cleanup_iscsi`(*is\_setup*, *is\_login=True*, *emulated\_image='emulated-iscsi'*, *image\_size='1G'*, *chap\_user=''*, *chap\_passwd=''*, *restart\_tgtd='no'*, *portal\_ip='127.0.0.1'*)[¶](#virttest.utils_test.libvirt.setup_or_cleanup_iscsi "Permalink to this definition")  
Set up(and login iscsi target) or clean up iscsi service on localhost.

Parameters:

-   **is\_setup** – Boolean value, true for setup, false for cleanup
-   **is\_login** – Boolean value, true for login, false for not login
-   **emulated\_image** – name of iscsi device
-   **image\_size** – emulated image’s size
-   **chap\_user** – CHAP authentication username
-   **chap\_passwd** – CHAP authentication password

Returns:

iscsi device name or iscsi target

 `virttest.utils_test.libvirt.``setup_or_cleanup_nfs`(*is\_setup*, *mount\_dir='nfs-mount'*, *is\_mount=False*, *export\_options='rw*, *no\_root\_squash'*, *mount\_options='rw'*, *export\_dir='nfs-export'*, *restore\_selinux=''*)[¶](#virttest.utils_test.libvirt.setup_or_cleanup_nfs "Permalink to this definition")  
Set SElinux to “permissive” and Set up nfs service on localhost. Or clean up nfs service on localhost and restore SElinux.

Note: SElinux status must be backed up and restored after use. Example:

\# Setup NFS. res = setup\_or\_cleanup\_nfs(is\_setup=True) \# Backup SELinux status. selinux\_bak = res[“selinux\_status\_bak”]

\# Do something. ...

\# Cleanup NFS and restore NFS. res = setup\_or\_cleanup\_nfs(is\_setup=False, restore\_selinux=selinux\_bak)

Parameters:

-   **is\_setup** – Boolean value, true for setup, false for cleanup
-   **mount\_dir** – NFS mount dir. This can be an absolute path on the host or a relative path origin from libvirt tmp dir. Default to “nfs-mount”.
-   **is\_mount** – Boolean value, Whether the target NFS should be mounted.
-   **export\_options** – Options for nfs dir. Default to “nfs-export”.
-   **mount\_options** – Options for mounting nfs dir. Default to “rw”.
-   **export\_dir** – NFS export dir. This can be an absolute path on the host or a relative path origin from libvirt tmp dir. Default to “nfs-export”.

Returns:

A dict contains export and mount result parameters: export\_dir: Absolute directory of exported local NFS file system. mount\_dir: Absolute directory NFS file system mounted on. selinux\_status\_bak: SELinux status before set

 `virttest.utils_test.libvirt.``update_polkit_rule`(*params*, *pattern*, *new\_value*)[¶](#virttest.utils_test.libvirt.update_polkit_rule "Permalink to this definition")  
This function help to update the rule during testing.

Parameters:

-   **params** – Test run params
-   **pattern** – Regex pattern for updating
-   **new\_value** – New value for updating

 `virttest.utils_test.libvirt.``update_vm_disk_source`(*vm\_name*, *disk\_source\_path*, *disk\_image\_name=''*, *source\_type='file'*)[¶](#virttest.utils_test.libvirt.update_vm_disk_source "Permalink to this definition")  
Update disk source path of the VM

Parameters:

**source\_type** – it may be ‘dev’ or ‘file’ type, which is default

 `virttest.utils_test.libvirt.``verify_virsh_console`(*session*, *user*, *passwd*, *timeout=10*, *debug=False*)[¶](#virttest.utils_test.libvirt.verify_virsh_console "Permalink to this definition")  
Run commands in console session.

 `virttest.utils_test.libvirt.``virsh_cmd_has_option`(*cmd*, *option*, *raise\_skip=True*)[¶](#virttest.utils_test.libvirt.virsh_cmd_has_option "Permalink to this definition")  
Check whether virsh command support given option.

Parameters:

-   **cmd** – Virsh command name
-   **option** – Virsh command option

Raise\_skip:

Whether raise exception when option not find

Returns:

True/False or raise TestSkipError

 `virttest.utils_test.libvirt.``yum_install`(*pkg\_list*, *session=None*)[¶](#virttest.utils_test.libvirt.yum_install "Permalink to this definition")  
Try to install packages on system

Module contents[¶](#module-virttest.utils_test "Permalink to this headline")
----------------------------------------------------------------------------

High-level virt test utility functions.

This module is meant to reduce code size by performing common test procedures. Generally, code here should look like test code.

More specifically:  
-   Functions in this module should raise exceptions if things go wrong
-   Functions in this module typically use functions and classes from lower-level modules (e.g. utils\_misc, aexpect).
-   Functions in this module should not be used by lower-level modules.
-   Functions in this module should be used in the right context. For example, a function should not be used where it may display misleading or inaccurate info or debug messages.

copyright:

2008-2013 Red Hat Inc.

 *class*`virttest.utils_test.``BackgroundTest`(*func*, *params*, *kwargs={}*)[¶](#virttest.utils_test.BackgroundTest "Permalink to this definition")  
Bases: `object`

This class would run a test in background through a dedicated thread.

Initialize the object and set a few attributes.

 `is_alive`()[¶](#virttest.utils_test.BackgroundTest.is_alive "Permalink to this definition")  
Check whether the test is still alive.

 `join`(*timeout=600*, *ignore\_status=False*)[¶](#virttest.utils_test.BackgroundTest.join "Permalink to this definition")  
Wait for the join of thread and raise its exception if any.

 `launch`(*func*, *params*, *kwargs*)[¶](#virttest.utils_test.BackgroundTest.launch "Permalink to this definition")  
Catch and record the exception.

 `start`()[¶](#virttest.utils_test.BackgroundTest.start "Permalink to this definition")  
Run func(params) in a dedicated thread

 *class*`virttest.utils_test.``HostStress`(*params*, *stress\_type*)[¶](#virttest.utils_test.HostStress "Permalink to this definition")  
Bases: `object`

Run Stress tool on host, such as stress, unixbench, iozone and etc.

Set parameters for stress type

 `app_running`()[¶](#virttest.utils_test.HostStress.app_running "Permalink to this definition")  
check whether app really run in background

 `load_stress_tool`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.HostStress.load_stress_tool "Permalink to this definition")  
load stress tool on host.

 `unload_stress`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.HostStress.unload_stress "Permalink to this definition")  
stop stress tool manually

 *class*`virttest.utils_test.``RemoteDiskManager`(*params*)[¶](#virttest.utils_test.RemoteDiskManager "Permalink to this definition")  
Bases: `object`

Control images on remote host

 `create_image`(*disk\_type*, *path=None*, *size=10*, *vgname=None*, *lvname=None*, *sparse=True*, *timeout=60*, *img\_frmt=None*)[¶](#virttest.utils_test.RemoteDiskManager.create_image "Permalink to this definition")  
Create an image for target path.

 `create_vg`(*vgname*, *device*)[¶](#virttest.utils_test.RemoteDiskManager.create_vg "Permalink to this definition")  
Create volume group with provided device.

 `get_free_space`(*disk\_type*, *path='/'*, *vgname=None*)[¶](#virttest.utils_test.RemoteDiskManager.get_free_space "Permalink to this definition")  
Get free space of remote host for path.

:return : the unit is ‘G’.

 `iscsi_login_setup`(*host*, *target\_name*, *is\_login=True*)[¶](#virttest.utils_test.RemoteDiskManager.iscsi_login_setup "Permalink to this definition")  
Login or logout to a target on remote host.

 `occupy_space`(*disk\_type*, *need\_size*, *path=None*, *vgname=None*, *timeout=60*)[¶](#virttest.utils_test.RemoteDiskManager.occupy_space "Permalink to this definition")  
Create an image or volume to occupy the space of destination path

 `remove_path`(*disk\_type*, *path*)[¶](#virttest.utils_test.RemoteDiskManager.remove_path "Permalink to this definition")  
Only allowed to remove path to file or volume.

 `remove_vg`(*vgname*)[¶](#virttest.utils_test.RemoteDiskManager.remove_vg "Permalink to this definition")  
Remove volume group on remote host.

 *class*`virttest.utils_test.``RemoteVMManager`(*params*)[¶](#virttest.utils_test.RemoteVMManager "Permalink to this definition")  
Bases: `object`

Manage VM on remote host

 `check_network`(*vm\_ip*, *count=5*, *timeout=60*)[¶](#virttest.utils_test.RemoteVMManager.check_network "Permalink to this definition")  
Check VM network connectivity

 `run_command`(*vm\_ip*, *command*, *vm\_user='root'*, *runner=None*, *ignore\_status=False*)[¶](#virttest.utils_test.RemoteVMManager.run_command "Permalink to this definition")  
Run command in the VM.

Parameters:

-   **vm\_ip** – The IP address of the VM
-   **command** – The command to be executed in the VM
-   **vm\_user** – The logon user to the VM
-   **runner** – The runner to execute the command
-   **ignore\_status** – True, not raise an exception and will return CmdResult object. False, raise an exception.

Raise:

exceptions.TestFail, if the command fails

Returns:

CmdResult object

 `setup_ssh_auth`(*vm\_ip*, *vm\_pwd*, *vm\_user='root'*, *port=22*, *timeout=10*)[¶](#virttest.utils_test.RemoteVMManager.setup_ssh_auth "Permalink to this definition")  
Setup SSH passwordless access between remote host and VM, which is on the remote host.

 *exception*`virttest.utils_test.``StressError`(*msg*)[¶](#virttest.utils_test.StressError "Permalink to this definition")  
Bases: `exceptions.Exception`

Stress test exception.

 *class*`virttest.utils_test.``VMStress`(*vm*, *stress\_type*)[¶](#virttest.utils_test.VMStress "Permalink to this definition")  
Bases: `object`

Run Stress tool in vms, such as stress, unixbench, iozone and etc.

Set parameters for stress type

 `app_running`()[¶](#virttest.utils_test.VMStress.app_running "Permalink to this definition")  
check whether app really run in background

 `get_session`()[¶](#virttest.utils_test.VMStress.get_session "Permalink to this definition")  

 `load_stress_tool`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.VMStress.load_stress_tool "Permalink to this definition")  
load stress tool in guest

 `unload_stress`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.VMStress.unload_stress "Permalink to this definition")  
stop stress tool manually

 `virttest.utils_test.``canonicalize_disk_address`(*disk\_address*)[¶](#virttest.utils_test.canonicalize_disk_address "Permalink to this definition")  
Canonicalize disk address. Convert {decimal|octal|hexadecimal} to decimal pci:0x0000.0x00.0x0b.0x0 =\> pci:0.0.11.0 ide:00.00.00 =\> ide:0.0.0 scsi:00.00.0x11 =\> scsi:0.0.17

 `virttest.utils_test.``check_dest_vm_network`(*vm*, *vm\_ip*, *remote\_host*, *username*, *password*, *shell\_prompt='[\\\\\#\\\\\$]\\\\s\*\$'*, *timeout=60*)[¶](#virttest.utils_test.check_dest_vm_network "Permalink to this definition")  
Ping migrated vms on remote host.

 `virttest.utils_test.``get_date`(*session=None*)[¶](#virttest.utils_test.get_date "Permalink to this definition")  
Get the date time

 `virttest.utils_test.``get_driver_hardware_id`(*driver\_path*, *mount\_point='/tmp/avocado\_Wt9Uw4/mnt-virtio'*, *storage\_path='/tmp/avocado\_Wt9Uw4/prewhql.iso'*, *re\_hw\_id='(PCI.{14*, *50})'*, *run\_cmd=True*)[¶](#virttest.utils_test.get_driver_hardware_id "Permalink to this definition")  
Get windows driver’s hardware id from inf files.

Parameters:

-   **dirver** – Configurable driver name.
-   **mount\_point** – Mount point for the driver storage
-   **storage\_path** – The path of the virtio driver storage
-   **re\_hw\_id** – the pattern for getting hardware id from inf files
-   **run\_cmd** – Use hardware id in windows cmd command or not

Returns:

Windows driver’s hardware id

 `virttest.utils_test.``get_image_info`(*image\_file*)[¶](#virttest.utils_test.get_image_info "Permalink to this definition")  

 `virttest.utils_test.``get_loss_ratio`(*output*)[¶](#virttest.utils_test.get_loss_ratio "Permalink to this definition")  
Get the packet loss ratio from the output of ping.

Parameters:

**output** – Ping output.

 `virttest.utils_test.``get_memory_info`(*lvms*)[¶](#virttest.utils_test.get_memory_info "Permalink to this definition")  
Get memory information from host and guests in format: Host: memfree = XXXM; Guests memsh = {XXX,XXX,...}

Params lvms:

List of VM objects

Returns:

String with memory info report

 `virttest.utils_test.``get_readable_cdroms`(*params*, *session*)[¶](#virttest.utils_test.get_readable_cdroms "Permalink to this definition")  
Get the cdrom list which contain media in guest.

Parameters:

-   **params** – Dictionary with the test parameters.
-   **session** – A shell session on the VM provided.

 `virttest.utils_test.``get_time`(*session*, *time\_command*, *time\_filter\_re*, *time\_format*)[¶](#virttest.utils_test.get_time "Permalink to this definition")  
Return the host time and guest time. If the guest time cannot be fetched a TestError exception is raised.

Note that the shell session should be ready to receive commands (i.e. should “display” a command prompt and should be done with all previous commands).

Parameters:

-   **session** – A shell session.
-   **time\_command** – Command to issue to get the current guest time.
-   **time\_filter\_re** – Regex filter to apply on the output of time\_command in order to get the current time.
-   **time\_format** – Format string to pass to time.strptime() with the result of the regex filter.

Returns:

A tuple containing the host time and guest time.

 `virttest.utils_test.``get_windows_disk_drive`(*session*, *filename*, *extension='exe'*, *tmout=240*)[¶](#virttest.utils_test.get_windows_disk_drive "Permalink to this definition")  
Get the windows disk drive number

 `virttest.utils_test.``get_windows_file_abs_path`(*session*, *filename*, *extension='exe'*, *tmout=240*)[¶](#virttest.utils_test.get_windows_file_abs_path "Permalink to this definition")  
return file abs path “drive+path” by “wmic datafile”

 `virttest.utils_test.``load_stress`(*stress\_type*, *vms*, *params*)[¶](#virttest.utils_test.load_stress "Permalink to this definition")  
Load stress for tests.

Parameters:

-   **stress\_type** – The stress type you need
-   **params** – Useful parameters for stress
-   **vms** – Used when it’s stress in vms

 `virttest.utils_test.``ntpdate`(*service\_ip*, *session=None*)[¶](#virttest.utils_test.ntpdate "Permalink to this definition")  
set the date and time via NTP

 `virttest.utils_test.``run_autotest`(*vm*, *session*, *control\_path*, *timeout*, *outputdir*, *params*, *copy\_only=False*, *control\_args=None*, *ignore\_session\_terminated=False*)[¶](#virttest.utils_test.run_autotest "Permalink to this definition")  
Run an autotest control file inside a guest (linux only utility).

Parameters:

-   **vm** – VM object.
-   **session** – A shell session on the VM provided.
-   **control\_path** – A path to an autotest control file.
-   **timeout** – Timeout under which the autotest control file must complete.
-   **outputdir** – Path on host where we should copy the guest autotest results to.
-   **copy\_only** – If copy\_only is True, copy the autotest to guest and return the command which need to run test on guest, without executing it.
-   **control\_args** – The arguments for control file.
-   **ignore\_session\_terminated** – If set up this parameter to True we will ignore the session terminated during test.

The following params is used by the migration :param params: Test params used in the migration test

 `virttest.utils_test.``run_virt_sub_test`(*test*, *params*, *env*, *sub\_type=None*, *tag=None*)[¶](#virttest.utils_test.run_virt_sub_test "Permalink to this definition")  
Call another test script in one test script. :param test: Virt Test object. :param params: Dictionary with the test parameters. :param env: Dictionary with test environment. :param sub\_type: Type of called test script. :param tag: Tag for get the sub\_test params

 `virttest.utils_test.``service_setup`(*vm*, *session*, *directory*)[¶](#virttest.utils_test.service_setup "Permalink to this definition")  

 `virttest.utils_test.``start_windows_service`(*session*, *service*, *timeout=120*)[¶](#virttest.utils_test.start_windows_service "Permalink to this definition")  
Start a Windows service using sc. If the service is already running, do nothing. If the service isn’t installed, fail.

Parameters:

-   **service** – The name of the service
-   **timeout** – Time duration to wait for service to start

Raises:

**exceptions.TestError** – Raised if the service can’t be started

 `virttest.utils_test.``stop_windows_service`(*session*, *service*, *timeout=120*)[¶](#virttest.utils_test.stop_windows_service "Permalink to this definition")  
Stop a Windows service using sc. If the service is already stopped or is not installed, do nothing.

Parameters:

-   **service** – The name of the service
-   **timeout** – Time duration to wait for service to stop

Raises:

**exceptions.TestError** – Raised if the service can’t be stopped

 `virttest.utils_test.``summary_up_result`(*result\_file*, *ignore*, *row\_head*, *column\_mark*)[¶](#virttest.utils_test.summary_up_result "Permalink to this definition")  
Use to summary the monitor or other kinds of results. Now it calculates the average value for each item in the results. It fits to the records that are in matrix form.

@result\_file: files which need to calculate @ignore: pattern for the comment in results which need to through away @row\_head: pattern for the items in row @column\_mark: pattern for the first line in matrix which used to generate the items in column :return: A dictionary with the average value of results

 `virttest.utils_test.``unload_stress`(*stress\_type*, *vms*)[¶](#virttest.utils_test.unload_stress "Permalink to this definition")  
Unload stress loaded by load\_stress(...).

### [Table Of Contents](../index.html)

-   [virttest.utils\_test package](#)
    -   [Subpackages](#subpackages)
    -   [Submodules](#submodules)
    -   [virttest.utils\_test.libguestfs module](#module-virttest.utils_test.libguestfs)
    -   [virttest.utils\_test.libvirt module](#module-virttest.utils_test.libvirt)
    -   [Module contents](#module-virttest.utils_test)

#### Previous topic

[virttest.unittest\_utils package](virttest.unittest_utils.html "previous chapter")

#### Next topic

[virttest.utils\_test.qemu package](virttest.utils_test.qemu.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.utils_test.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.utils_test.qemu.html "virttest.utils_test.qemu package") |
-   [previous](virttest.unittest_utils.html "virttest.unittest_utils package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
