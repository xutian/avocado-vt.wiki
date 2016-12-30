### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](../cartesian/index.html "Cartesian Config") |
-   [previous](virttest.utils_test.html "virttest.utils_test package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.utils\_test package](virttest.utils_test.html) »

virttest.utils\_test.qemu package[¶](#virttest-utils-test-qemu-package "Permalink to this headline")
====================================================================================================

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.utils\_test.qemu.migration module[¶](#module-virttest.utils_test.qemu.migration "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------

High-level migration test utility functions.

This module includes framework and some public functions.

 *class*`virttest.utils_test.qemu.migration.``MigrationBase`[¶](#virttest.utils_test.qemu.migration.MigrationBase "Permalink to this definition")  
Bases: `object`

Class that provides some general functions for multi-host migration.

 `check_worker`()[¶](#virttest.utils_test.qemu.migration.MigrationBase.check_worker "Permalink to this definition")  
check background command on dst after migration

 `clean_up`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.clean_up "Permalink to this definition")  
kill background cmd on dst after migration

Parameters:

-   **kill\_bg\_cmd** – cmd for kill background test
-   **vm** – vm object

 `get_migration_cache_size`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.get_migration_cache_size "Permalink to this definition")  
Get the xbzrle cache size.

Parameters:

**index** – the index of cache\_size list

 `get_migration_cancelled`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.get_migration_cancelled "Permalink to this definition")  
check the migration cancelled

 `get_migration_capability`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.get_migration_capability "Permalink to this definition")  
Get the state of migrate-capability.

Parameters:

**index** – the index of capabilitys list.

 `get_migration_info`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.get_migration_info "Permalink to this definition")  
get info after migration, focus on if keys in returned disc.

Parameters:

**vm** – vm object

 `get_migration_parameter`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.get_migration_parameter "Permalink to this definition")  
Get the value of parameter.

Parameters:

**index** – the index of parameters list.

 `install_stressapptest`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.install_stressapptest "Permalink to this definition")  
install stressapptest

 `ping_pong_migrate`(*mig\_type*, *sync*, *start\_work=None*, *check\_work=None*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.ping_pong_migrate "Permalink to this definition")  
ping pong migration test

Parameters:

-   **mig\_type** – class MultihostMigration
-   **sync** – class SyncData
-   **start\_work** – run sub test on src before migration
-   **check\_work** – run sub test on dst after migration

 `prepare_vm`(*vm\_name*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.prepare_vm "Permalink to this definition")  
Prepare, start vm and return vm. :param vm\_name: vm name to be started. :return: Started VM.

 `run_post_sub_test`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.run_post_sub_test "Permalink to this definition")  
run sub test on dst after migration

 `run_pre_sub_test`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.run_pre_sub_test "Permalink to this definition")  
run sub test on src before migration

 `set_migration_cache_size`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.set_migration_cache_size "Permalink to this definition")  
Set the cache size of migrate to value.

Parameters:

**value** – the cache size to set.

 `set_migration_cancel`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.set_migration_cancel "Permalink to this definition")  
Cancel migration after it is beginning

 `set_migration_capability`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.set_migration_capability "Permalink to this definition")  
Set the capability of migrate to state.

Parameters:

-   **state** – Bool value of capability.
-   **capability** – capability which need to set.

 `set_migration_downtime`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.set_migration_downtime "Permalink to this definition")  
Set maximum tolerated downtime (in seconds) for migration.

Parameters:

**value** – maximum downtime (in seconds)

 `set_migration_parameter`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.set_migration_parameter "Permalink to this definition")  
Set the value of parameter.

Parameters:

**index** – the index of parameters/parameters\_value list.

 `set_migration_speed`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.set_migration_speed "Permalink to this definition")  
Set maximum speed (in bytes/sec) for migrations.

Parameters:

**value** – Speed in bytes/sec

 `start_stress`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.migration.MigrationBase.start_stress "Permalink to this definition")  
