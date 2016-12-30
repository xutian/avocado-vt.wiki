### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.remote_commander.html "virttest.remote_commander package") |
-   [previous](virttest.libvirt_xml.nwfilter_protocols.html "virttest.libvirt_xml.nwfilter_protocols package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

virttest.qemu\_devices package[¶](#virttest-qemu-devices-package "Permalink to this headline")
==============================================================================================

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.qemu\_devices.qbuses module[¶](#module-virttest.qemu_devices.qbuses "Permalink to this headline")
----------------------------------------------------------------------------------------------------------

Autotest representations of qemu buses.

These classes emulates the usual qemu buses behaviors in order to create or match the autotest params into qemu qdev structure.

copyright:

2012-2013 Red Hat Inc.

 *class*`virttest.qemu_devices.qbuses.``QAHCIBus`(*busid*, *aobject=None*)[¶](#virttest.qemu_devices.qbuses.QAHCIBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QBusUnitBus`](#virttest.qemu_devices.qbuses.QBusUnitBus "virttest.qemu_devices.qbuses.QBusUnitBus")

AHCI bus (ich9-ahci, ahci)

6xbus, 2xunit

 *class*`virttest.qemu_devices.qbuses.``QBusUnitBus`(*busid*, *bus\_type*, *lengths*, *aobject=None*, *atype=None*)[¶](#virttest.qemu_devices.qbuses.QBusUnitBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QDenseBus`](#virttest.qemu_devices.qbuses.QDenseBus "virttest.qemu_devices.qbuses.QDenseBus")

Implementation of bus-unit bus (ahci, ide)

Parameters:

-   **busid** (*str*) – id of the bus (mybus.0)
-   **bus\_type** (*str*) – type of the bus (ahci)
-   **lenghts** (*builtin.list*) – lenghts of [buses, units]
-   **aobject** (*str*) – Related autotest object (image1)
-   **atype** (*str*) – Autotest bus type

 *class*`virttest.qemu_devices.qbuses.``QDenseBus`(*bus\_item*, *addr\_spec*, *busid*, *bus\_type=None*, *aobject=None*, *atype=None*)[¶](#virttest.qemu_devices.qbuses.QDenseBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QSparseBus`](#virttest.qemu_devices.qbuses.QSparseBus "virttest.qemu_devices.qbuses.QSparseBus")

Dense bus representation. The only difference from SparseBus is the output string format. DenseBus iterates over all addresses and show free slots too. SparseBus on the other hand prints always the device address.

Parameters:

-   **bus\_item** (*str*) – Name of the parameter which specifies bus (bus)
-   **addr\_spec** (*builtin.list*) – Bus address specification [names][lengths]
-   **busid** (*str*) – id of the bus (pci.0)
-   **bus\_type** (*dict*) – type of the bus (pci)
-   **aobject** (*str*) – Related autotest object (image1)
-   **atype** (*str*) – Autotest bus type

 *class*`virttest.qemu_devices.qbuses.``QDriveBus`(*busid*, *aobject=None*)[¶](#virttest.qemu_devices.qbuses.QDriveBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QSparseBus`](#virttest.qemu_devices.qbuses.QSparseBus "virttest.qemu_devices.qbuses.QSparseBus")

QDrive bus representation (single slot, drive=...)

Parameters:

-   **busid** – id of the bus (pci.0)
-   **aobject** – Related autotest object (image1)

 `get_free_slot`(*addr\_pattern*)[¶](#virttest.qemu_devices.qbuses.QDriveBus.get_free_slot "Permalink to this definition")  
Use only drive as slot

 *class*`virttest.qemu_devices.qbuses.``QFloppyBus`(*busid*, *aobject=None*)[¶](#virttest.qemu_devices.qbuses.QFloppyBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QDenseBus`](#virttest.qemu_devices.qbuses.QDenseBus "virttest.qemu_devices.qbuses.QDenseBus")

Floppy bus (-global isa-fdc.drive?=\$drive)

property \<= [driveA, driveB]

 *class*`virttest.qemu_devices.qbuses.``QIDEBus`(*busid*, *aobject=None*)[¶](#virttest.qemu_devices.qbuses.QIDEBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QBusUnitBus`](#virttest.qemu_devices.qbuses.QBusUnitBus "virttest.qemu_devices.qbuses.QBusUnitBus")

IDE bus (piix3-ide)

2xbus, 2xunit

 *class*`virttest.qemu_devices.qbuses.``QNoAddrCustomBus`(*bus\_item*, *addr\_spec*, *busid*, *bus\_type=None*, *aobject=None*, *atype=None*)[¶](#virttest.qemu_devices.qbuses.QNoAddrCustomBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QSparseBus`](#virttest.qemu_devices.qbuses.QSparseBus "virttest.qemu_devices.qbuses.QSparseBus")

This is the opposite of QStrictCustomBus. Even when addr is set it’s not updated in the device’s params.

Parameters:

-   **bus\_item** (*str*) – Name of the parameter which specifies bus (bus)
-   **addr\_spec** (*builtin.list*) – Bus address specification [names][lengths]
-   **busid** (*str*) – id of the bus (pci.0)
-   **bus\_type** (*dict*) – type of the bus (pci)
-   **aobject** (*str*) – Related autotest object (image1)
-   **atype** (*str*) – Autotest bus type

 *class*`virttest.qemu_devices.qbuses.``QOldFloppyBus`(*busid*, *aobject=None*)[¶](#virttest.qemu_devices.qbuses.QOldFloppyBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QDenseBus`](#virttest.qemu_devices.qbuses.QDenseBus "virttest.qemu_devices.qbuses.QDenseBus")

Floppy bus (-drive index=n)

property \<= [driveA, driveB]

 *class*`virttest.qemu_devices.qbuses.``QPCIBus`(*busid*, *bus\_type*, *aobject=None*, *length=32*, *first\_port=0*)[¶](#virttest.qemu_devices.qbuses.QPCIBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QSparseBus`](#virttest.qemu_devices.qbuses.QSparseBus "virttest.qemu_devices.qbuses.QSparseBus")

PCI Bus representation (bus&addr, uses hex digits)

bus&addr, 32 slots

 *class*`virttest.qemu_devices.qbuses.``QPCISwitchBus`(*busid*, *bus\_type*, *downstream\_type*, *aobject=None*)[¶](#virttest.qemu_devices.qbuses.QPCISwitchBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QPCIBus`](#virttest.qemu_devices.qbuses.QPCIBus "virttest.qemu_devices.qbuses.QPCIBus")

PCI Switch bus representation (creates downstream device while inserting a device).

 `add_downstream_port`(*addr*)[¶](#virttest.qemu_devices.qbuses.QPCISwitchBus.add_downstream_port "Permalink to this definition")  
Add downstream port of the certain address

 *class*`virttest.qemu_devices.qbuses.``QSCSIBus`(*busid*, *bus\_type*, *addr\_spec*, *aobject=None*, *atype=None*)[¶](#virttest.qemu_devices.qbuses.QSCSIBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QSparseBus`](#virttest.qemu_devices.qbuses.QSparseBus "virttest.qemu_devices.qbuses.QSparseBus")

SCSI bus representation (bus + 2 leves, don’t iterate over lun by default)

Parameters:

-   **busid** – id of the bus (mybus.0)
-   **bus\_type** – type of the bus (virtio-scsi-pci, lsi53c895a, ...)
-   **addr\_spec** – Ranges of addr\_spec [scsiid\_range, lun\_range]
-   **aobject** – Related autotest object (image1)
-   **atype** (*str*) – Autotest bus type

 *class*`virttest.qemu_devices.qbuses.``QSparseBus`(*bus\_item*, *addr\_spec*, *busid*, *bus\_type=None*, *aobject=None*, *atype=None*)[¶](#virttest.qemu_devices.qbuses.QSparseBus "Permalink to this definition")  
Bases: `object`

Universal bus representation object.

It creates an abstraction of the way how buses works in qemu. Additionally it can store incorrect records (out-of-range addr, multiple devs, ...). Everything with bad\* prefix means it concerns the bad records (badbus).

You can insert and remove device to certain address, address ranges or let the bus assign first free address. The order of addr\_spec does matter since the last item is incremented first.

There are 3 different address representation used:

stor\_addr  
stored address representation ‘\$first-\$second-...-\$ZZZ’

addr  
internal address representation [\$first, \$second, ..., \$ZZZ]

device\_addr  
qemu address stored into separate device params (bus, port) device{\$param1:\$first, \$param2:\$second, ..., \$paramZZZ, \$ZZZ}

Note:

When you insert a device, it’s properties might be updated (addr,..)

Parameters:

-   **bus\_item** (*str*) – Name of the parameter which specifies bus (bus)
-   **addr\_spec** (*builtin.list*) – Bus address specification [names][lengths]
-   **busid** (*str*) – id of the bus (pci.0)
-   **bus\_type** (*dict*) – type of the bus (pci)
-   **aobject** (*str*) – Related autotest object (image1)
-   **atype** (*str*) – Autotest bus type

 `get`(*item*)[¶](#virttest.qemu_devices.qbuses.QSparseBus.get "Permalink to this definition")  
Parameters:

**item** – autotest id or QObject-like object

Returns:

First matching object from this bus or None

 `get_device`()[¶](#virttest.qemu_devices.qbuses.QSparseBus.get_device "Permalink to this definition")  
Get device in which this bus is present

 `get_free_slot`(*addr\_pattern*)[¶](#virttest.qemu_devices.qbuses.QSparseBus.get_free_slot "Permalink to this definition")  
Finds unoccupied address

Parameters:

**addr\_pattern** – Address pattern (full qualified or with Nones)

Returns:

First free address when found, (free or reserved for this dev) None when no free address is found, (all occupied) False in case of incorrect address (oor)

 `insert`(*device*, *strict\_mode=False*)[¶](#virttest.qemu_devices.qbuses.QSparseBus.insert "Permalink to this definition")  
Insert device into this bus representation.

Parameters:

-   **device** – qdevices.QBaseDevice device
-   **strict\_mode** – Use strict mode (set optional params)

Returns:

list of added devices on success, string indicating the failure on failure.

 `match_bus`(*bus\_spec*, *type\_test=True*)[¶](#virttest.qemu_devices.qbuses.QSparseBus.match_bus "Permalink to this definition")  
Check if the bus matches the bus\_specification. :param bus\_spec: Bus specification :type bus\_spec: dict :param type\_test: Match only type :type type\_test: bool :return: True when the bus matches the specification :rtype: bool

 `remove`(*device*)[¶](#virttest.qemu_devices.qbuses.QSparseBus.remove "Permalink to this definition")  
Remove device from this bus :param device: qdevices.QBaseDevice device :return: True when removed, False when the device wasn’t found

 `reserve`(*addr*)[¶](#virttest.qemu_devices.qbuses.QSparseBus.reserve "Permalink to this definition")  
Reserve the slot :param addr: Desired address :type addr: internal [addr1, addr2, ..] or stor format “addr1-addr2-..”

 `set_device`(*device*)[¶](#virttest.qemu_devices.qbuses.QSparseBus.set_device "Permalink to this definition")  
Set the device in which this bus belongs

 `str_long`()[¶](#virttest.qemu_devices.qbuses.QSparseBus.str_long "Permalink to this definition")  
long string representation

 `str_short`()[¶](#virttest.qemu_devices.qbuses.QSparseBus.str_short "Permalink to this definition")  
short string representation

 *class*`virttest.qemu_devices.qbuses.``QStrictCustomBus`(*bus\_item*, *addr\_spec*, *busid*, *bus\_type=None*, *aobject=None*, *atype=None*, *first\_port=None*)[¶](#virttest.qemu_devices.qbuses.QStrictCustomBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QSparseBus`](#virttest.qemu_devices.qbuses.QSparseBus "virttest.qemu_devices.qbuses.QSparseBus")

Similar to QSparseBus. The address starts with 1 and addr is always set

 *class*`virttest.qemu_devices.qbuses.``QUSBBus`(*length*, *busid*, *bus\_type*, *aobject=None*, *port\_prefix=None*)[¶](#virttest.qemu_devices.qbuses.QUSBBus "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qbuses.QSparseBus`](#virttest.qemu_devices.qbuses.QSparseBus "virttest.qemu_devices.qbuses.QSparseBus")

USB bus representation including usb-hub handling.

Bus type have to be generalized and parsed from original bus type: (usb-ehci == ehci, ich9-usb-uhci1 == uhci, ...)

virttest.qemu\_devices.qcontainer module[¶](#module-virttest.qemu_devices.qcontainer "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------

Autotest qdev-structure representation.

This is the main class which represent qdev-structure. It allows to create, interact and verify the qemu qdev structure.

copyright:

2012-2013 Red Hat Inc.

 *class*`virttest.qemu_devices.qcontainer.``DevContainer`(*qemu\_binary*, *vmname*, *strict\_mode='no'*, *workaround\_qemu\_qmp\_crash='no'*, *allow\_hotplugged\_vm='yes'*)[¶](#virttest.qemu_devices.qcontainer.DevContainer "Permalink to this definition")  
Bases: `object`

Device container class

Parameters:

-   **qemu\_binary** – qemu binary
-   **vm** – related VM
-   **strict\_mode** – Use strict mode (set optional params)

 `cdroms_define_by_params`(*name*, *image\_params*, *media=None*, *index=None*, *image\_boot=None*, *image\_bootindex=None*, *pci\_bus={'aobject': 'pci.0'}*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.cdroms_define_by_params "Permalink to this definition")  
Wrapper for creating cdrom and related hbas from autotest image params.

Note:

To skip the argument use None, to disable it use False

Note:

Strictly bool options accept “yes”, “on” and True (“no”...)

Note:

Options starting with ‘\_’ are optional and used only when strict\_mode is True

Parameters:

-   **name** – Name of the new disk
-   **params** – Disk params (params.object\_params(name))

 `cmdline`(*dynamic=True*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.cmdline "Permalink to this definition")  
Creates cmdline arguments for creating all defined devices :return: cmdline of all devices (without qemu-cmd itself)

 `dimm_device_define_by_params`(*params*, *name*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.dimm_device_define_by_params "Permalink to this definition")  
Create pc-dimm device from params.

 `execute_qemu`(*options*, *timeout=5*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.execute_qemu "Permalink to this definition")  
Execute this qemu and return the stdout+stderr output. :param options: additional qemu options :type options: string :param timeout: execution timeout :type timeout: int :return: Output of the qemu :rtype: string

 `get`(*item*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.get "Permalink to this definition")  
Parameters:

**item** – autotest id or QObject-like object

Returns:

First matching object defined in this QDevContainer or None

 `get_buses`(*bus\_spec*, *type\_test=False*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.get_buses "Permalink to this definition")  
Parameters:

-   **bus\_spec** (*dict*) – Bus specification (dictionary)
-   **atype** (*bool*) – Match qemu and atype params

Returns:

All matching buses

Return type:

List of QSparseBus

 `get_by_params`(*filt*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.get_by_params "Permalink to this definition")  
Return list of matching devices :param filt: filter {‘param’: ‘value’, ...} :type filt: dict

 `get_by_properties`(*filt*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.get_by_properties "Permalink to this definition")  
Return list of matching devices :param filt: filter {‘property’: ‘value’, ...} :type filt: dict

 `get_by_qid`(*qid*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.get_by_qid "Permalink to this definition")  
Parameters:

**qid** – qemu id

Returns:

List of items with matching qemu id

 `get_first_free_bus`(*bus\_spec*, *addr*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.get_first_free_bus "Permalink to this definition")  
Parameters:

-   **bus\_spec** – Bus specification (dictionary)
-   **addr** – Desired address

Returns:

First matching bus with free desired address (the latest added matching bus)

 `get_help_text`()[¶](#virttest.qemu_devices.qcontainer.DevContainer.get_help_text "Permalink to this definition")  
Returns:

Full output of “qemu -help”

 `get_state`()[¶](#virttest.qemu_devices.qcontainer.DevContainer.get_state "Permalink to this definition")  
Get the current state (0 = synchronized with VM)

 `has_device`(*device*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.has_device "Permalink to this definition")  
Parameters:

**device** – Desired device

Returns:

Is the desired device supported by current qemu?

 `has_hmp_cmd`(*cmd*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.has_hmp_cmd "Permalink to this definition")  
Parameters:

**cmd** – Desired command

Returns:

Is the desired command supported by this qemu’s human monitor?

 `has_option`(*option*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.has_option "Permalink to this definition")  
Parameters:

**option** – Desired option

Returns:

Is the desired option supported by current qemu?

 `has_qmp_cmd`(*cmd*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.has_qmp_cmd "Permalink to this definition")  
Parameters:

**cmd** – Desired command

Returns:

Is the desired command supported by this qemu’s QMP monitor?

 `hook_fill_scsi_hbas`(*params*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.hook_fill_scsi_hbas "Permalink to this definition")  
This hook creates dummy scsi hba per 7 -drive ‘scsi’ devices.

 `hotplug_verified`()[¶](#virttest.qemu_devices.qcontainer.DevContainer.hotplug_verified "Permalink to this definition")  
This function should be used after you verify, that hotplug was successful. For each hotplug call, hotplug\_verified have to be executed in order to mark VM as clear.

Warning:

If you can’t verify, that hotplug was successful, don’t use this function! You could screw-up following tests.

 `idx_of_next_named_bus`(*bus\_pattern*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.idx_of_next_named_bus "Permalink to this definition")  
Parameters:

**bus\_pattern** – Bus name prefix without %s and tailing digit

Returns:

Name of the next bus (integer is appended and incremented until there is no existing bus).

 `images_define_by_params`(*name*, *image\_params*, *media=None*, *index=None*, *image\_boot=None*, *image\_bootindex=None*, *pci\_bus={'aobject': 'pci.0'}*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.images_define_by_params "Permalink to this definition")  
Wrapper for creating disks and related hbas from autotest image params.

Note:

To skip the argument use None, to disable it use False

Note:

Strictly bool options accept “yes”, “on” and True (“no”...)

Note:

Options starting with ‘\_’ are optional and used only when strict\_mode is True

Parameters:

-   **name** – Name of the new disk
-   **params** – Disk params (params.object\_params(name))

 `images_define_by_variables`(*name*, *filename*, *pci\_bus*, *index=None*, *fmt=None*, *cache=None*, *werror=None*, *rerror=None*, *serial=None*, *snapshot=None*, *boot=None*, *blkdebug=None*, *bus=None*, *unit=None*, *port=None*, *bootindex=None*, *removable=None*, *min\_io\_size=None*, *opt\_io\_size=None*, *physical\_block\_size=None*, *logical\_block\_size=None*, *readonly=None*, *scsiid=None*, *lun=None*, *aio=None*, *strict\_mode=None*, *media=None*, *imgfmt=None*, *pci\_addr=None*, *scsi\_hba=None*, *x\_data\_plane=None*, *blk\_extra\_params=None*, *scsi=None*, *drv\_extra\_params=None*, *num\_queues=None*, *bus\_extra\_params=None*, *force\_fmt=None*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.images_define_by_variables "Permalink to this definition")  
Creates related devices by variables :note: To skip the argument use None, to disable it use False :note: Strictly bool options accept “yes”, “on” and True (“no”...) :param name: Autotest name of this disk :param filename: Path to the disk file :param index: drive index (used for generating names) :param fmt: drive subsystem type (ide, scsi, virtio, usb2, ...) :param force\_fmt: Force to use specific drive format :param cache: disk cache (none, writethrough, writeback) :param werror: What to do when write error occurs (stop, ...) :param rerror: What to do when read error occurs (stop, ...) :param serial: drive serial number (\$string) :param snapshot: use snapshot? (\$bool) :param boot: is bootable? (\$bool) :param blkdebug: use blkdebug (None, blkdebug\_filename) :param bus: 1st level of disk location (index of bus) (\$int) :param unit: 2nd level of disk location (unit/scsiid/...) (\$int) :param port: 3rd level of disk location (port/lun/...) (\$int) :param bootindex: device boot priority (\$int) :param removable: can the drive be removed? (\$bool) :param min\_io\_size: Min allowed io size :param opt\_io\_size: Optimal io size :param physical\_block\_size: set physical\_block\_size (\$int) :param logical\_block\_size: set logical\_block\_size (\$int) :param readonly: set the drive readonly (\$bool) :param scsiid: Deprecated 2nd level of disk location (&unit) :param lun: Deprecated 3rd level of disk location (&port) :param aio: set the type of async IO (native, threads, ..) :param strict\_mode: enforce optional parameters (address, ...) (\$bool) :param media: type of the media (disk, cdrom, ...) :param imgfmt: image format (qcow2, raw, ...) :param pci\_addr: drive pci address (\$int) :param scsi\_hba: Custom scsi HBA :param num\_queues: performace option for virtio-scsi-pci :param bus\_extra\_params: options want to add to virtio-scsi-pci bus

 `insert`(*devices*, *strict\_mode=None*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.insert "Permalink to this definition")  
Inserts devices into this VM representation :param devices: List of qdevices.QBaseDevice devices :raise DeviceError: On failure. The representation remains unchanged.

 `list_missing_named_buses`(*bus\_pattern*, *bus\_type*, *bus\_count*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.list_missing_named_buses "Permalink to this definition")  
Parameters:

-   **bus\_pattern** – Bus name pattern with 1x%s for idx or %s is appended in the end. (‘mybuses’ or ‘my%sbus’).
-   **bus\_type** – Type of the bus.
-   **bus\_count** – Desired number of buses.

Returns:

List of buses, which are missing in range(bus\_count)

 `machine_by_params`(*params=None*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.machine_by_params "Permalink to this definition")  
Choose the used machine and set the default devices accordingly :param params: VM params :return: List of added devices (including default buses)

 `memory_define_by_params`(*params*, *name*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.memory_define_by_params "Permalink to this definition")  
Create memory modules by params, include memory object and pc-dimm devices.

 `memory_object_define_by_params`(*params*, *name*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.memory_object_define_by_params "Permalink to this definition")  
Create memory object from params, default backend type is ‘memory-backend-ram’.

 `pcic_by_params`(*name*, *params*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.pcic_by_params "Permalink to this definition")  
Creates pci controller/switch/... based on params

Parameters:

-   **name** – Autotest name
-   **params** – PCI controller params

Note:

x3130 creates x3130-upstream bus + xio3130-downstream port for each inserted device.

Warning:

x3130-upstream device creates only x3130-upstream device and you are responsible for creating the downstream ports.

 `remove`(*device*, *recursive=True*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.remove "Permalink to this definition")  
Remove device from this representation :param device: autotest id or QObject-like object :param recursive: remove children recursively :return: None on success, -1 when the device is not present

 `reset_state`()[¶](#virttest.qemu_devices.qcontainer.DevContainer.reset_state "Permalink to this definition")  
Mark representation as completely clean, without hotplugged devices.

 `set_clean`()[¶](#virttest.qemu_devices.qcontainer.DevContainer.set_clean "Permalink to this definition")  
Decrease VM dirtiness (synchronized with VM)

 `set_dirty`()[¶](#virttest.qemu_devices.qcontainer.DevContainer.set_dirty "Permalink to this definition")  
Increase VM dirtiness (not synchronized with VM)

 `simple_hotplug`(*device*, *monitor*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.simple_hotplug "Permalink to this definition")  
Function hotplug device to devices representation. If verification is supported by hodplugged device and result of verification is True then it calls set\_clean. Otherwise it don’t call set\_clean because devices representatio don’t know if device is added correctly.

Parameters:

-   **device** (*string**,**qdevices.QDevice.*) – Device which should be unplugged.
-   **monitor** ([*qemu\_monitor.Monitor*](virttest.html#virttest.qemu_monitor.Monitor "virttest.qemu_monitor.Monitor")) – Monitor from vm.

Returns:

tuple(monitor.cmd(), verify\_hotplug output)

 `simple_unplug`(*device*, *monitor*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.simple_unplug "Permalink to this definition")  
Function unplug device to devices representation. If verification is supported by unplugged device and result of verification is True then it calls set\_clean. Otherwise it don’t call set\_clean because devices representatio don’t know if device is added correctly.

Parameters:

-   **device** (*string**,**qdevices.QDevice.*) – Device which should be unplugged.
-   **monitor** ([*qemu\_monitor.Monitor*](virttest.html#virttest.qemu_monitor.Monitor "virttest.qemu_monitor.Monitor")) – Monitor from vm.

Returns:

tuple(monitor.cmd(), verify\_unplug output)

 `str_bus_long`()[¶](#virttest.qemu_devices.qcontainer.DevContainer.str_bus_long "Permalink to this definition")  
Long representation of all buses

 `str_bus_short`()[¶](#virttest.qemu_devices.qcontainer.DevContainer.str_bus_short "Permalink to this definition")  
Short representation of all buses

 `str_long`()[¶](#virttest.qemu_devices.qcontainer.DevContainer.str_long "Permalink to this definition")  
Long string representation of all devices

 `str_short`()[¶](#virttest.qemu_devices.qcontainer.DevContainer.str_short "Permalink to this definition")  
Short string representation of all devices

 `usb_by_params`(*usb\_name*, *params*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.usb_by_params "Permalink to this definition")  
Wrapper for creating usb devices from autotest params. :param usb\_name: Name of the usb :param params: USB device’s params :return: QDev device

 `usb_by_variables`(*usb\_name*, *usb\_type*, *controller\_type*, *bus=None*, *port=None*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.usb_by_variables "Permalink to this definition")  
Creates usb-devices by variables. :param usb\_name: usb name :param usb\_type: usb type (usb-tablet, usb-serial, ...) :param controller\_type: type of the controller (uhci, ehci, xhci, ...) :param bus: the bus name (my\_bus.0, ...) :param port: port specifiacation (4, 4.1.2, ...) :return: QDev device

 `usbc_by_params`(*usb\_name*, *params*, *pci\_bus={'aobject': 'pci.0'}*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.usbc_by_params "Permalink to this definition")  
Wrapper for creating usb bus from autotest usb params. :param usb\_name: Name of the usb bus :param params: USB params (params.object\_params(usb\_name)) :return: List of QDev devices

 `usbc_by_variables`(*usb\_id*, *usb\_type*, *pci\_bus*, *multifunction=False*, *masterbus=None*, *firstport=None*, *freq=None*, *max\_ports=6*, *pci\_addr=None*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.usbc_by_variables "Permalink to this definition")  
Creates usb-controller devices by variables :param usb\_id: Usb bus name :param usb\_type: Usb bus type :param multifunction: Is the bus multifunction :param masterbus: Is this bus master? :param firstport: Offset of the first port :param freq: Bus frequency :param max\_ports: How many ports this bus have [6] :param pci\_addr: Desired PCI address :return: List of QDev devices

 `wash_the_device_out`(*device*)[¶](#virttest.qemu_devices.qcontainer.DevContainer.wash_the_device_out "Permalink to this definition")  
Removes any traces of the device from representation. :param device: qdevices.QBaseDevice device

virttest.qemu\_devices.qdevices module[¶](#module-virttest.qemu_devices.qdevices "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------

Autotest representation of qemu devices.

These classes implements various features in order to simulate, verify or interact with qemu qdev structure.

copyright:

2012-2013 Red Hat Inc.

 *class*`virttest.qemu_devices.qdevices.``CharDevice`(*params=None*, *aobject=None*, *parent\_bus=None*, *child\_bus=None*)[¶](#virttest.qemu_devices.qdevices.CharDevice "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QCustomDevice`](#virttest.qemu_devices.qdevices.QCustomDevice "virttest.qemu_devices.qdevices.QCustomDevice")

Qemu Char Device object, hotplug and hotunplug only support via QMP monitor.

 `backends`*= ['null', 'socket', 'udp', 'msmouse', 'vc', 'ringbuf', 'file', 'pipe', 'pty', 'stdio', 'serial', 'tty', 'parallel', 'parport', 'spicevmc', 'spiceport']*[¶](#virttest.qemu_devices.qdevices.CharDevice.backends "Permalink to this definition")  

 `format_params`(*params*)[¶](#virttest.qemu_devices.qdevices.CharDevice.format_params "Permalink to this definition")  
Format params by support options type

Parameters:

**params** – chardev test params.

Return dict:

formated params only include suppprt options.

 `get_qmp_args`()[¶](#virttest.qemu_devices.qdevices.CharDevice.get_qmp_args "Permalink to this definition")  
Get chardev hotplug requried args by backend type

Return dict:

dict include chardev-add requried args.

 `get_supported_options`(*backend*)[¶](#virttest.qemu_devices.qdevices.CharDevice.get_supported_options "Permalink to this definition")  
Get chardev backend support options.

Parameters:

**backend** – chardev backend type which include in backends list.

Return set:

set of support options.

 `hotplug_hmp`()[¶](#virttest.qemu_devices.qdevices.CharDevice.hotplug_hmp "Permalink to this definition")  
Returns:

the hotplug monitor command

 `hotplug_qmp`()[¶](#virttest.qemu_devices.qdevices.CharDevice.hotplug_qmp "Permalink to this definition")  
Returns:

hotplug command and args

 `unplug_hmp`()[¶](#virttest.qemu_devices.qdevices.CharDevice.unplug_hmp "Permalink to this definition")  
Returns:

the unplug monitor command

 `unplug_qmp`()[¶](#virttest.qemu_devices.qdevices.CharDevice.unplug_qmp "Permalink to this definition")  
Returns:

unplug command and args

 `verify_hotplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.CharDevice.verify_hotplug "Permalink to this definition")  
Parameters:

-   **out** – Output of the hotplug command
-   **monitor** – Monitor used for hotplug

Returns:

True when successful, False when unsuccessful, string/None when can’t decide.

 `verify_supported_backend`(*backend*)[¶](#virttest.qemu_devices.qdevices.CharDevice.verify_supported_backend "Permalink to this definition")  

 `verify_unplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.CharDevice.verify_unplug "Permalink to this definition")  
Parameters:

-   **out** – Output of the unplug command
-   **monitor** – Monitor used for unplug

 *class*`virttest.qemu_devices.qdevices.``Dimm`(*params=None*, *dimm\_type='pc-dimm'*)[¶](#virttest.qemu_devices.qdevices.Dimm "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QDevice`](#virttest.qemu_devices.qdevices.QDevice "virttest.qemu_devices.qdevices.QDevice")

PC-Dimm or NVDIMM device, support for memory hotplug using the device and the QOM objects ‘memory-backend-ram’ and ‘memory-backend-file’

 `verify_hotplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.Dimm.verify_hotplug "Permalink to this definition")  

 `verify_unplug`(*dev\_type*, *monitor*)[¶](#virttest.qemu_devices.qdevices.Dimm.verify_unplug "Permalink to this definition")  

 *class*`virttest.qemu_devices.qdevices.``Memory`(*backend*, *params=None*)[¶](#virttest.qemu_devices.qdevices.Memory "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QObject`](#virttest.qemu_devices.qdevices.QObject "virttest.qemu_devices.qdevices.QObject")

QOM memory object, support for pinning memory on host NUMA nodes. The existing options ‘prealloc’, ‘mem-path’, ‘host-nodes’, ‘size’, ‘share’, and ‘backend’ are subsumed by the QOM objects ‘memory-backend-ram’, and ‘memory-backend-file’.

 `hotplug_qmp`()[¶](#virttest.qemu_devices.qdevices.Memory.hotplug_qmp "Permalink to this definition")  
Returns:

the hotplug monitor command

 `verify_hotplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.Memory.verify_hotplug "Permalink to this definition")  

 `verify_unplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.Memory.verify_unplug "Permalink to this definition")  

 *class*`virttest.qemu_devices.qdevices.``QBaseDevice`(*dev\_type='QBaseDevice'*, *params=None*, *aobject=None*, *parent\_bus=None*, *child\_bus=None*)[¶](#virttest.qemu_devices.qdevices.QBaseDevice "Permalink to this definition")  
Bases: `object`

Base class of qemu objects

Parameters:

-   **dev\_type** – type of this component
-   **params** – component’s parameters
-   **aobject** – Autotest object which is associated with this device
-   **parent\_bus** – list of dicts specifying the parent bus
-   **child\_bus** – list of buses, which this device provides

 `add_child_bus`(*bus*)[¶](#virttest.qemu_devices.qdevices.QBaseDevice.add_child_bus "Permalink to this definition")  
Add child bus :param bus: Bus, which this device contains :type bus: QSparseBus-like

 `cmdline`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.cmdline "Permalink to this definition")  
Returns:

cmdline command to define this device

 `cmdline_nd`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.cmdline_nd "Permalink to this definition")  
Command line without dynamic params.

Returns:

cmdline command to define this device without dynamic parameters

 `get_aid`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.get_aid "Permalink to this definition")  
Returns:

per VM unique autotest\_id

 `get_children`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.get_children "Permalink to this definition")  
Returns:

List of all children (recursive)

 `get_param`(*option*, *default=None*)[¶](#virttest.qemu_devices.qdevices.QBaseDevice.get_param "Permalink to this definition")  
Returns:

object param

 `get_qid`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.get_qid "Permalink to this definition")  
Returns:

qemu\_id

 `hotplug`(*monitor*)[¶](#virttest.qemu_devices.qdevices.QBaseDevice.hotplug "Permalink to this definition")  
Returns:

the output of monitor.cmd() hotplug command

 `hotplug_hmp`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.hotplug_hmp "Permalink to this definition")  
Returns:

the hotplug monitor command

 `hotplug_qmp`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.hotplug_qmp "Permalink to this definition")  
Returns:

tuple(hotplug qemu command, arguments)

 `rm_child_bus`(*bus*)[¶](#virttest.qemu_devices.qdevices.QBaseDevice.rm_child_bus "Permalink to this definition")  
removes child bus :param bus: Bus, which this device contains :type bus: QSparseBus-like

 `set_aid`(*aid*)[¶](#virttest.qemu_devices.qdevices.QBaseDevice.set_aid "Permalink to this definition")  
Parameters:

**aid** – new autotest id for this device

 `set_param`(*option*, *value*, *option\_type=None*, *dynamic=False*)[¶](#virttest.qemu_devices.qdevices.QBaseDevice.set_param "Permalink to this definition")  
Set device param using qemu notation (“on”, “off” instead of bool...) :param option: which option’s value to set :param value: new value :param option\_type: type of the option (bool) :param dynamic: if true value is changed to DYN for not\_dynamic compare

 `str_long`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.str_long "Permalink to this definition")  
Full representation, multi-line with all params

 `str_short`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.str_short "Permalink to this definition")  
Short representation (aid, qid, alternative, type)

 `unplug`(*monitor*)[¶](#virttest.qemu_devices.qdevices.QBaseDevice.unplug "Permalink to this definition")  
Returns:

the output of monitor.cmd() unplug command

 `unplug_hmp`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.unplug_hmp "Permalink to this definition")  
Returns:

the unplug monitor command

 `unplug_hook`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.unplug_hook "Permalink to this definition")  
Modification prior to unplug can be made here

 `unplug_qmp`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.unplug_qmp "Permalink to this definition")  
Returns:

tuple(unplug qemu command, arguments)

 `unplug_unhook`()[¶](#virttest.qemu_devices.qdevices.QBaseDevice.unplug_unhook "Permalink to this definition")  
Roll back the modification made before unplug

 `verify_hotplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.QBaseDevice.verify_hotplug "Permalink to this definition")  
Parameters:

-   **out** – Output of the hotplug command
-   **monitor** – Monitor used for hotplug

Returns:

True when successful, False when unsuccessful, string/None when can’t decide.

 `verify_unplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.QBaseDevice.verify_unplug "Permalink to this definition")  
Parameters:

-   **out** – Output of the unplug command
-   **monitor** – Monitor used for unplug

 *class*`virttest.qemu_devices.qdevices.``QCustomDevice`(*dev\_type*, *params=None*, *aobject=None*, *parent\_bus=None*, *child\_bus=None*, *backend=None*)[¶](#virttest.qemu_devices.qdevices.QCustomDevice "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QBaseDevice`](#virttest.qemu_devices.qdevices.QBaseDevice "virttest.qemu_devices.qdevices.QBaseDevice")

Representation of the ‘-\$option \$param1=\$value1,\$param2...’ qemu object. This representation handles only cmdline.

Parameters:

**dev\_type** – The desired -\$option parameter (device, chardev, ..)

 `cmdline`()[¶](#virttest.qemu_devices.qdevices.QCustomDevice.cmdline "Permalink to this definition")  
Returns:

cmdline command to define this device

 `cmdline_nd`()[¶](#virttest.qemu_devices.qdevices.QCustomDevice.cmdline_nd "Permalink to this definition")  
Command line without dynamic parameters.

Returns:

cmdline command to define this device without dynamic parameters.

 *class*`virttest.qemu_devices.qdevices.``QDevice`(*driver=None*, *params=None*, *aobject=None*, *parent\_bus=None*, *child\_bus=None*)[¶](#virttest.qemu_devices.qdevices.QDevice "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QCustomDevice`](#virttest.qemu_devices.qdevices.QCustomDevice "virttest.qemu_devices.qdevices.QCustomDevice")

Representation of the ‘-device’ qemu object. It supports all methods. :note: Use driver format in full form - ‘driver’ = ‘...’ (usb-ehci, ide-hd)

 `get_children`()[¶](#virttest.qemu_devices.qdevices.QDevice.get_children "Permalink to this definition")  
Device bus should be removed too

 `hotplug_hmp`()[¶](#virttest.qemu_devices.qdevices.QDevice.hotplug_hmp "Permalink to this definition")  
Returns:

the hotplug monitor command

 `hotplug_hmp_nd`()[¶](#virttest.qemu_devices.qdevices.QDevice.hotplug_hmp_nd "Permalink to this definition")  
Returns:

the hotplug monitor command without dynamic parameters

 `hotplug_qmp`()[¶](#virttest.qemu_devices.qdevices.QDevice.hotplug_qmp "Permalink to this definition")  
Returns:

the hotplug monitor command

 `hotplug_qmp_nd`()[¶](#virttest.qemu_devices.qdevices.QDevice.hotplug_qmp_nd "Permalink to this definition")  
Returns:

the hotplug monitor command without dynamic parameters

 `unplug_hmp`()[¶](#virttest.qemu_devices.qdevices.QDevice.unplug_hmp "Permalink to this definition")  
Returns:

the unplug monitor command

 `unplug_qmp`()[¶](#virttest.qemu_devices.qdevices.QDevice.unplug_qmp "Permalink to this definition")  
Returns:

the unplug monitor command

 `verify_hotplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.QDevice.verify_hotplug "Permalink to this definition")  

 `verify_unplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.QDevice.verify_unplug "Permalink to this definition")  

 *class*`virttest.qemu_devices.qdevices.``QDrive`(*aobject*, *use\_device=True*)[¶](#virttest.qemu_devices.qdevices.QDrive "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QCustomDevice`](#virttest.qemu_devices.qdevices.QCustomDevice "virttest.qemu_devices.qdevices.QCustomDevice")

Representation of the ‘-drive’ qemu object without hotplug support.

 `set_param`(*option*, *value*, *option\_type=None*)[¶](#virttest.qemu_devices.qdevices.QDrive.set_param "Permalink to this definition")  
Set device param using qemu notation (“on”, “off” instead of bool...) It restricts setting of the ‘id’ param as it’s automatically created. :param option: which option’s value to set :param value: new value :param option\_type: type of the option (bool)

 *class*`virttest.qemu_devices.qdevices.``QFloppy`(*unit=None*, *drive=None*, *aobject=None*, *parent\_bus=None*, *child\_bus=None*)[¶](#virttest.qemu_devices.qdevices.QFloppy "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QGlobal`](#virttest.qemu_devices.qdevices.QGlobal "virttest.qemu_devices.qdevices.QGlobal")

Imitation of qemu floppy disk defined by -global isa-fdc.drive?=\$drive

Parameters:

-   **unit** – Floppy unit (None, 0, 1 or driveA, driveB)
-   **drive** – id of drive
-   **aobject** – Autotest object which is associated with this device
-   **parent\_bus** – bus(es), in which this device is plugged in
-   **child\_bus** – bus(es), which this device provides

 `set_param`(*option*, *value*, *option\_type=None*)[¶](#virttest.qemu_devices.qdevices.QFloppy.set_param "Permalink to this definition")  
drive and unit params have to be ‘translated’ as value and property.

 *class*`virttest.qemu_devices.qdevices.``QGlobal`(*driver*, *prop*, *value*, *aobject=None*, *parent\_bus=None*, *child\_bus=None*)[¶](#virttest.qemu_devices.qdevices.QGlobal "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QBaseDevice`](#virttest.qemu_devices.qdevices.QBaseDevice "virttest.qemu_devices.qdevices.QBaseDevice")

Representation of qemu global setting (-global driver.property=value)

Parameters:

-   **driver** – Which global driver to set
-   **prop** – Which property to set
-   **value** – What’s the desired value
-   **params** – component’s parameters
-   **aobject** – Autotest object which is associated with this device
-   **parent\_bus** – bus(es), in which this device is plugged in
-   **child\_bus** – bus, which this device provides

 `cmdline`()[¶](#virttest.qemu_devices.qdevices.QGlobal.cmdline "Permalink to this definition")  

 *class*`virttest.qemu_devices.qdevices.``QHPDrive`(*aobject*)[¶](#virttest.qemu_devices.qdevices.QHPDrive "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QDrive`](#virttest.qemu_devices.qdevices.QDrive "virttest.qemu_devices.qdevices.QDrive")

Representation of the ‘-drive’ qemu object with hotplug support.

 `get_children`()[¶](#virttest.qemu_devices.qdevices.QHPDrive.get_children "Permalink to this definition")  
Device bus should be removed too

 `hotplug_hmp`()[¶](#virttest.qemu_devices.qdevices.QHPDrive.hotplug_hmp "Permalink to this definition")  
Returns:

the hotplug monitor command

 `unplug_hmp`()[¶](#virttest.qemu_devices.qdevices.QHPDrive.unplug_hmp "Permalink to this definition")  
Returns:

the unplug monitor command

 `unplug_hook`()[¶](#virttest.qemu_devices.qdevices.QHPDrive.unplug_hook "Permalink to this definition")  
Devices from this bus are not removed, only ‘drive’ is set to None.

 `unplug_unhook`()[¶](#virttest.qemu_devices.qdevices.QHPDrive.unplug_unhook "Permalink to this definition")  
Set back the previous ‘drive’ (unsafe, using the last value)

 `verify_hotplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.QHPDrive.verify_hotplug "Permalink to this definition")  

 `verify_unplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.QHPDrive.verify_unplug "Permalink to this definition")  

 *class*`virttest.qemu_devices.qdevices.``QObject`(*backend*, *params=None*)[¶](#virttest.qemu_devices.qdevices.QObject "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QCustomDevice`](#virttest.qemu_devices.qdevices.QCustomDevice "virttest.qemu_devices.qdevices.QCustomDevice")

Representation of the ‘-object backend’ qemu object.

 `get_children`()[¶](#virttest.qemu_devices.qdevices.QObject.get_children "Permalink to this definition")  
Device bus should be removed too

 `hotplug_hmp`()[¶](#virttest.qemu_devices.qdevices.QObject.hotplug_hmp "Permalink to this definition")  
Returns:

the hotplug monitor command

 `hotplug_hmp_nd`()[¶](#virttest.qemu_devices.qdevices.QObject.hotplug_hmp_nd "Permalink to this definition")  
Returns:

the hotplug monitor command without dynamic parameters

 `hotplug_qmp`()[¶](#virttest.qemu_devices.qdevices.QObject.hotplug_qmp "Permalink to this definition")  
Returns:

the hotplug monitor command

 `hotplug_qmp_nd`()[¶](#virttest.qemu_devices.qdevices.QObject.hotplug_qmp_nd "Permalink to this definition")  
Returns:

the hotplug monitor command without dynamic parameters

 `unplug_hmp`()[¶](#virttest.qemu_devices.qdevices.QObject.unplug_hmp "Permalink to this definition")  
Returns:

the unplug monitor command

 `unplug_qmp`()[¶](#virttest.qemu_devices.qdevices.QObject.unplug_qmp "Permalink to this definition")  
Returns:

the unplug monitor command

 `verify_hotplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.QObject.verify_hotplug "Permalink to this definition")  

 `verify_unplug`(*out*, *monitor*)[¶](#virttest.qemu_devices.qdevices.QObject.verify_unplug "Permalink to this definition")  

 *class*`virttest.qemu_devices.qdevices.``QOldDrive`(*aobject*, *use\_device=True*)[¶](#virttest.qemu_devices.qdevices.QOldDrive "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QDrive`](#virttest.qemu_devices.qdevices.QDrive "virttest.qemu_devices.qdevices.QDrive")

This is a variant for -drive without ‘addr’ support

 `set_param`(*option*, *value*, *option\_type=None*)[¶](#virttest.qemu_devices.qdevices.QOldDrive.set_param "Permalink to this definition")  
Ignore addr parameters as they are not supported by old qemus

 *class*`virttest.qemu_devices.qdevices.``QRHDrive`(*aobject*)[¶](#virttest.qemu_devices.qdevices.QRHDrive "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QDrive`](#virttest.qemu_devices.qdevices.QDrive "virttest.qemu_devices.qdevices.QDrive")

Representation of the ‘-drive’ qemu object with RedHat hotplug support.

 `get_children`()[¶](#virttest.qemu_devices.qdevices.QRHDrive.get_children "Permalink to this definition")  
Device bus should be removed too

 `hotplug_hmp`()[¶](#virttest.qemu_devices.qdevices.QRHDrive.hotplug_hmp "Permalink to this definition")  
Returns:

the hotplug monitor command

 `hotplug_qmp`()[¶](#virttest.qemu_devices.qdevices.QRHDrive.hotplug_qmp "Permalink to this definition")  
Returns:

the hotplug monitor command

 `unplug_hmp`()[¶](#virttest.qemu_devices.qdevices.QRHDrive.unplug_hmp "Permalink to this definition")  
Returns:

the unplug monitor command

 `unplug_hook`()[¶](#virttest.qemu_devices.qdevices.QRHDrive.unplug_hook "Permalink to this definition")  
Devices from this bus are not removed, only ‘drive’ is set to None.

 `unplug_qmp`()[¶](#virttest.qemu_devices.qdevices.QRHDrive.unplug_qmp "Permalink to this definition")  
Returns:

the unplug monitor command

 `unplug_unhook`()[¶](#virttest.qemu_devices.qdevices.QRHDrive.unplug_unhook "Permalink to this definition")  
Set back the previous ‘drive’ (unsafe, using the last value)

 *class*`virttest.qemu_devices.qdevices.``QStringDevice`(*dev\_type='dummy'*, *params=None*, *aobject=None*, *parent\_bus=None*, *child\_bus=None*, *cmdline=''*, *cmdline\_nd=None*)[¶](#virttest.qemu_devices.qdevices.QStringDevice "Permalink to this definition")  
Bases: [`virttest.qemu_devices.qdevices.QBaseDevice`](#virttest.qemu_devices.qdevices.QBaseDevice "virttest.qemu_devices.qdevices.QBaseDevice")

General device which allows to specify methods by fixed or parametrizable strings in this format:

    "%(type)s,id=%(id)s,addr=%(addr)s"

`params` will be used to subst `%()s`

Parameters:

-   **dev\_type** – type of this component
-   **params** – component’s parameters
-   **aobject** – Autotest object which is associated with this device
-   **parent\_bus** – bus(es), in which this device is plugged in
-   **child\_bus** – bus, which this device provides
-   **cmdline** – cmdline string

 `cmdline`()[¶](#virttest.qemu_devices.qdevices.QStringDevice.cmdline "Permalink to this definition")  
Returns:

cmdline command to define this device

 `cmdline_nd`()[¶](#virttest.qemu_devices.qdevices.QStringDevice.cmdline_nd "Permalink to this definition")  
Command line without dynamic parameters.

Returns:

cmdline command to define this device without dynamic parameters.

virttest.qemu\_devices.utils module[¶](#module-virttest.qemu_devices.utils "Permalink to this headline")
--------------------------------------------------------------------------------------------------------

Shared classes and functions (exceptions, ...)

copyright:

2013 Red Hat Inc.

 *exception*`virttest.qemu_devices.utils.``DeviceError`[¶](#virttest.qemu_devices.utils.DeviceError "Permalink to this definition")  
Bases: `exceptions.Exception`

General device exception

 *exception*`virttest.qemu_devices.utils.``DeviceHotplugError`(*device*, *reason*, *vmdev*, *ver\_out=None*)[¶](#virttest.qemu_devices.utils.DeviceHotplugError "Permalink to this definition")  
Bases: [`virttest.qemu_devices.utils.DeviceInsertError`](#virttest.qemu_devices.utils.DeviceInsertError "virttest.qemu_devices.utils.DeviceInsertError")

Fail to hotplug device

 *exception*`virttest.qemu_devices.utils.``DeviceInsertError`(*device*, *reason*, *vmdev*)[¶](#virttest.qemu_devices.utils.DeviceInsertError "Permalink to this definition")  
Bases: [`virttest.qemu_devices.utils.DeviceError`](#virttest.qemu_devices.utils.DeviceError "virttest.qemu_devices.utils.DeviceError")

Fail to insert device

 *exception*`virttest.qemu_devices.utils.``DeviceRemoveError`(*device*, *reason*, *vmdev*)[¶](#virttest.qemu_devices.utils.DeviceRemoveError "Permalink to this definition")  
Bases: [`virttest.qemu_devices.utils.DeviceInsertError`](#virttest.qemu_devices.utils.DeviceInsertError "virttest.qemu_devices.utils.DeviceInsertError")

Fail to remove device

 *exception*`virttest.qemu_devices.utils.``DeviceUnplugError`(*device*, *reason*, *vmdev*)[¶](#virttest.qemu_devices.utils.DeviceUnplugError "Permalink to this definition")  
Bases: [`virttest.qemu_devices.utils.DeviceHotplugError`](#virttest.qemu_devices.utils.DeviceHotplugError "virttest.qemu_devices.utils.DeviceHotplugError")

Fail to unplug device

 `virttest.qemu_devices.utils.``none_or_int`(*value*)[¶](#virttest.qemu_devices.utils.none_or_int "Permalink to this definition")  
Helper fction which returns None or int()

Module contents[¶](#module-virttest.qemu_devices "Permalink to this headline")
------------------------------------------------------------------------------

### [Table Of Contents](../index.html)

-   [virttest.qemu\_devices package](#)
    -   [Submodules](#submodules)
    -   [virttest.qemu\_devices.qbuses module](#module-virttest.qemu_devices.qbuses)
    -   [virttest.qemu\_devices.qcontainer module](#module-virttest.qemu_devices.qcontainer)
    -   [virttest.qemu\_devices.qdevices module](#module-virttest.qemu_devices.qdevices)
    -   [virttest.qemu\_devices.utils module](#module-virttest.qemu_devices.utils)
    -   [Module contents](#module-virttest.qemu_devices)

#### Previous topic

[virttest.libvirt\_xml.nwfilter\_protocols package](virttest.libvirt_xml.nwfilter_protocols.html "previous chapter")

#### Next topic

[virttest.remote\_commander package](virttest.remote_commander.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.qemu_devices.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.remote_commander.html "virttest.remote_commander package") |
-   [previous](virttest.libvirt_xml.nwfilter_protocols.html "virttest.libvirt_xml.nwfilter_protocols package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
