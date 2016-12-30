### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.staging.backports.html "virttest.staging.backports package") |
-   [previous](virttest.remote_commander.html "virttest.remote_commander package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

virttest.staging package[¶](#virttest-staging-package "Permalink to this headline")
===================================================================================

Subpackages[¶](#subpackages "Permalink to this headline")
---------------------------------------------------------

-   [virttest.staging.backports package](virttest.staging.backports.html)
    -   [Subpackages](virttest.staging.backports.html#subpackages)
        -   [virttest.staging.backports.collections package](virttest.staging.backports.collections.html)
            -   [Submodules](virttest.staging.backports.collections.html#submodules)
            -   [virttest.staging.backports.collections.OrderedDict module](virttest.staging.backports.collections.html#module-virttest.staging.backports.collections.OrderedDict)
            -   [virttest.staging.backports.collections.defaultdict module](virttest.staging.backports.collections.html#module-virttest.staging.backports.collections.defaultdict)
            -   [virttest.staging.backports.collections.namedtuple module](virttest.staging.backports.collections.html#module-virttest.staging.backports.collections.namedtuple)
            -   [Module contents](virttest.staging.backports.collections.html#module-virttest.staging.backports.collections)
        -   [virttest.staging.backports.simplejson package](virttest.staging.backports.simplejson.html)
            -   [Submodules](virttest.staging.backports.simplejson.html#submodules)
            -   [virttest.staging.backports.simplejson.decoder module](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson.decoder)
            -   [virttest.staging.backports.simplejson.encoder module](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson.encoder)
            -   [virttest.staging.backports.simplejson.ordered\_dict module](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson.ordered_dict)
            -   [virttest.staging.backports.simplejson.scanner module](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson.scanner)
            -   [virttest.staging.backports.simplejson.tool module](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson.tool)
            -   [Module contents](virttest.staging.backports.simplejson.html#module-virttest.staging.backports.simplejson)
    -   [Module contents](virttest.staging.backports.html#module-virttest.staging.backports)

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.staging.lv\_utils module[¶](#module-virttest.staging.lv_utils "Permalink to this headline")
----------------------------------------------------------------------------------------------------

Utilities to create logical volumes or take snapshots of existing ones.

author:

Plamen Dimitrov

copyright:

Intra2net AG 2012

license:

GPL v2

param vg\_name:

Name of the volume group.

param lv\_name:

Name of the logical volume.

param lv\_size:

Size of the logical volume as string in the form “\#G” (for example 30G).

param lv\_snapshot\_name:

 

Name of the snapshot with origin the logical volume.

param lv\_snapshot\_size:

 

Size of the snapshot with origin the logical volume also as “\#G”.

param ramdisk\_vg\_size:

 

Size of the ramdisk virtual group.

param ramdisk\_basedir:

 

Base directory for the ramdisk sparse file.

param ramdisk\_sparse\_filename:

 

Name of the ramdisk sparse file.

Sample ramdisk params:

    ramdisk_vg_size = "40000"
    ramdisk_basedir = "/tmp"
    ramdisk_sparse_filename = "virtual_hdd"

Sample general params:

    vg_name='autotest_vg',
    lv_name='autotest_lv',
    lv_size='1G',
    lv_snapshot_name='autotest_sn',
    lv_snapshot_size='1G'

The ramdisk volume group size is in MB.

 `virttest.staging.lv_utils.``lv_check`(*vg\_name*, *lv\_name*)[¶](#virttest.staging.lv_utils.lv_check "Permalink to this definition")  
Check whether provided logical volume exists.

 `virttest.staging.lv_utils.``vg_check`(*vg\_name*)[¶](#virttest.staging.lv_utils.vg_check "Permalink to this definition")  
Check whether provided volume group exists.

 `virttest.staging.lv_utils.``vg_list`()[¶](#virttest.staging.lv_utils.vg_list "Permalink to this definition")  
List available volume groups.

 `virttest.staging.lv_utils.``vg_ramdisk_cleanup`(*ramdisk\_filename*, *vg\_ramdisk\_dir*, *vg\_name*, *loop\_device*)[¶](#virttest.staging.lv_utils.vg_ramdisk_cleanup "Permalink to this definition")  
Inline cleanup function in case of test error.

virttest.staging.service module[¶](#module-virttest.staging.service "Permalink to this headline")
-------------------------------------------------------------------------------------------------

 *class*`virttest.staging.service.``Factory`[¶](#virttest.staging.service.Factory "Permalink to this definition")  
Bases: `object`

Class to create different kinds of ServiceManager. The all interfaces to create manager are staticmethod, so we do not have to create an instance of factory when create manager.

-   GenericServiceManager:  
    -   Interface: create\_generic\_service()

    -   Description: Object to manage the all services(lldp, sshd and so on).  
        You can list the all services by GenericServiceManager.list(). And you can operate any service by passing the service name, such as GenericServiceManager.start(“sshd”).

        Example: \# Get the system service manager service\_manager = Factory.create\_generic\_service()

        \# Stating service/unit “sshd” service\_manager.start(“sshd”)

        \# Getting a list of available units units = service\_manager.list()

-   SpecificServiceManager:  
    -   interface: create\_specific\_service(service\_name)

    -   description: Object to manage specific service(such as sshd). You can  
        not operate the other services nor list the all information on this host.

        \# Get the specific service manager for sshd sshd = Factory.create\_specific\_service(“sshd”) sshd.start() sshd.stop()

After all, there is an unified interface to create both of them, create\_service(service\_name=None).

If we pass a service\_name to it, it will return a SpecificServiceManager, otherwise, it will return GenericServiceManager.

 *class*`FactoryHelper`(*run=\<function run at 0x55457d0\>*)[¶](#virttest.staging.service.Factory.FactoryHelper "Permalink to this definition")  
Bases: `object`

Internal class to help create service manager.

Provide some functions to auto detect system type. And auto create command\_generator and result\_parser.

Init a helper to create service manager.

Parameters:

**run** – Funtion to run command.

Type:

process.run-like function.

 `get_generic_service_command_generator`()[¶](#virttest.staging.service.Factory.FactoryHelper.get_generic_service_command_generator "Permalink to this definition")  
Lazy initializer for ServiceCommandGenerator using the auto-detect init command.

Returns:

ServiceCommandGenerator for the current init command.

Return type:

\_ServiceCommandGenerator

 `get_generic_service_manager_type`()[¶](#virttest.staging.service.Factory.FactoryHelper.get_generic_service_manager_type "Permalink to this definition")  
Get the ServiceManager type using the auto-detect init command.

Returns:

Subclass type of \_GenericServiceManager from the current init command.

Return type:

\_SysVInitServiceManager or \_SystemdServiceManager.

 `get_generic_service_result_parser`()[¶](#virttest.staging.service.Factory.FactoryHelper.get_generic_service_result_parser "Permalink to this definition")  
Get the ServiceResultParser using the auto-detect init command.

Returns:

ServiceResultParser fro the current init command.

Return type:

\_ServiceResultParser

 `get_name_of_init`()[¶](#virttest.staging.service.Factory.FactoryHelper.get_name_of_init "Permalink to this definition")  
Internal function to determine what executable is PID 1, :return: executable name for PID 1, aka init :rtype: str

 `get_specific_service_command_generator`()[¶](#virttest.staging.service.Factory.FactoryHelper.get_specific_service_command_generator "Permalink to this definition")  
Create a class that will create partial functions that generate commands for the current init command.

    lldpad = SpecificServiceManager("lldpad",
                 auto_create_specific_service_command_generator())
    lldpad.start()
    lldpad.stop()

Returns:

A ServiceCommandGenerator for the auto-detected init command.

Return type:

\_ServiceCommandGenerator

 `get_specific_service_result_parser`()[¶](#virttest.staging.service.Factory.FactoryHelper.get_specific_service_result_parser "Permalink to this definition")  
Create a class that will create partial functions that generate result\_parser for the current init command.

Returns:

A ServiceResultParser for the auto-detected init command.

Return type:

\_ServiceResultParser

 *static*`Factory.``create_generic_service`(*run=\<function run at 0x55457d0\>*)[¶](#virttest.staging.service.Factory.create_generic_service "Permalink to this definition")  
Detect which init program is being used, init or systemd and return a class with methods to start/stop services.

    # Get the system service manager
    service_manager = Factory.create_generic_service()

    # Stating service/unit "sshd"
    service_manager.start("sshd")

    # Getting a list of available units
    units = service_manager.list()

    # Disabling and stopping a list of services
    services_to_disable = ['ntpd', 'httpd']
    for s in services_to_disable:
        service_manager.disable(s)
        service_manager.stop(s)

Returns:

SysVInitServiceManager or SystemdServiceManager

Return type:

\_GenericServiceManager

 *static*`Factory.``create_service`(*service\_name=None*, *run=\<function run at 0x55457d0\>*)[¶](#virttest.staging.service.Factory.create_service "Permalink to this definition")  
\# Unified interface for generic and specific service manager.

Returns:

\_SpecificServiceManager if service\_name is not None, \_GenericServiceManager if service\_name is None.

 *static*`Factory.``create_specific_service`(*service\_name*, *run=\<function run at 0x55457d0\>*)[¶](#virttest.staging.service.Factory.create_specific_service "Permalink to this definition")  
\# Get the specific service manager for sshd sshd = Factory.create\_specific\_service(“sshd”) sshd.start() sshd.stop() sshd.reload() sshd.restart() sshd.condrestart() sshd.status() sshd.enable() sshd.disable() sshd.is\_enabled()

Parameters:

**service\_name** (*str*) – systemd unit or init.d service to manager

Returns:

SpecificServiceManager that has start/stop methods

Return type:

\_SpecificServiceManager

 `virttest.staging.service.``convert_systemd_target_to_runlevel`(*target*)[¶](#virttest.staging.service.convert_systemd_target_to_runlevel "Permalink to this definition")  
Convert systemd target to runlevel.

Parameters:

**target** (*str*) – systemd target

Returns:

sys\_v runlevel

Return type:

str

Raises:

**ValueError** – when systemd target is unknown

 `virttest.staging.service.``convert_sysv_runlevel`(*level*)[¶](#virttest.staging.service.convert_sysv_runlevel "Permalink to this definition")  
Convert runlevel to systemd target.

Parameters:

**level** (*str**or**int*) – sys\_v runlevel

Returns:

systemd target

Return type:

str

Raises:

**ValueError** – when runlevel is unknown

 `virttest.staging.service.``raw_status_parser`(*cmdResult=None*)[¶](#virttest.staging.service.raw_status_parser "Permalink to this definition")  
Just return the result of service sub-command.

 `virttest.staging.service.``systemd_command_generator`(*command*)[¶](#virttest.staging.service.systemd_command_generator "Permalink to this definition")  
Generate list of command line argument strings for systemctl. One argument per string for compatibility Popen

WARNING: If systemctl detects that it is running on a tty it will use color, pipe to \$PAGER, change column sizes and not truncate unit names. Use –no-pager to suppress pager output, or set PAGER=cat in the environment. You may need to take other steps to suppress color output. See [https://bugzilla.redhat.com/show\_bug.cgi?id=713567](https://bugzilla.redhat.com/show_bug.cgi?id=713567)

Parameters:

**command** (*str*) – start,stop,restart, etc.

Returns:

list of command and arguments to pass to process.run or similar functions

Return type:

builtin.list

 `virttest.staging.service.``systemd_list_parser`(*cmdResult=None*)[¶](#virttest.staging.service.systemd_list_parser "Permalink to this definition")  
Parse method for service sub-command list.

:return in form of dict-like, including service name, status and so on

For example:

    {"sshd": "enabled",
     "vsftpd": "disabled",
     "systemd-sysctl": "static",
     ...
    }

 `virttest.staging.service.``systemd_result_parser`(*command*)[¶](#virttest.staging.service.systemd_result_parser "Permalink to this definition")  
Parse results for systemd style commands.

Parameters:

**command** – service sub-command(string).

Returns:

depends on sub-command.

 `virttest.staging.service.``systemd_status_parser`(*cmdResult=None*)[¶](#virttest.staging.service.systemd_status_parser "Permalink to this definition")  
Parse method for service sub-command status.

:return True : if status is active(running). :return False : if status is stopped. :return None : if status is un-loaded.

 `virttest.staging.service.``sysvinit_command_generator`(*command*)[¶](#virttest.staging.service.sysvinit_command_generator "Permalink to this definition")  
Generate lists of command arguments for sys\_v style inits.

Parameters:

**command** (*str*) – start,stop,restart, etc.

Returns:

list of commands to pass to process.run or similar function

Return type:

builtin.list

 `virttest.staging.service.``sysvinit_list_parser`(*cmdResult=None*)[¶](#virttest.staging.service.sysvinit_list_parser "Permalink to this definition")  
Parse method for service sub-command list.

:return in form of dict-like, including service name, status and so on

For example:

    {"sshd":   {0: 'off', 1: 'off', 2: 'off', ..., 6: 'off'},
     "vsftpd": {0: 'off', 1: 'off', 2: 'off', ..., 6: 'off'},
     "xinetd": {'discard-dgram:': 'off', 'rsync:': 'on',...},
     ...
    }

 `virttest.staging.service.``sysvinit_result_parser`(*command*)[¶](#virttest.staging.service.sysvinit_result_parser "Permalink to this definition")  
Parse results for sys\_v style commands.

Parameters:

**command** – service sub-command(string).

Returns:

depends on sub-command.

 `virttest.staging.service.``sysvinit_status_parser`(*cmdResult=None*)[¶](#virttest.staging.service.sysvinit_status_parser "Permalink to this definition")  
Parse method for service sub-command status.

:return True : if status is running or active. :return False : if status is stopped. :return None : if status is unrecognized.

virttest.staging.utils\_cgroup module[¶](#module-virttest.staging.utils_cgroup "Permalink to this headline")
------------------------------------------------------------------------------------------------------------

Helpers for cgroup testing.

copyright:

2011 Red Hat Inc.

author:

Lukas Doktor \<[ldoktor@redhat.com](mailto:ldoktor%40redhat.com)\>

 *class*`virttest.staging.utils_cgroup.``CgconfigService`[¶](#virttest.staging.utils_cgroup.CgconfigService "Permalink to this definition")  
Bases: `object`

Cgconfig service class.

 `cgconfig_condrestart`()[¶](#virttest.staging.utils_cgroup.CgconfigService.cgconfig_condrestart "Permalink to this definition")  
Condrestart cgconfig service

 `cgconfig_is_running`()[¶](#virttest.staging.utils_cgroup.CgconfigService.cgconfig_is_running "Permalink to this definition")  
Check cgconfig service status

 `cgconfig_restart`()[¶](#virttest.staging.utils_cgroup.CgconfigService.cgconfig_restart "Permalink to this definition")  
Restart cgconfig service

 `cgconfig_start`()[¶](#virttest.staging.utils_cgroup.CgconfigService.cgconfig_start "Permalink to this definition")  
Sart cgconfig service

 `cgconfig_stop`()[¶](#virttest.staging.utils_cgroup.CgconfigService.cgconfig_stop "Permalink to this definition")  
Sop cgconfig service

 *class*`virttest.staging.utils_cgroup.``Cgroup`(*module*, *\_client*)[¶](#virttest.staging.utils_cgroup.Cgroup "Permalink to this definition")  
Bases: `object`

Cgroup handling class.

Constructor :param module: Name of the cgroup module :param \_client: Test script pwd + name

 `cgclassify_cgroup`(*pid*, *cgroup*)[¶](#virttest.staging.utils_cgroup.Cgroup.cgclassify_cgroup "Permalink to this definition")  
Classify pid into cgroup

Parameters:

-   **pid** – pid of the process
-   **cgroup** – cgroup name

 `cgdelete_all_cgroups`()[¶](#virttest.staging.utils_cgroup.Cgroup.cgdelete_all_cgroups "Permalink to this definition")  
Delete all cgroups in the module

 `cgdelete_cgroup`(*cgroup*, *recursive=False*)[¶](#virttest.staging.utils_cgroup.Cgroup.cgdelete_cgroup "Permalink to this definition")  
Delete desired cgroup.

Params cgroup:

desired cgroup

Params force:

If true, sub cgroup can be deleted with parent cgroup

 `cgexec`(*cgroup*, *cmd*, *args=''*)[¶](#virttest.staging.utils_cgroup.Cgroup.cgexec "Permalink to this definition")  
Execute command in desired cgroup

Parameters:

-   **cgroup** – Desired cgroup
-   **cmd** – Executed command
-   **args** – Executed command’s parameters

 `cgset_property`(*prop*, *value*, *pwd=None*, *check=True*, *checkprop=None*)[¶](#virttest.staging.utils_cgroup.Cgroup.cgset_property "Permalink to this definition")  
Sets the property value by cgset command

Parameters:

-   **prop** – property name (file)
-   **value** – desired value
-   **pwd** – cgroup directory
-   **check** – check the value after setup / override checking value
-   **checkprop** – override prop when checking the value

 `get_all_cgroups`()[¶](#virttest.staging.utils_cgroup.Cgroup.get_all_cgroups "Permalink to this definition")  
Get all sub cgroups in this controller

 `get_cgroup_index`(*cgroup*)[¶](#virttest.staging.utils_cgroup.Cgroup.get_cgroup_index "Permalink to this definition")  
Get cgroup’s index in cgroups

Parameters:

**cgroup** – cgroup name

Returns:

index of cgroup

 `get_cgroup_name`(*pwd=None*)[¶](#virttest.staging.utils_cgroup.Cgroup.get_cgroup_name "Permalink to this definition")  
Get cgroup’s name

Parameters:

**pwd** – cgroup name

Returns:

cgroup’s name

 `get_pids`(*pwd=None*)[¶](#virttest.staging.utils_cgroup.Cgroup.get_pids "Permalink to this definition")  
Get all pids in cgroup

Params:

pwd: cgroup directory

Returns:

all pids(list)

 `get_property`(*prop*, *pwd=None*)[¶](#virttest.staging.utils_cgroup.Cgroup.get_property "Permalink to this definition")  
Gets the property value :param prop: property name (file) :param pwd: cgroup directory :return: [] values or None when FAILED

 `initialize`(*modules*)[¶](#virttest.staging.utils_cgroup.Cgroup.initialize "Permalink to this definition")  
Initializes object for use.

Parameters:

**modules** – Array of all available cgroup modules.

 `is_cgroup`(*pid*, *pwd*)[¶](#virttest.staging.utils_cgroup.Cgroup.is_cgroup "Permalink to this definition")  
Checks if the ‘pid’ process is in ‘pwd’ cgroup :param pid: pid of the process :param pwd: cgroup directory :return: 0 when is ‘pwd’ member

 `is_root_cgroup`(*pid*)[¶](#virttest.staging.utils_cgroup.Cgroup.is_root_cgroup "Permalink to this definition")  
Checks if the ‘pid’ process is in root cgroup (WO cgroup) :param pid: pid of the process :return: 0 when is ‘root’ member

 `mk_cgroup`(*pwd=None*, *cgroup=None*)[¶](#virttest.staging.utils_cgroup.Cgroup.mk_cgroup "Permalink to this definition")  
Creates new temporary cgroup :param pwd: where to create this cgroup (default: self.root) :param cgroup: desired cgroup name :return: last cgroup index

 `mk_cgroup_cgcreate`(*pwd=None*, *cgroup=None*)[¶](#virttest.staging.utils_cgroup.Cgroup.mk_cgroup_cgcreate "Permalink to this definition")  
Make a cgroup by executing the cgcreate command

Params:

cgroup: name of the cgroup to be created

Returns:

last cgroup index

 `rm_cgroup`(*pwd*)[¶](#virttest.staging.utils_cgroup.Cgroup.rm_cgroup "Permalink to this definition")  
Removes cgroup.

Parameters:

**pwd** – cgroup directory.

 `set_cgroup`(*pid*, *pwd=None*)[¶](#virttest.staging.utils_cgroup.Cgroup.set_cgroup "Permalink to this definition")  
Sets cgroup membership :param pid: pid of the process :param pwd: cgroup directory

 `set_property`(*prop*, *value*, *pwd=None*, *check=True*, *checkprop=None*)[¶](#virttest.staging.utils_cgroup.Cgroup.set_property "Permalink to this definition")  
Sets the property value :param prop: property name (file) :param value: desired value :param pwd: cgroup directory :param check: check the value after setup / override checking value :param checkprop: override prop when checking the value

 `set_property_h`(*prop*, *value*, *pwd=None*, *check=True*, *checkprop=None*)[¶](#virttest.staging.utils_cgroup.Cgroup.set_property_h "Permalink to this definition")  
Sets the one-line property value concerning the K,M,G postfix :param prop: property name (file) :param value: desired value :param pwd: cgroup directory :param check: check the value after setup / override checking value :param checkprop: override prop when checking the value

 `set_root_cgroup`(*pid*)[¶](#virttest.staging.utils_cgroup.Cgroup.set_root_cgroup "Permalink to this definition")  
Resets the cgroup membership (sets to root) :param pid: pid of the process :return: 0 when PASSED

 `smoke_test`()[¶](#virttest.staging.utils_cgroup.Cgroup.smoke_test "Permalink to this definition")  
Smoke test Module independent basic tests

 `test`(*cmd*)[¶](#virttest.staging.utils_cgroup.Cgroup.test "Permalink to this definition")  
Executes cgroup\_client.py with cmd parameter.

Parameters:

**cmd** – command to be executed

Returns:

subprocess.Popen() process

 *class*`virttest.staging.utils_cgroup.``CgroupModules`(*mountdir=None*)[¶](#virttest.staging.utils_cgroup.CgroupModules "Permalink to this definition")  
Bases: `object`

Handles the list of different cgroup filesystems.

 `get_pwd`(*module*)[¶](#virttest.staging.utils_cgroup.CgroupModules.get_pwd "Permalink to this definition")  
Returns the mount directory of ‘module’ :param module: desired module (memory, ...) :return: mount directory of ‘module’ or None

 `init`(*\_modules*)[¶](#virttest.staging.utils_cgroup.CgroupModules.init "Permalink to this definition")  
Checks the mounted modules and if necessary mounts them into tmp mountdir.

Parameters:

**\_modules** – Desired modules.’memory’,’cpu,cpuset’...

Returns:

Number of initialized modules.

 `virttest.staging.utils_cgroup.``all_cgroup_delete`()[¶](#virttest.staging.utils_cgroup.all_cgroup_delete "Permalink to this definition")  
Clear all cgroups in system

 `virttest.staging.utils_cgroup.``get_all_controllers`()[¶](#virttest.staging.utils_cgroup.get_all_controllers "Permalink to this definition")  
Get all controllers used in system

Returns:

all used controllers(controller\_list)

 `virttest.staging.utils_cgroup.``get_cgroup_mountpoint`(*controller*, *mount\_file='/proc/mounts'*)[¶](#virttest.staging.utils_cgroup.get_cgroup_mountpoint "Permalink to this definition")  
Get desired controller’s mountpoint

Parameters:

-   **controller** – Desired controller
-   **mount\_file** – Name of file contains mounting information, in most cases this are not need to be set.

Returns:

controller’s mountpoint

Raise:

TestError when contoller doesn’t exist in mount table

 `virttest.staging.utils_cgroup.``get_load_per_cpu`(*\_stats=None*)[¶](#virttest.staging.utils_cgroup.get_load_per_cpu "Permalink to this definition")  
Gather load per cpu from /proc/stat :param \_stats: previous values :return: list of diff/absolute values of CPU times [SUM, CPU1, CPU2, ...]

 `virttest.staging.utils_cgroup.``resolve_task_cgroup_path`(*pid*, *controller*)[¶](#virttest.staging.utils_cgroup.resolve_task_cgroup_path "Permalink to this definition")  
Resolving cgroup mount path of a particular task

Params:

pid : process id of a task for which the cgroup path required

Params:

controller: takes one of the controller names in controller list

Returns:

resolved path for cgroup controllers of a given pid

virttest.staging.utils\_koji module[¶](#module-virttest.staging.utils_koji "Permalink to this headline")
--------------------------------------------------------------------------------------------------------

 *class*`virttest.staging.utils_koji.``KojiClient`(*cmd=None*)[¶](#virttest.staging.utils_koji.KojiClient "Permalink to this definition")  
Bases: `object`

Stablishes a connection with the build system, either koji or brew.

This class provides convenience methods to retrieve information on packages and the packages themselves hosted on the build system. Packages should be specified in the KojiPgkSpec syntax.

Verifies whether the system has koji or brew installed, then loads the configuration file that will be used to download the files.

Parameters:

**cmd** (*string*) – Optional command name, either ‘brew’ or ‘koji’. If not set, get\_default\_command() is used and to look for one of them.

Raise:

ValueError

 `CMD_LOOKUP_ORDER`*= ['/usr/bin/brew', '/usr/bin/koji']*[¶](#virttest.staging.utils_koji.KojiClient.CMD_LOOKUP_ORDER "Permalink to this definition")  

 `CONFIG_MAP`*= {'/usr/bin/brew': '/etc/brewkoji.conf', '/usr/bin/koji': '/etc/koji.conf'}*[¶](#virttest.staging.utils_koji.KojiClient.CONFIG_MAP "Permalink to this definition")  

 `RETRY_STEP`*= 3*[¶](#virttest.staging.utils_koji.KojiClient.RETRY_STEP "Permalink to this definition")  

 `RETRY_TIMEOUT`*= 30*[¶](#virttest.staging.utils_koji.KojiClient.RETRY_TIMEOUT "Permalink to this definition")  

 `get_default_command`()[¶](#virttest.staging.utils_koji.KojiClient.get_default_command "Permalink to this definition")  
Looks up for koji or brew “binaries” on the system

Systems with plain koji usually don’t have a brew cmd, while systems with koji, have *both* koji and brew utilities. So we look for brew first, and if found, we consider that the system is configured for brew. If not, we consider this is a system with plain koji.

Returns:

either koji or brew command line executable path, or None

 `get_pkg_base_url`()[¶](#virttest.staging.utils_koji.KojiClient.get_pkg_base_url "Permalink to this definition")  
Gets the base url for packages in Koji

 `get_pkg_info`(*pkg*)[¶](#virttest.staging.utils_koji.KojiClient.get_pkg_info "Permalink to this definition")  
Returns information from Koji on the package

Parameters:

**pkg** ([*KojiPkgSpec*](#virttest.staging.utils_koji.KojiPkgSpec "virttest.staging.utils_koji.KojiPkgSpec")) – information about the package, as a KojiPkgSpec instance

Returns:

information from Koji about the specified package

 `get_pkg_rpm_file_names`(*pkg*, *arch=None*)[¶](#virttest.staging.utils_koji.KojiClient.get_pkg_rpm_file_names "Permalink to this definition")  
Gets the file names for the RPM packages specified in pkg

Parameters:

-   **pkg** ([*KojiPkgSpec*](#virttest.staging.utils_koji.KojiPkgSpec "virttest.staging.utils_koji.KojiPkgSpec")) – a package specification
-   **arch** (*string*) – packages built for this architecture, but also including architecture independent (noarch) packages

 `get_pkg_rpm_info`(*pkg*, *arch=None*)[¶](#virttest.staging.utils_koji.KojiClient.get_pkg_rpm_info "Permalink to this definition")  
Returns a list of information on the RPM packages found on koji

Parameters:

-   **pkg** ([*KojiPkgSpec*](#virttest.staging.utils_koji.KojiPkgSpec "virttest.staging.utils_koji.KojiPkgSpec")) – a package specification
-   **arch** (*string*) – packages built for this architecture, but also including architecture independent (noarch) packages

 `get_pkg_rpm_names`(*pkg*, *arch=None*)[¶](#virttest.staging.utils_koji.KojiClient.get_pkg_rpm_names "Permalink to this definition")  
Gets the names for the RPM packages specified in pkg

Parameters:

-   **pkg** ([*KojiPkgSpec*](#virttest.staging.utils_koji.KojiPkgSpec "virttest.staging.utils_koji.KojiPkgSpec")) – a package specification
-   **arch** (*string*) – packages built for this architecture, but also including architecture independent (noarch) packages

 `get_pkg_urls`(*pkg*, *arch=None*)[¶](#virttest.staging.utils_koji.KojiClient.get_pkg_urls "Permalink to this definition")  
Gets the urls for the packages specified in pkg

Parameters:

-   **pkg** ([*KojiPkgSpec*](#virttest.staging.utils_koji.KojiPkgSpec "virttest.staging.utils_koji.KojiPkgSpec")) – a package specification
-   **arch** (*string*) – packages built for this architecture, but also including architecture independent (noarch) packages

 `get_pkgs`(*pkg*, *dst\_dir*, *arch=None*)[¶](#virttest.staging.utils_koji.KojiClient.get_pkgs "Permalink to this definition")  
Download the packages

Parameters:

-   **pkg** ([*KojiPkgSpec*](#virttest.staging.utils_koji.KojiPkgSpec "virttest.staging.utils_koji.KojiPkgSpec")) – a package specification
-   **dst\_dir** (*string*) – the destination directory, where the downloaded packages will be saved on
-   **arch** (*string*) – packages built for this architecture, but also including architecture independent (noarch) packages

 `get_scratch_base_url`()[¶](#virttest.staging.utils_koji.KojiClient.get_scratch_base_url "Permalink to this definition")  
Gets the base url for scratch builds in Koji

 `get_scratch_pkg_urls`(*pkg*, *arch=None*)[¶](#virttest.staging.utils_koji.KojiClient.get_scratch_pkg_urls "Permalink to this definition")  
Gets the urls for the scratch packages specified in pkg

Parameters:

-   **pkg** ([*KojiScratchPkgSpec*](#virttest.staging.utils_koji.KojiScratchPkgSpec "virttest.staging.utils_koji.KojiScratchPkgSpec")) – a scratch package specification
-   **arch** (*string*) – packages built for this architecture, but also including architecture independent (noarch) packages

 `get_scratch_pkgs`(*pkg*, *dst\_dir*, *arch=None*)[¶](#virttest.staging.utils_koji.KojiClient.get_scratch_pkgs "Permalink to this definition")  
Download the packages from a scratch build

Parameters:

-   **pkg** ([*KojiScratchPkgSpec*](#virttest.staging.utils_koji.KojiScratchPkgSpec "virttest.staging.utils_koji.KojiScratchPkgSpec")) – a scratch package specification
-   **dst\_dir** (*string*) – the destination directory, where the downloaded packages will be saved on
-   **arch** (*string*) – packages built for this architecture, but also including architecture independent (noarch) packages

 `get_session_options`()[¶](#virttest.staging.utils_koji.KojiClient.get_session_options "Permalink to this definition")  
Filter only options necessary for setting up a cobbler client session

Returns:

only the options used for session setup

 `is_command_valid`()[¶](#virttest.staging.utils_koji.KojiClient.is_command_valid "Permalink to this definition")  
Checks if the currently set koji command is valid

Returns:

True or False

 `is_config_valid`()[¶](#virttest.staging.utils_koji.KojiClient.is_config_valid "Permalink to this definition")  
Checks if the currently set koji configuration is valid

Returns:

True or False

 `is_pkg_spec_build_valid`(*pkg*)[¶](#virttest.staging.utils_koji.KojiClient.is_pkg_spec_build_valid "Permalink to this definition")  
Checks if build is valid on Koji

Parameters:

**pkg** – a Pkg instance

 `is_pkg_spec_tag_valid`(*pkg*)[¶](#virttest.staging.utils_koji.KojiClient.is_pkg_spec_tag_valid "Permalink to this definition")  
Checks if tag is valid on Koji

Parameters:

**pkg** ([*KojiPkgSpec*](#virttest.staging.utils_koji.KojiPkgSpec "virttest.staging.utils_koji.KojiPkgSpec")) – a package specification

 `is_pkg_valid`(*pkg*)[¶](#virttest.staging.utils_koji.KojiClient.is_pkg_valid "Permalink to this definition")  
Checks if this package is altogether valid on Koji

This verifies if the build or tag specified in the package specification actually exist on the Koji server

Returns:

True or False

 `read_config`(*check\_is\_valid=True*)[¶](#virttest.staging.utils_koji.KojiClient.read_config "Permalink to this definition")  
Reads options from the Koji configuration file

By default it checks if the koji configuration is valid

Parameters:

**check\_valid** (*boolean*) – whether to include a check on the configuration

Raise:

ValueError

Returns:

None

 *class*`virttest.staging.utils_koji.``KojiDirIndexParser`[¶](#virttest.staging.utils_koji.KojiDirIndexParser "Permalink to this definition")  
Bases: `HTMLParser.HTMLParser`

Parser for HTML directory index pages, specialized to look for RPM links

Initializes a new KojiDirListParser instance

 `handle_starttag`(*tag*, *attrs*)[¶](#virttest.staging.utils_koji.KojiDirIndexParser.handle_starttag "Permalink to this definition")  
Handle tags during the parsing

This just looks for links (‘a’ tags) for files ending in .rpm

 *exception*`virttest.staging.utils_koji.``KojiDownloadError`(*url*, *timeout*, *last\_error*)[¶](#virttest.staging.utils_koji.KojiDownloadError "Permalink to this definition")  
Bases: `exceptions.IOError`

 *class*`virttest.staging.utils_koji.``KojiPkgSpec`(*text=''*, *tag=None*, *build=None*, *package=None*, *subpackages=[]*)[¶](#virttest.staging.utils_koji.KojiPkgSpec "Permalink to this definition")  
Bases: `object`

A package specification syntax parser for Koji

This holds information on either tag or build, and packages to be fetched from koji and possibly installed (features external do this class).

New objects can be created either by providing information in the textual format or by using the actual parameters for tag, build, package and sub- packages. The textual format is useful for command line interfaces and configuration files, while using parameters is better for using this in a programatic fashion.

The following sets of examples are interchangeable. Specifying all packages part of build number 1000:

    >>> from kvm_utils import KojiPkgSpec
    >>> pkg = KojiPkgSpec('1000')

    >>> pkg = KojiPkgSpec(build=1000)

Specifying only a subset of packages of build number 1000:

    >>> pkg = KojiPkgSpec('1000:kernel,kernel-devel')

    >>> pkg = KojiPkgSpec(build=1000,
                          subpackages=['kernel', 'kernel-devel'])

Specifying the latest build for the ‘kernel’ package tagged with ‘dist-f14’:

    >>> pkg = KojiPkgSpec('dist-f14:kernel')

    >>> pkg = KojiPkgSpec(tag='dist-f14', package='kernel')

Specifying the ‘kernel’ package using the default tag:

    >>> kvm_utils.set_default_koji_tag('dist-f14')
    >>> pkg = KojiPkgSpec('kernel')

    >>> pkg = KojiPkgSpec(package='kernel')

Specifying the ‘kernel’ package using the default tag:

    >>> kvm_utils.set_default_koji_tag('dist-f14')
    >>> pkg = KojiPkgSpec('kernel')

    >>> pkg = KojiPkgSpec(package='kernel')

If you do not specify a default tag, and give a package name without an explicit tag, your package specification is considered invalid:

    >>> print kvm_utils.get_default_koji_tag()
    None
    >>> print kvm_utils.KojiPkgSpec('kernel').is_valid()
    False

    >>> print kvm_utils.KojiPkgSpec(package='kernel').is_valid()
    False

Instantiates a new KojiPkgSpec object

Parameters:

-   **text** (*string*) – a textual representation of a package on Koji that will be parsed
-   **tag** (*string*) – a koji tag, example: Fedora-14-RELEASE (see U{[http://fedoraproject.org/wiki/Koji\#Tags\_and\_Targets](http://fedoraproject.org/wiki/Koji#Tags_and_Targets)})
-   **build** (*number*) – a koji build, example: 1001 (see U{[http://fedoraproject.org/wiki/Koji\#Koji\_Architecture](http://fedoraproject.org/wiki/Koji#Koji_Architecture)})
-   **package** (*string*) – a koji package, example: python (see U{[http://fedoraproject.org/wiki/Koji\#Koji\_Architecture](http://fedoraproject.org/wiki/Koji#Koji_Architecture)})
-   **subpackages** (*builtin.list*) – a list of package names, usually a subset of the RPM packages generated by a given build

 `SEP`*= ':'*[¶](#virttest.staging.utils_koji.KojiPkgSpec.SEP "Permalink to this definition")  

 `describe`()[¶](#virttest.staging.utils_koji.KojiPkgSpec.describe "Permalink to this definition")  
Describe this package specification, in a human friendly way

Returns:

package specification description

 `describe_invalid`()[¶](#virttest.staging.utils_koji.KojiPkgSpec.describe_invalid "Permalink to this definition")  
Describes why this is not valid, in a human friendly way

 `is_valid`()[¶](#virttest.staging.utils_koji.KojiPkgSpec.is_valid "Permalink to this definition")  
Checks if this package specification is valid.

Being valid means that it has enough and not conflicting information. It does not validate that the packages specified actually existe on the Koji server.

Returns:

True or False

 `parse`(*text*)[¶](#virttest.staging.utils_koji.KojiPkgSpec.parse "Permalink to this definition")  
Parses a textual representation of a package specification

Parameters:

**text** (*string*) – textual representation of a package in koji

 `to_text`()[¶](#virttest.staging.utils_koji.KojiPkgSpec.to_text "Permalink to this definition")  
Return the textual representation of this package spec

The output should be consumable by parse() and produce the same package specification.

We find that it’s acceptable to put the currently set default tag as the package explicit tag in the textual definition for completeness.

Returns:

package specification in a textual representation

 *class*`virttest.staging.utils_koji.``KojiScratchPkgSpec`(*text=''*, *user=None*, *task=None*, *subpackages=[]*)[¶](#virttest.staging.utils_koji.KojiScratchPkgSpec "Permalink to this definition")  
Bases: `object`

A package specification syntax parser for Koji scratch builds

This holds information on user, task and subpackages to be fetched from koji and possibly installed (features external do this class).

New objects can be created either by providing information in the textual format or by using the actual parameters for user, task and subpackages. The textual format is useful for command line interfaces and configuration files, while using parameters is better for using this in a programatic fashion.

This package definition has a special behaviour: if no subpackages are specified, all packages of the chosen architecture (plus noarch packages) will match.

The following sets of examples are interchangeable. Specifying all packages from a scratch build (whose task id is 1000) sent by user jdoe:

    >>> from kvm_utils import KojiScratchPkgSpec
    >>> pkg = KojiScratchPkgSpec('jdoe:1000')

    >>> pkg = KojiScratchPkgSpec(user=jdoe, task=1000)

Specifying some packages from a scratch build whose task id is 1000, sent by user jdoe:

    >>> pkg = KojiScratchPkgSpec('jdoe:1000:kernel,kernel-devel')

    >>> pkg = KojiScratchPkgSpec(user=jdoe, task=1000,
                                 subpackages=['kernel', 'kernel-devel'])

Instantiates a new KojiScratchPkgSpec object

Parameters:

-   **text** (*string*) – a textual representation of a scratch build on Koji that will be parsed
-   **task** (*number*) – a koji task id, example: 1001
-   **subpackages** (*builtin.list*) – a list of package names, usually a subset of the RPM packages generated by a given build

 `SEP`*= ':'*[¶](#virttest.staging.utils_koji.KojiScratchPkgSpec.SEP "Permalink to this definition")  

 `parse`(*text*)[¶](#virttest.staging.utils_koji.KojiScratchPkgSpec.parse "Permalink to this definition")  
Parses a textual representation of a package specification

Parameters:

**text** (*string*) – textual representation of a package in koji

 *class*`virttest.staging.utils_koji.``RPMFileNameInfo`(*filename*)[¶](#virttest.staging.utils_koji.RPMFileNameInfo "Permalink to this definition")  
Simple parser for RPM based on information present on the filename itself

Initializes a new RpmInfo instance based on a filename

 `get_arch`()[¶](#virttest.staging.utils_koji.RPMFileNameInfo.get_arch "Permalink to this definition")  
Returns just the architecture as present on the RPM filename

 `get_filename_without_arch`()[¶](#virttest.staging.utils_koji.RPMFileNameInfo.get_filename_without_arch "Permalink to this definition")  
Returns the filename without the architecture

This also excludes the RPM suffix, that is, removes the leading arch and RPM suffix.

 `get_filename_without_suffix`()[¶](#virttest.staging.utils_koji.RPMFileNameInfo.get_filename_without_suffix "Permalink to this definition")  
Returns the filename without the default RPM suffix

 `get_nvr_info`()[¶](#virttest.staging.utils_koji.RPMFileNameInfo.get_nvr_info "Permalink to this definition")  
Returns a dictionary with the name, version and release components

If koji is not installed, this returns None

 `virttest.staging.utils_koji.``get_default_koji_tag`()[¶](#virttest.staging.utils_koji.get_default_koji_tag "Permalink to this definition")  

 `virttest.staging.utils_koji.``set_default_koji_tag`(*tag*)[¶](#virttest.staging.utils_koji.set_default_koji_tag "Permalink to this definition")  
Sets the default tag that will be used

virttest.staging.utils\_memory module[¶](#module-virttest.staging.utils_memory "Permalink to this headline")
------------------------------------------------------------------------------------------------------------

 `virttest.staging.utils_memory.``drop_caches`()[¶](#virttest.staging.utils_memory.drop_caches "Permalink to this definition")  
Writes back all dirty pages to disk and clears all the caches.

 `virttest.staging.utils_memory.``freememtotal`()[¶](#virttest.staging.utils_memory.freememtotal "Permalink to this definition")  

 `virttest.staging.utils_memory.``get_buddy_info`(*chunk\_sizes*, *nodes='all'*, *zones='all'*)[¶](#virttest.staging.utils_memory.get_buddy_info "Permalink to this definition")  
Get the fragement status of the host. It use the same method to get the page size in buddyinfo. 2\^chunk\_size \* page\_size The chunk\_sizes can be string make up by all orders that you want to check splited with blank or a mathematical expression with ‘\>’, ‘\<’ or ‘=’. For example: The input of chunk\_size could be: “0 2 4” And the return will be: {‘0’: 3, ‘2’: 286, ‘4’: 687} if you are using expression: “\>=9” the return will be: {‘9’: 63, ‘10’: 225}

Parameters:

-   **chunk\_size** (*string*) – The order number shows in buddyinfo. This is not the real page size.
-   **nodes** (*string*) – The numa node that you want to check. Default value is all
-   **zones** (*string*) – The memory zone that you want to check. Default value is all

Returns:

A dict using the chunk\_size as the keys

Return type:

dict

 `virttest.staging.utils_memory.``get_huge_page_size`()[¶](#virttest.staging.utils_memory.get_huge_page_size "Permalink to this definition")  

 `virttest.staging.utils_memory.``get_num_anon_huge_pages`(*pid=0*)[¶](#virttest.staging.utils_memory.get_num_anon_huge_pages "Permalink to this definition")  

 `virttest.staging.utils_memory.``get_num_huge_pages`()[¶](#virttest.staging.utils_memory.get_num_huge_pages "Permalink to this definition")  

 `virttest.staging.utils_memory.``get_num_huge_pages_free`()[¶](#virttest.staging.utils_memory.get_num_huge_pages_free "Permalink to this definition")  

 `virttest.staging.utils_memory.``get_num_huge_pages_rsvd`()[¶](#virttest.staging.utils_memory.get_num_huge_pages_rsvd "Permalink to this definition")  

 `virttest.staging.utils_memory.``get_transparent_hugepage`()[¶](#virttest.staging.utils_memory.get_transparent_hugepage "Permalink to this definition")  

 `virttest.staging.utils_memory.``memtotal`()[¶](#virttest.staging.utils_memory.memtotal "Permalink to this definition")  

 `virttest.staging.utils_memory.``node_size`()[¶](#virttest.staging.utils_memory.node_size "Permalink to this definition")  

 `virttest.staging.utils_memory.``numa_nodes`()[¶](#virttest.staging.utils_memory.numa_nodes "Permalink to this definition")  

 `virttest.staging.utils_memory.``read_from_meminfo`(*key*)[¶](#virttest.staging.utils_memory.read_from_meminfo "Permalink to this definition")  

 `virttest.staging.utils_memory.``read_from_numa_maps`(*pid*, *key*)[¶](#virttest.staging.utils_memory.read_from_numa_maps "Permalink to this definition")  
Get the process numa related info from numa\_maps. This function only use to get the numbers like anon=1.

Parameters:

-   **pid** (*String*) – Process id
-   **key** (*String*) – The item you want to check from numa\_maps

Returns:

A dict using the address as the keys

Return type:

dict

 `virttest.staging.utils_memory.``read_from_numastat`(*pid*, *key*)[¶](#virttest.staging.utils_memory.read_from_numastat "Permalink to this definition")  
Get the process numastat from numastat output.

 `virttest.staging.utils_memory.``read_from_smaps`(*pid*, *key*)[¶](#virttest.staging.utils_memory.read_from_smaps "Permalink to this definition")  
Get specific item value from the smaps of a process include all sections.

Parameters:

-   **pid** (*String*) – Process id
-   **key** (*String*) – The item you want to check from smaps

Returns:

The value of the item in kb

Return type:

int

 `virttest.staging.utils_memory.``read_from_vmstat`(*key*)[¶](#virttest.staging.utils_memory.read_from_vmstat "Permalink to this definition")  
Get specific item value from vmstat

Parameters:

**key** (*String*) – The item you want to check from vmstat

Returns:

The value of the item

Return type:

int

 `virttest.staging.utils_memory.``rounded_memtotal`()[¶](#virttest.staging.utils_memory.rounded_memtotal "Permalink to this definition")  

 `virttest.staging.utils_memory.``set_num_huge_pages`(*num*)[¶](#virttest.staging.utils_memory.set_num_huge_pages "Permalink to this definition")  

 `virttest.staging.utils_memory.``set_transparent_hugepage`(*sflag*)[¶](#virttest.staging.utils_memory.set_transparent_hugepage "Permalink to this definition")  
sflag only can be set always, madvise or never.

Module contents[¶](#module-virttest.staging "Permalink to this headline")
-------------------------------------------------------------------------

### [Table Of Contents](../index.html)

-   [virttest.staging package](#)
    -   [Subpackages](#subpackages)
    -   [Submodules](#submodules)
    -   [virttest.staging.lv\_utils module](#module-virttest.staging.lv_utils)
    -   [virttest.staging.service module](#module-virttest.staging.service)
    -   [virttest.staging.utils\_cgroup module](#module-virttest.staging.utils_cgroup)
    -   [virttest.staging.utils\_koji module](#module-virttest.staging.utils_koji)
    -   [virttest.staging.utils\_memory module](#module-virttest.staging.utils_memory)
    -   [Module contents](#module-virttest.staging)

#### Previous topic

[virttest.remote\_commander package](virttest.remote_commander.html "previous chapter")

#### Next topic

[virttest.staging.backports package](virttest.staging.backports.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.staging.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.staging.backports.html "virttest.staging.backports package") |
-   [previous](virttest.remote_commander.html "virttest.remote_commander package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