start stress test on src before migration

 `start_worker`()[¶](#virttest.utils_test.qemu.migration.MigrationBase.start_worker "Permalink to this definition")  
run background command on src before migration

 *class*`virttest.utils_test.qemu.migration.``MigrationData`(*params*, *srchost*, *dsthost*, *vms\_name*, *params\_append*)[¶](#virttest.utils_test.qemu.migration.MigrationData "Permalink to this definition")  
Bases: `object`

Class that contains data needed for one migration.

 `is_dst`()[¶](#virttest.utils_test.qemu.migration.MigrationData.is_dst "Permalink to this definition")  
Returns:

True if host is destination.

 `is_src`()[¶](#virttest.utils_test.qemu.migration.MigrationData.is_src "Permalink to this definition")  
Returns:

True if host is source.

 *class*`virttest.utils_test.qemu.migration.``MultihostMigration`(*test*, *params*, *env*, *preprocess\_env=True*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration "Permalink to this definition")  
Bases: `object`

Class that provides a framework for multi-host migration.

Migration can be run both synchronously and asynchronously. To specify what is going to happen during the multi-host migration, it is necessary to reimplement the method migration\_scenario. It is possible to start multiple migrations in separate threads, since self.migrate is thread safe.

Only one test using multihost migration framework should be started on one machine otherwise it is necessary to solve the problem with listen server port.

Multihost migration starts SyncListenServer through which all messages are transferred, since the multiple hosts can be in different states.

Class SyncData is used to transfer data over network or synchronize the migration process. Synchronization sessions are recognized by session\_id.

It is important to note that, in order to have multi-host migration, one needs shared guest image storage. The simplest case is when the guest images are on an NFS server.

Example:

    class TestMultihostMigration(utils_misc.MultihostMigration):
        def __init__(self, test, params, env):
            super(testMultihostMigration, self).__init__(test, params, env)

        def migration_scenario(self):
            srchost = self.params.get("hosts")[0]
            dsthost = self.params.get("hosts")[1]

            def worker(mig_data):
                vm = env.get_vm("vm1")
                session = vm.wait_for_login(timeout=self.login_timeout)
                session.sendline("nohup dd if=/dev/zero of=/dev/null &")
                session.cmd("killall -0 dd")

            def check_worker(mig_data):
                vm = env.get_vm("vm1")
                session = vm.wait_for_login(timeout=self.login_timeout)
                session.cmd("killall -9 dd")

            # Almost synchronized migration, waiting to end it.
            # Work is started only on first VM.
            self.migrate_wait(["vm1", "vm2"], srchost, dsthost,
                              worker, check_worker)

            # Migration started in different threads.
            # It allows to start multiple migrations simultaneously.
            mig1 = self.migrate(["vm1"], srchost, dsthost,
                                worker, check_worker)
            mig2 = self.migrate(["vm2"], srchost, dsthost)
            mig2.join()
            mig1.join()

    mig = TestMultihostMigration(test, params, env)
    mig.run()

 `before_migration`(*mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration.before_migration "Permalink to this definition")  
Do something right before migration.

Parameters:

**mig\_data** – object with migration data.

 `check_vms_dst`(*mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration.check_vms_dst "Permalink to this definition")  
Check vms after migrate.

Parameters:

**mig\_data** – object with migration data.

 `check_vms_src`(*mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration.check_vms_src "Permalink to this definition")  
Check vms after migrate.

Parameters:

**mig\_data** – object with migration data.

 `cleanup`()[¶](#virttest.utils_test.qemu.migration.MultihostMigration.cleanup "Permalink to this definition")  
Cleanup env after test.

 `master_id`()[¶](#virttest.utils_test.qemu.migration.MultihostMigration.master_id "Permalink to this definition")  

 `migrate`(*vms\_name*, *srchost*, *dsthost*, *start\_work=None*, *check\_work=None*, *params\_append=None*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration.migrate "Permalink to this definition")  
Migrate machine from srchost to dsthost. It executes start\_work on source machine before migration and executes check\_work on dsthost after migration.

Migration execution progress:

    source host                   |   dest host
    --------------------------------------------------------
       prepare guest on both sides of migration
        - start machine and check if machine works
        - synchronize transfer data needed for migration
    --------------------------------------------------------
    start work on source guests   |   wait for migration
    --------------------------------------------------------
                 migrate guest to dest host.
          wait on finish migration synchronization
    --------------------------------------------------------
                                  |   check work on vms
    --------------------------------------------------------
                wait for sync on finish migration

Parameters:

-   **vms\_name** – List of vms.
-   **srchost** – src host id.
-   **dsthost** – dst host id.
-   **start\_work** – Function started before migration.
-   **check\_work** – Function started after migration.
-   **params\_append** – Append params to self.params only for migration.

 `migrate_vms`(*mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration.migrate_vms "Permalink to this definition")  
Migrate vms.

 `migrate_vms_dest`(*mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration.migrate_vms_dest "Permalink to this definition")  
Migrate vms destination. This function is started on dest host during migration.

Parameters:

**mig\_Data** – Data for migration.

 `migrate_vms_src`(*mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration.migrate_vms_src "Permalink to this definition")  
Migrate vms source.

Parameters:

**mig\_Data** – Data for migration.

For change way how machine migrates is necessary re implement this method.

 `migrate_wait`(*vms\_name*, *srchost*, *dsthost*, *start\_work=None*, *check\_work=None*, *params\_append=None*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration.migrate_wait "Permalink to this definition")  
Migrate machine from srchost to dsthost and wait for finish. It executes start\_work on source machine before migration and executes check\_work on dsthost after migration.

Parameters:

-   **vms\_name** – List of vms.
-   **srchost** – src host id.
-   **dsthost** – dst host id.
-   **start\_work** – Function which is started before migration.
-   **check\_work** – Function which is started after done of migration.

 `migration_scenario`()[¶](#virttest.utils_test.qemu.migration.MultihostMigration.migration_scenario "Permalink to this definition")  
Multi Host migration\_scenario is started from method run where the exceptions are checked. It is not necessary to take care of cleaning up after test crash or finish.

 `post_migration`(*vm*, *cancel\_delay*, *mig\_offline*, *dsthost*, *vm\_ports*, *not\_wait\_for\_migration*, *fd*, *mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration.post_migration "Permalink to this definition")  

 `postprocess_env`()[¶](#virttest.utils_test.qemu.migration.MultihostMigration.postprocess_env "Permalink to this definition")  
Kill vms and delete cloned images.

 `prepare_for_migration`(*mig\_data*, *migration\_mode*)[¶](#virttest.utils_test.qemu.migration.MultihostMigration.prepare_for_migration "Permalink to this definition")  
Prepare destination of migration for migration.

Parameters:

-   **mig\_data** – Class with data necessary for migration.
-   **migration\_mode** – Migration mode for prepare machine.

 `preprocess_env`()[¶](#virttest.utils_test.qemu.migration.MultihostMigration.preprocess_env "Permalink to this definition")  
Prepare env to start vms.

 `run`()[¶](#virttest.utils_test.qemu.migration.MultihostMigration.run "Permalink to this definition")  
Start multihost migration scenario. After scenario is finished or if scenario crashed it calls postprocess machines and cleanup env.

 *class*`virttest.utils_test.qemu.migration.``MultihostMigrationExec`(*test*, *params*, *env*, *preprocess\_env=True*)[¶](#virttest.utils_test.qemu.migration.MultihostMigrationExec "Permalink to this definition")  
Bases: [`virttest.utils_test.qemu.migration.MultihostMigration`](#virttest.utils_test.qemu.migration.MultihostMigration "virttest.utils_test.qemu.migration.MultihostMigration")

 `migrate_vms_src`(*mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigrationExec.migrate_vms_src "Permalink to this definition")  
Migrate vms source.

Parameters:

**mig\_Data** – Data for migration.

For change way how machine migrates is necessary re implement this method.

 `migrate_wait`(*vms\_name*, *srchost*, *dsthost*, *start\_work=None*, *check\_work=None*, *params\_append=None*)[¶](#virttest.utils_test.qemu.migration.MultihostMigrationExec.migrate_wait "Permalink to this definition")  

 `post_migration`(*vm*, *cancel\_delay*, *mig\_offline*, *dsthost*, *mig\_exec\_cmd*, *not\_wait\_for\_migration*, *fd*, *mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigrationExec.post_migration "Permalink to this definition")  

 *class*`virttest.utils_test.qemu.migration.``MultihostMigrationFd`(*test*, *params*, *env*, *preprocess\_env=True*)[¶](#virttest.utils_test.qemu.migration.MultihostMigrationFd "Permalink to this definition")  
Bases: [`virttest.utils_test.qemu.migration.MultihostMigration`](#virttest.utils_test.qemu.migration.MultihostMigration "virttest.utils_test.qemu.migration.MultihostMigration")

 `migrate_vms_src`(*mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigrationFd.migrate_vms_src "Permalink to this definition")  
Migrate vms source.

Parameters:

**mig\_Data** – Data for migration.

For change way how machine migrates is necessary re implement this method.

 `migrate_wait`(*vms\_name*, *srchost*, *dsthost*, *start\_work=None*, *check\_work=None*, *params\_append=None*)[¶](#virttest.utils_test.qemu.migration.MultihostMigrationFd.migrate_wait "Permalink to this definition")  

 *class*`virttest.utils_test.qemu.migration.``MultihostMigrationRdma`(*test*, *params*, *env*, *preprocess\_env=True*)[¶](#virttest.utils_test.qemu.migration.MultihostMigrationRdma "Permalink to this definition")  
Bases: [`virttest.utils_test.qemu.migration.MultihostMigration`](#virttest.utils_test.qemu.migration.MultihostMigration "virttest.utils_test.qemu.migration.MultihostMigration")

It is important to note that, in order to have multi-host migration with RDMA, need setup the follow steps on src and dst host: 1. Install some packages: libmlx, infiniband, rdma 2. Create configuration for rdma network card, example:

> \# cat /etc/sysconfig/network-scripts/ifcfg-ib0 DEVICE=ib0 TYPE=InfiniBand ONBOOT=yes NM\_CONTROLLED=no BOOTPROTO=static BROADCAST=192.168.0.255 IPADDR=192.168.0.21 NETMASK=255.255.255.0

1.  Restart related services: network, opensm, rdma

 `migrate_vms_src`(*mig\_data*)[¶](#virttest.utils_test.qemu.migration.MultihostMigrationRdma.migrate_vms_src "Permalink to this definition")  
Migrate vms source.

Parameters:

**mig\_Data** – Data for migration.

For change way how machine migrates is necessary re implement this method.

 `virttest.utils_test.qemu.migration.``get_nic_vendor`(*params*, *cmd*)[¶](#virttest.utils_test.qemu.migration.get_nic_vendor "Permalink to this definition")  
Get host link layer :param params: Dictionary with the test parameters. :param cmd: Command string

 `virttest.utils_test.qemu.migration.``guest_active`(*vm*)[¶](#virttest.utils_test.qemu.migration.guest_active "Permalink to this definition")  

 `virttest.utils_test.qemu.migration.``migrate`(*vm*, *env=None*, *mig\_timeout=3600*, *mig\_protocol='tcp'*, *mig\_cancel=False*, *offline=False*, *stable\_check=False*, *clean=False*, *save\_path=None*, *dest\_host='localhost'*, *mig\_port=None*)[¶](#virttest.utils_test.qemu.migration.migrate "Permalink to this definition")  
Migrate a VM locally and re-register it in the environment.

Parameters:

-   **vm** – The VM to migrate.
-   **env** – The environment dictionary. If omitted, the migrated VM will not be registered.
-   **mig\_timeout** – timeout value for migration.
-   **mig\_protocol** – migration protocol
-   **mig\_cancel** – Test migrate\_cancel or not when protocol is tcp.
-   **dest\_host** – Destination host (defaults to ‘localhost’).
-   **mig\_port** – Port that will be used for migration.

Returns:

The post-migration VM, in case of same host migration, True in case of multi-host migration.

Module contents[¶](#module-virttest.utils_test.qemu "Permalink to this headline")
---------------------------------------------------------------------------------

High-level QEMU test utility functions.

This module is meant to reduce code size by performing common test procedures. Generally, code here should look like test code.

More specifically:  
-   Functions in this module should raise exceptions if things go wrong
-   Functions in this module typically use functions and classes from lower-level modules (e.g. utils\_misc, qemu\_vm, aexpect).
-   Functions in this module should not be used by lower-level modules.
-   Functions in this module should be used in the right context. For example, a function should not be used where it may display misleading or inaccurate info or debug messages.

copyright:

2008-2013 Red Hat Inc.

 *class*`virttest.utils_test.qemu.``GuestSuspend`(*params*, *vm*)[¶](#virttest.utils_test.qemu.GuestSuspend "Permalink to this definition")  
Bases: `object`

Suspend guest, supports both Linux and Windows.

 `SUSPEND_TYPE_DISK`*= 'disk'*[¶](#virttest.utils_test.qemu.GuestSuspend.SUSPEND_TYPE_DISK "Permalink to this definition")  

 `SUSPEND_TYPE_MEM`*= 'mem'*[¶](#virttest.utils_test.qemu.GuestSuspend.SUSPEND_TYPE_MEM "Permalink to this definition")  

 `action_after_suspend`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.action_after_suspend "Permalink to this definition")  

 `action_before_suspend`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.action_before_suspend "Permalink to this definition")  

 `action_during_suspend`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.action_during_suspend "Permalink to this definition")  

 `check_bg_program`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.check_bg_program "Permalink to this definition")  
Make sure the background program is running as expected

 `kill_bg_program`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.kill_bg_program "Permalink to this definition")  

 `resume_guest_disk`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.resume_guest_disk "Permalink to this definition")  

 `resume_guest_mem`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.resume_guest_mem "Permalink to this definition")  

 `setup_bg_program`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.setup_bg_program "Permalink to this definition")  
Start up a program as a flag in guest.

 `start_suspend`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.start_suspend "Permalink to this definition")  

 `verify_guest_down`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.verify_guest_down "Permalink to this definition")  

 `verify_guest_support_suspend`(*\*\*args*)[¶](#virttest.utils_test.qemu.GuestSuspend.verify_guest_support_suspend "Permalink to this definition")  

 `verify_guest_up`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.GuestSuspend.verify_guest_up "Permalink to this definition")  

 *class*`virttest.utils_test.qemu.``MemoryBaseTest`(*test*, *params*, *env*)[¶](#virttest.utils_test.qemu.MemoryBaseTest "Permalink to this definition")  
Bases: `object`

Base class for memory functions.

 `UNIT`*= 'M'*[¶](#virttest.utils_test.qemu.MemoryBaseTest.UNIT "Permalink to this definition")  

 `close_sessions`()[¶](#virttest.utils_test.qemu.MemoryBaseTest.close_sessions "Permalink to this definition")  
Close opening session, better to call it in the end of test.

 *classmethod*`get_guest_free_mem`(*vm*)[¶](#virttest.utils_test.qemu.MemoryBaseTest.get_guest_free_mem "Permalink to this definition")  
Guest OS reported free memory size in MB.

Parameters:

**vm** – VM Object

Returns:

free memory report by guest OS in MB

 *classmethod*`get_guest_total_mem`(*vm*)[¶](#virttest.utils_test.qemu.MemoryBaseTest.get_guest_total_mem "Permalink to this definition")  
Guest OS reported physical memory size in MB.

Parameters:

**vm** – VM object.

Returns:

physical memory report by guest OS in MB

 *classmethod*`get_guest_used_mem`(*vm*)[¶](#virttest.utils_test.qemu.MemoryBaseTest.get_guest_used_mem "Permalink to this definition")  
Guest OS reported used memory size in MB.

Parameters:

**vm** – VM Object

Returns:

used memory report by guest OS in MB

 `get_session`(*vm*)[¶](#virttest.utils_test.qemu.MemoryBaseTest.get_session "Permalink to this definition")  
Get connection to VM.

Parameters:

**vm** – VM object

Returns:

return ShellSession object

 `get_vm_mem`(*vm*)[¶](#virttest.utils_test.qemu.MemoryBaseTest.get_vm_mem "Permalink to this definition")  
Count memory assigned to VM.

Parameters:

**vm** – VM object

Returns:

memory size in MB.

 *classmethod*`normalize_mem_size`(*str\_size*)[¶](#virttest.utils_test.qemu.MemoryBaseTest.normalize_mem_size "Permalink to this definition")  
Convert memory size unit

Parameters:

**str\_size** – memory size string, like: 1GB

Returns:

memory size value in MB

 *class*`virttest.utils_test.qemu.``MemoryHotplugTest`(*test*, *params*, *env*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest "Permalink to this definition")  
Bases: [`virttest.utils_test.qemu.MemoryBaseTest`](#virttest.utils_test.qemu.MemoryBaseTest "virttest.utils_test.qemu.MemoryBaseTest")

Class for memory hotplug/unplug test.

 `check_memory`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest.check_memory "Permalink to this definition")  
Check is guest memory is really match assgined to VM.

Parameters:

**vm** – VM object, get VM object from env if vm is None.

 `get_all_memorys`(*vm*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest.get_all_memorys "Permalink to this definition")  
Get all memorys detected in guest OS

 `get_mem_addr`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest.get_mem_addr "Permalink to this definition")  
Get guest memory address from qemu monitor

Parameters:

-   **vm** – VM object
-   **qid** – memory device qid

 `get_memory_state`(*vm*, *memory*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest.get_memory_state "Permalink to this definition")  
Get memorys state in guest OS

 `get_offline_memorys`(*vm*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest.get_offline_memorys "Permalink to this definition")  
Get unusable memory in guest OS

 `hotplug_memory`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest.hotplug_memory "Permalink to this definition")  
Hotplug dimm device with memory backend

Parameters:

-   **vm** – VM object
-   **name** – memory device name

 `memory_operate`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest.memory_operate "Permalink to this definition")  

 `unplug_memory`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest.unplug_memory "Permalink to this definition")  
Unplug memory device step 1, unplug memory object step 2, unplug dimm device

Parameters:

-   **vm** – VM object
-   **name** – memory device name

 `update_vm_after_hotplug`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest.update_vm_after_hotplug "Permalink to this definition")  
Update VM params to ensure hotpluged devices exist in guest.

Parameters:

-   **vm** – VM object
-   **dev** – Qdevice object.

 `update_vm_after_unplug`(*\*args*, *\*\*kwargs*)[¶](#virttest.utils_test.qemu.MemoryHotplugTest.update_vm_after_unplug "Permalink to this definition")  
Update VM params object after unplug memory devices.

Parameters:

-   **vm** – VM object
-   **dev** – Qdevice object

 `virttest.utils_test.qemu.``clear_win_driver_verifier`(*driver*, *vm*, *timeout=300*)[¶](#virttest.utils_test.qemu.clear_win_driver_verifier "Permalink to this definition")  
Clear the driver verifier in windows guest.

Parameters:

-   **driver** – The driver need to clear
-   **vm** – VM object.
-   **timeout** – Timeout in seconds.

 `virttest.utils_test.qemu.``get_nic_vendor`(*params*, *cmd*)[¶](#virttest.utils_test.qemu.get_nic_vendor "Permalink to this definition")  
Get host link layer

Parameters:

-   **params** – Dictionary with the test parameters.
-   **cmd** – Command string

 `virttest.utils_test.qemu.``get_numa_status`(*numa\_node\_info*, *qemu\_pid*, *debug=True*)[¶](#virttest.utils_test.qemu.get_numa_status "Permalink to this definition")  
Get the qemu process memory use status and the cpu list in each node.

Parameters:

-   **numa\_node\_info** (*string*) – Host numa node information
-   **qemu\_pid** – process id of qemu
-   **debug** (*bool*) – Print the debug info or not

Returns:

memory and cpu list in each node

Return type:

tuple

 `virttest.utils_test.qemu.``guest_active`(*vm*)[¶](#virttest.utils_test.qemu.guest_active "Permalink to this definition")  

 `virttest.utils_test.qemu.``pin_vm_threads`(*vm*, *node*)[¶](#virttest.utils_test.qemu.pin_vm_threads "Permalink to this definition")  
Pin VM threads to single cpu of a numa node

Parameters:

-   **vm** – VM object
-   **node** – NumaNode object

 `virttest.utils_test.qemu.``setup_runlevel`(*params*, *session*)[¶](#virttest.utils_test.qemu.setup_runlevel "Permalink to this definition")  
Setup the runlevel in guest.

Parameters:

-   **params** – Dictionary with the test parameters.
-   **session** – VM session.

### [Table Of Contents](../index.html)

-   [virttest.utils\_test.qemu package](#)
    -   [Submodules](#submodules)
    -   [virttest.utils\_test.qemu.migration module](#module-virttest.utils_test.qemu.migration)
    -   [Module contents](#module-virttest.utils_test.qemu)

#### Previous topic

[virttest.utils\_test package](virttest.utils_test.html "previous chapter")

#### Next topic

[Cartesian Config](../cartesian/index.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.utils_test.qemu.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](../cartesian/index.html "Cartesian Config") |
-   [previous](virttest.utils_test.html "virttest.utils_test package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.utils\_test package](virttest.utils_test.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
