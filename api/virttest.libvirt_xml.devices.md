### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.libvirt_xml.nwfilter_protocols.html "virttest.libvirt_xml.nwfilter_protocols package") |
-   [previous](virttest.libvirt_xml.html "virttest.libvirt_xml package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.libvirt\_xml package](virttest.libvirt_xml.html) »

virttest.libvirt\_xml.devices package[¶](#virttest-libvirt-xml-devices-package "Permalink to this headline")
============================================================================================================

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.libvirt\_xml.devices.address module[¶](#module-virttest.libvirt_xml.devices.address "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------------

Address device / device descriptor class

[http://libvirt.org/formatdomain.html\#elementsAddress](http://libvirt.org/formatdomain.html#elementsAddress)

 *class*`virttest.libvirt_xml.devices.address.``Address`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.address.Address "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `attrs`[¶](#virttest.libvirt_xml.devices.address.Address.attrs "Permalink to this definition")  

 *classmethod*`new_from_dict`(*attributes*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.address.Address.new_from_dict "Permalink to this definition")  

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.address.Address.new_from_element "Permalink to this definition")  

virttest.libvirt\_xml.devices.base module[¶](#module-virttest.libvirt_xml.devices.base "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------

Common base classes for devices

 *class*`virttest.libvirt_xml.devices.base.``StubDeviceMeta`(*mcs*, *name*, *bases*, *dct*)[¶](#virttest.libvirt_xml.devices.base.StubDeviceMeta "Permalink to this definition")  
Bases: `type`

Metaclass for generating stub Device classes where not fully implemented yet

Configuration for new class

 `warning_issued`*= False*[¶](#virttest.libvirt_xml.devices.base.StubDeviceMeta.warning_issued "Permalink to this definition")  

 *class*`virttest.libvirt_xml.devices.base.``TypedDeviceBase`(*device\_tag*, *type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.base.TypedDeviceBase "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.UntypedDeviceBase`](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "virttest.libvirt_xml.devices.base.UntypedDeviceBase")

Base class implementing common functions for all device XML w/o a type attr.

Initialize Typed device instance’s basic XML with type\_name & device\_tag

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.base.TypedDeviceBase.new_from_element "Permalink to this definition")  
Hides type\_name from superclass new\_from\_element().

 `type_name`[¶](#virttest.libvirt_xml.devices.base.TypedDeviceBase.type_name "Permalink to this definition")  

 *class*`virttest.libvirt_xml.devices.base.``UntypedDeviceBase`(*device\_tag*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Base class implementing common functions for all device XML w/o a type attr.

Initialize untyped device instance’s basic XML with device\_tag

 `device_tag`[¶](#virttest.libvirt_xml.devices.base.UntypedDeviceBase.device_tag "Permalink to this definition")  

 `from_element`(*element*)[¶](#virttest.libvirt_xml.devices.base.UntypedDeviceBase.from_element "Permalink to this definition")  
Stateful component to helper method for new\_from\_element.

 *classmethod*`new_from_dict`(*properties*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.base.UntypedDeviceBase.new_from_dict "Permalink to this definition")  
Create a new device XML instance from a dict-like object

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.base.UntypedDeviceBase.new_from_element "Permalink to this definition")  
Create a new device XML instance from an single ElementTree element

virttest.libvirt\_xml.devices.channel module[¶](#module-virttest.libvirt_xml.devices.channel "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------------

Classes to support XML for channel devices

[http://libvirt.org/formatdomain.html\#elementCharSerial](http://libvirt.org/formatdomain.html#elementCharSerial)

 *class*`virttest.libvirt_xml.devices.channel.``Channel`(*type\_name='unix'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.channel.Channel "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.character.CharacterBase`](#virttest.libvirt_xml.devices.character.CharacterBase "virttest.libvirt_xml.devices.character.CharacterBase")

 `address`[¶](#virttest.libvirt_xml.devices.channel.Channel.address "Permalink to this definition")  

 `alias`[¶](#virttest.libvirt_xml.devices.channel.Channel.alias "Permalink to this definition")  

 `source`[¶](#virttest.libvirt_xml.devices.channel.Channel.source "Permalink to this definition")  

 `target`[¶](#virttest.libvirt_xml.devices.channel.Channel.target "Permalink to this definition")  

virttest.libvirt\_xml.devices.character module[¶](#module-virttest.libvirt_xml.devices.character "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------------------

Generic character device support for serial, parallel, channel, and console

[http://libvirt.org/formatdomain.html\#elementCharSerial](http://libvirt.org/formatdomain.html#elementCharSerial)

 *class*`virttest.libvirt_xml.devices.character.``CharacterBase`(*device\_tag*, *type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.character.CharacterBase "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

Initialize Typed device instance’s basic XML with type\_name & device\_tag

 `add_source`(*\*\*attributes*)[¶](#virttest.libvirt_xml.devices.character.CharacterBase.add_source "Permalink to this definition")  
Convenience method for appending a source from dictionary of attributes

 `add_target`(*\*\*attributes*)[¶](#virttest.libvirt_xml.devices.character.CharacterBase.add_target "Permalink to this definition")  
Convenience method for appending a target from dictionary of attributes

 `del_sources`()[¶](#virttest.libvirt_xml.devices.character.CharacterBase.del_sources "Permalink to this definition")  
Remove the list of dictionaries containing each source’s attributes.

 `del_targets`()[¶](#virttest.libvirt_xml.devices.character.CharacterBase.del_targets "Permalink to this definition")  
Remove the list of dictionaries containing each target’s attributes.

 `get_sources`()[¶](#virttest.libvirt_xml.devices.character.CharacterBase.get_sources "Permalink to this definition")  
Return a list of dictionaries containing each source’s attributes.

 `get_targets`()[¶](#virttest.libvirt_xml.devices.character.CharacterBase.get_targets "Permalink to this definition")  
Return a list of dictionaries containing each target’s attributes.

 `set_sources`(*value*)[¶](#virttest.libvirt_xml.devices.character.CharacterBase.set_sources "Permalink to this definition")  
Set all sources to the value list of dictionaries of source attributes.

 `set_targets`(*value*)[¶](#virttest.libvirt_xml.devices.character.CharacterBase.set_targets "Permalink to this definition")  
Set all sources to the value list of dictionaries of target attributes.

 `sources`[¶](#virttest.libvirt_xml.devices.character.CharacterBase.sources "Permalink to this definition")  

 `targets`[¶](#virttest.libvirt_xml.devices.character.CharacterBase.targets "Permalink to this definition")  

 `update_source`(*index*, *\*\*attributes*)[¶](#virttest.libvirt_xml.devices.character.CharacterBase.update_source "Permalink to this definition")  
Convenience method for merging values into a source’s attributes

 `update_target`(*index*, *\*\*attributes*)[¶](#virttest.libvirt_xml.devices.character.CharacterBase.update_target "Permalink to this definition")  
Convenience method for merging values into a target’s attributes

virttest.libvirt\_xml.devices.console module[¶](#module-virttest.libvirt_xml.devices.console "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------------

Console device support class(es)

[http://libvirt.org/formatdomain.html\#elementCharSerial](http://libvirt.org/formatdomain.html#elementCharSerial)

 *class*`virttest.libvirt_xml.devices.console.``Console`(*type\_name='pty'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.console.Console "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.character.CharacterBase`](#virttest.libvirt_xml.devices.character.CharacterBase "virttest.libvirt_xml.devices.character.CharacterBase")

 *static*`marshal_from_sources`(*item*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.console.Console.marshal_from_sources "Permalink to this definition")  
Convert a dict to console source attributes.

 *static*`marshal_to_sources`(*tag*, *attr\_dict*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.console.Console.marshal_to_sources "Permalink to this definition")  
Convert a source tag and attributes to a dict.

 `protocol_type`[¶](#virttest.libvirt_xml.devices.console.Console.protocol_type "Permalink to this definition")  

 `sources`[¶](#virttest.libvirt_xml.devices.console.Console.sources "Permalink to this definition")  

 `target_port`[¶](#virttest.libvirt_xml.devices.console.Console.target_port "Permalink to this definition")  

 `target_type`[¶](#virttest.libvirt_xml.devices.console.Console.target_type "Permalink to this definition")  

virttest.libvirt\_xml.devices.controller module[¶](#module-virttest.libvirt_xml.devices.controller "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------------------

controller device support class(es)

[http://libvirt.org/formatdomain.html\#elementsControllers](http://libvirt.org/formatdomain.html#elementsControllers)

 *class*`virttest.libvirt_xml.devices.controller.``Controller`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.controller.Controller "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 *class*`Address`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.controller.Controller.Address "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `attrs`[¶](#virttest.libvirt_xml.devices.controller.Controller.Address.attrs "Permalink to this definition")  

 *classmethod*`new_from_dict`(*attributes*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.controller.Controller.Address.new_from_dict "Permalink to this definition")  

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.controller.Controller.Address.new_from_element "Permalink to this definition")  

 `Controller.``address`[¶](#virttest.libvirt_xml.devices.controller.Controller.address "Permalink to this definition")  

 `Controller.``alias`[¶](#virttest.libvirt_xml.devices.controller.Controller.alias "Permalink to this definition")  

 `Controller.``driver`[¶](#virttest.libvirt_xml.devices.controller.Controller.driver "Permalink to this definition")  

 `Controller.``index`[¶](#virttest.libvirt_xml.devices.controller.Controller.index "Permalink to this definition")  

 `Controller.``model`[¶](#virttest.libvirt_xml.devices.controller.Controller.model "Permalink to this definition")  

 `Controller.``new_controller_address`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.controller.Controller.new_controller_address "Permalink to this definition")  
Return a new controller Address instance and set properties from dargs

 `Controller.``pcihole64`[¶](#virttest.libvirt_xml.devices.controller.Controller.pcihole64 "Permalink to this definition")  

 `Controller.``ports`[¶](#virttest.libvirt_xml.devices.controller.Controller.ports "Permalink to this definition")  

 `Controller.``target`[¶](#virttest.libvirt_xml.devices.controller.Controller.target "Permalink to this definition")  

 `Controller.``type`[¶](#virttest.libvirt_xml.devices.controller.Controller.type "Permalink to this definition")  

 `Controller.``vectors`[¶](#virttest.libvirt_xml.devices.controller.Controller.vectors "Permalink to this definition")  

virttest.libvirt\_xml.devices.disk module[¶](#module-virttest.libvirt_xml.devices.disk "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------

disk device support class(es)

[http://libvirt.org/formatdomain.html\#elementsDisks](http://libvirt.org/formatdomain.html#elementsDisks)

 *class*`virttest.libvirt_xml.devices.disk.``Disk`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.disk.Disk "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

Disk device XML class

Properties:  
device:  
string, how exposted to guest

rawio:  
string (yes/no), disk needs rawio capability

sgio:  
string, “filtered” or “unfiltered”

snapshot:  
string, “yes”, “no”, “internal” or “external”

wwn:  
string.

serial:  
string.

vendor:  
string.

product:  
string.

driver:  
dict, keys: name, type, cache, error\_policy, io, ioeventfd, event\_idx, copy\_on\_read, discard

target:  
dict, keys: dev, bus, tray

blockio:  
dict, keys: logical\_block\_size, physical\_block\_size

geometry:  
dict, keys: cyls, heads, secs, trans

address:  
libvirt\_xml.devices.Address instance

boot:  
string, boot order number to use if not using boot in os element

readonly:  
bool, True/False

transient:  
bool, True/False

share:  
bool, True/False

mirror:  
bool, read-only, True if block copy started

ready:  
bool, read-only, True if disk ready for pivot

iotune:  
libvirt\_xml.devices.Disk.IOTune instance

source:  
libvirt\_xml.devices.Disk.DiskSource instance

encryption:  
libvirt\_xml.devices.Disk.Encryption instance.

 *class*`Address`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.disk.Disk.Address "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `attrs`[¶](#virttest.libvirt_xml.devices.disk.Disk.Address.attrs "Permalink to this definition")  

 *classmethod*`new_from_dict`(*attributes*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.disk.Disk.Address.new_from_dict "Permalink to this definition")  

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.disk.Disk.Address.new_from_element "Permalink to this definition")  

 *class*`Disk.``Auth`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*, *auth\_user=''*)[¶](#virttest.libvirt_xml.devices.disk.Disk.Auth "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Auth device XML class

Properties:

auth\_user:  
string, attribute of auth tag

secret\_type:  
string, attribute of secret tag, sub-tag of the auth tag

secret\_uuid:  
string, attribute of secret tag, sub-tag of the auth tag

secret\_usage:  
string, attribute of secret tag, sub-tag of the auth tag

 `auth_user`[¶](#virttest.libvirt_xml.devices.disk.Disk.Auth.auth_user "Permalink to this definition")  

 `secret_type`[¶](#virttest.libvirt_xml.devices.disk.Disk.Auth.secret_type "Permalink to this definition")  

 `secret_usage`[¶](#virttest.libvirt_xml.devices.disk.Disk.Auth.secret_usage "Permalink to this definition")  

 `secret_uuid`[¶](#virttest.libvirt_xml.devices.disk.Disk.Auth.secret_uuid "Permalink to this definition")  

 *class*`Disk.``DiskSource`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.disk.Disk.DiskSource "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Disk source device XML class

Properties:

attrs: Dictionary of attributes, qualifying the disk type seclabels: list of libvirt\_xml.devices.seclabel.Seclabel instances hosts: list of dictionaries describing network host properties

 `attrs`[¶](#virttest.libvirt_xml.devices.disk.Disk.DiskSource.attrs "Permalink to this definition")  

 `config_file`[¶](#virttest.libvirt_xml.devices.disk.Disk.DiskSource.config_file "Permalink to this definition")  

 `hosts`[¶](#virttest.libvirt_xml.devices.disk.Disk.DiskSource.hosts "Permalink to this definition")  

 *static*`marshal_from_host`(*item*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.disk.Disk.DiskSource.marshal_from_host "Permalink to this definition")  
Convert a dictionary into a tag + attributes

 *static*`marshal_from_seclabel`(*item*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.disk.Disk.DiskSource.marshal_from_seclabel "Permalink to this definition")  
Convert a Seclabel instance into tag + attributes

 *static*`marshal_to_host`(*tag*, *attr\_dict*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.disk.Disk.DiskSource.marshal_to_host "Permalink to this definition")  
Convert a tag + attributes into a dictionary

 *static*`marshal_to_seclabel`(*tag*, *attr\_dict*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.disk.Disk.DiskSource.marshal_to_seclabel "Permalink to this definition")  
Convert a tag + attributes into a Seclabel instance

 `seclabels`[¶](#virttest.libvirt_xml.devices.disk.Disk.DiskSource.seclabels "Permalink to this definition")  

 `snapshot_name`[¶](#virttest.libvirt_xml.devices.disk.Disk.DiskSource.snapshot_name "Permalink to this definition")  

 *class*`Disk.``Encryption`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.disk.Disk.Encryption "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Encryption device XML class

Properties:

encryption:  
string.

secret:  
dict, keys: type, uuid

 `encryption`[¶](#virttest.libvirt_xml.devices.disk.Disk.Encryption.encryption "Permalink to this definition")  

 `secret`[¶](#virttest.libvirt_xml.devices.disk.Disk.Encryption.secret "Permalink to this definition")  

 *class*`Disk.``IOTune`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.disk.Disk.IOTune "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

IOTune device XML class

Properties:

total\_bytes\_sec: str(int) read\_bytes\_sec: str(int) write\_bytes\_sec: str(int) total\_iops\_sec: str(int) read\_iops\_sec: str(int) write\_iops\_sec: str(int)

 `read_bytes_sec`[¶](#virttest.libvirt_xml.devices.disk.Disk.IOTune.read_bytes_sec "Permalink to this definition")  

 `read_iops_sec`[¶](#virttest.libvirt_xml.devices.disk.Disk.IOTune.read_iops_sec "Permalink to this definition")  

 `total_bytes_sec`[¶](#virttest.libvirt_xml.devices.disk.Disk.IOTune.total_bytes_sec "Permalink to this definition")  

 `total_iops_sec`[¶](#virttest.libvirt_xml.devices.disk.Disk.IOTune.total_iops_sec "Permalink to this definition")  

 `write_bytes_sec`[¶](#virttest.libvirt_xml.devices.disk.Disk.IOTune.write_bytes_sec "Permalink to this definition")  

 `write_iops_sec`[¶](#virttest.libvirt_xml.devices.disk.Disk.IOTune.write_iops_sec "Permalink to this definition")  

 `Disk.``address`[¶](#virttest.libvirt_xml.devices.disk.Disk.address "Permalink to this definition")  

 `Disk.``auth`[¶](#virttest.libvirt_xml.devices.disk.Disk.auth "Permalink to this definition")  

 `Disk.``blockio`[¶](#virttest.libvirt_xml.devices.disk.Disk.blockio "Permalink to this definition")  

 `Disk.``boot`[¶](#virttest.libvirt_xml.devices.disk.Disk.boot "Permalink to this definition")  

 `Disk.``device`[¶](#virttest.libvirt_xml.devices.disk.Disk.device "Permalink to this definition")  

 `Disk.``driver`[¶](#virttest.libvirt_xml.devices.disk.Disk.driver "Permalink to this definition")  

 `Disk.``encryption`[¶](#virttest.libvirt_xml.devices.disk.Disk.encryption "Permalink to this definition")  

 `Disk.``geometry`[¶](#virttest.libvirt_xml.devices.disk.Disk.geometry "Permalink to this definition")  

 `Disk.``iotune`[¶](#virttest.libvirt_xml.devices.disk.Disk.iotune "Permalink to this definition")  

 `Disk.``mirror`[¶](#virttest.libvirt_xml.devices.disk.Disk.mirror "Permalink to this definition")  

 `Disk.``new_auth`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.disk.Disk.new_auth "Permalink to this definition")  
Return a new disk auth instance and set properties from dargs

 `Disk.``new_disk_address`(*type\_name='drive'*, *\*\*dargs*)[¶](#virttest.libvirt_xml.devices.disk.Disk.new_disk_address "Permalink to this definition")  
Return a new disk Address instance and set properties from dargs

 `Disk.``new_disk_source`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.disk.Disk.new_disk_source "Permalink to this definition")  
Return a new disk source instance and set properties from dargs

 `Disk.``new_encryption`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.disk.Disk.new_encryption "Permalink to this definition")  
Return a new disk encryption instance and set properties from dargs

 `Disk.``new_iotune`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.disk.Disk.new_iotune "Permalink to this definition")  
Return a new disk IOTune instance and set properties from dargs

 `Disk.``product`[¶](#virttest.libvirt_xml.devices.disk.Disk.product "Permalink to this definition")  

 `Disk.``rawio`[¶](#virttest.libvirt_xml.devices.disk.Disk.rawio "Permalink to this definition")  

 `Disk.``readonly`[¶](#virttest.libvirt_xml.devices.disk.Disk.readonly "Permalink to this definition")  

 `Disk.``ready`[¶](#virttest.libvirt_xml.devices.disk.Disk.ready "Permalink to this definition")  

 `Disk.``serial`[¶](#virttest.libvirt_xml.devices.disk.Disk.serial "Permalink to this definition")  

 `Disk.``sgio`[¶](#virttest.libvirt_xml.devices.disk.Disk.sgio "Permalink to this definition")  

 `Disk.``share`[¶](#virttest.libvirt_xml.devices.disk.Disk.share "Permalink to this definition")  

 `Disk.``snapshot`[¶](#virttest.libvirt_xml.devices.disk.Disk.snapshot "Permalink to this definition")  

 `Disk.``source`[¶](#virttest.libvirt_xml.devices.disk.Disk.source "Permalink to this definition")  

 `Disk.``target`[¶](#virttest.libvirt_xml.devices.disk.Disk.target "Permalink to this definition")  

 `Disk.``transient`[¶](#virttest.libvirt_xml.devices.disk.Disk.transient "Permalink to this definition")  

 `Disk.``vendor`[¶](#virttest.libvirt_xml.devices.disk.Disk.vendor "Permalink to this definition")  

 `Disk.``wwn`[¶](#virttest.libvirt_xml.devices.disk.Disk.wwn "Permalink to this definition")  

virttest.libvirt\_xml.devices.emulator module[¶](#module-virttest.libvirt_xml.devices.emulator "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------------

Support for the pseudo ‘emulator’ device XML

[http://libvirt.org/formatdomain.html\#elementsDevices](http://libvirt.org/formatdomain.html#elementsDevices)

 *class*`virttest.libvirt_xml.devices.emulator.``Emulator`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.emulator.Emulator "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.UntypedDeviceBase`](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "virttest.libvirt_xml.devices.base.UntypedDeviceBase")

 `path`[¶](#virttest.libvirt_xml.devices.emulator.Emulator.path "Permalink to this definition")  

virttest.libvirt\_xml.devices.filesystem module[¶](#module-virttest.libvirt_xml.devices.filesystem "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------------------

filesystem device support class(es)

[http://libvirt.org/formatdomain.html\#elementsFilesystems](http://libvirt.org/formatdomain.html#elementsFilesystems)

 *class*`virttest.libvirt_xml.devices.filesystem.``Filesystem`(*type\_name='mount'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.filesystem.Filesystem "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `accessmode`[¶](#virttest.libvirt_xml.devices.filesystem.Filesystem.accessmode "Permalink to this definition")  

 `source`[¶](#virttest.libvirt_xml.devices.filesystem.Filesystem.source "Permalink to this definition")  

 `target`[¶](#virttest.libvirt_xml.devices.filesystem.Filesystem.target "Permalink to this definition")  

virttest.libvirt\_xml.devices.graphics module[¶](#module-virttest.libvirt_xml.devices.graphics "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------------

graphics framebuffer device support class(es)

[http://libvirt.org/formatdomain.html\#elementsGraphics](http://libvirt.org/formatdomain.html#elementsGraphics)

 *class*`virttest.libvirt_xml.devices.graphics.``Graphics`(*type\_name='vnc'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.graphics.Graphics "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `add_channel`(*\*\*attributes*)[¶](#virttest.libvirt_xml.devices.graphics.Graphics.add_channel "Permalink to this definition")  
Convenience method for appending channel from dictionary of attributes

 *static*`add_graphic`(*vm\_name*, *passwd=None*, *graphic='vnc'*, *add\_channel=False*)[¶](#virttest.libvirt_xml.devices.graphics.Graphics.add_graphic "Permalink to this definition")  
Add spice ssl or vnc graphic with passwd

Parameters:

-   **vm\_name** – name of vm
-   **passwd** – password for graphic
-   **graphic** – graphic type, spice or vnc
-   **add\_channel** – add channel for spice

 `add_listens`(*\*\*attributes*)[¶](#virttest.libvirt_xml.devices.graphics.Graphics.add_listens "Permalink to this definition")  
Convenience method for appending listens from dictionary of attributes

 `autoport`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.autoport "Permalink to this definition")  

 *static*`change_graphic_type_passwd`(*vm\_name*, *graphic*, *passwd=None*)[¶](#virttest.libvirt_xml.devices.graphics.Graphics.change_graphic_type_passwd "Permalink to this definition")  
Change the graphic type name and passwd

Parameters:

-   **vm\_name** – name of vm
-   **graphic** – graphic type, spice or vnc
-   **passwd** – password for graphic

 `channel`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.channel "Permalink to this definition")  

 `defaultMode`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.defaultMode "Permalink to this definition")  

 `del_channel`()[¶](#virttest.libvirt_xml.devices.graphics.Graphics.del_channel "Permalink to this definition")  
Remove the list of dictionaries containing each channel’s attributes

 *static*`del_graphic`(*vm\_name*)[¶](#virttest.libvirt_xml.devices.graphics.Graphics.del_graphic "Permalink to this definition")  
Del original graphic device

Parameters:

**vm\_name** – name of vm

 `del_listens`()[¶](#virttest.libvirt_xml.devices.graphics.Graphics.del_listens "Permalink to this definition")  
Remove the list of dictionaries containing each listen’s attributes

 `get_channel`()[¶](#virttest.libvirt_xml.devices.graphics.Graphics.get_channel "Permalink to this definition")  
Return a list of dictionaries containing each channel’s attributes

 `get_listens`()[¶](#virttest.libvirt_xml.devices.graphics.Graphics.get_listens "Permalink to this definition")  
Return a list of dictionaries containing each listen’s attributes

 `image_compression`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.image_compression "Permalink to this definition")  

 `jpeg_compression`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.jpeg_compression "Permalink to this definition")  

 `listen`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.listen "Permalink to this definition")  

 `listen_addr`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.listen_addr "Permalink to this definition")  

 `listen_type`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.listen_type "Permalink to this definition")  

 `listens`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.listens "Permalink to this definition")  

 `passwd`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.passwd "Permalink to this definition")  

 `playback_compression`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.playback_compression "Permalink to this definition")  

 `port`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.port "Permalink to this definition")  

 `set_channel`(*value*)[¶](#virttest.libvirt_xml.devices.graphics.Graphics.set_channel "Permalink to this definition")  
Set all channel to the value list of dictionaries of channel attributes

 `set_listens`(*value*)[¶](#virttest.libvirt_xml.devices.graphics.Graphics.set_listens "Permalink to this definition")  
Set all listens to the value list of dictionaries of listen attributes

 `tlsPort`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.tlsPort "Permalink to this definition")  

 `zlib_compression`[¶](#virttest.libvirt_xml.devices.graphics.Graphics.zlib_compression "Permalink to this definition")  

virttest.libvirt\_xml.devices.hostdev module[¶](#module-virttest.libvirt_xml.devices.hostdev "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------------

hostdev device support class(es)

[http://libvirt.org/formatdomain.html\#elementsHostDev](http://libvirt.org/formatdomain.html#elementsHostDev)

 *class*`virttest.libvirt_xml.devices.hostdev.``Hostdev`(*type\_name='hostdev'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 *class*`Source`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

 *class*`UntypedAddress`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.UntypedAddress "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.UntypedDeviceBase`](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "virttest.libvirt_xml.devices.base.UntypedDeviceBase")

 `bus`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.UntypedAddress.bus "Permalink to this definition")  

 `device`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.UntypedAddress.device "Permalink to this definition")  

 `domain`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.UntypedAddress.domain "Permalink to this definition")  

 `function`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.UntypedAddress.function "Permalink to this definition")  

 `slot`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.UntypedAddress.slot "Permalink to this definition")  

 `target`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.UntypedAddress.target "Permalink to this definition")  

 `unit`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.UntypedAddress.unit "Permalink to this definition")  

 `Hostdev.Source.``adapter_name`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.adapter_name "Permalink to this definition")  

 `Hostdev.Source.``new_untyped_address`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.new_untyped_address "Permalink to this definition")  

 `Hostdev.Source.``product_id`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.product_id "Permalink to this definition")  

 `Hostdev.Source.``untyped_address`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.untyped_address "Permalink to this definition")  

 `Hostdev.Source.``vendor_id`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.Source.vendor_id "Permalink to this definition")  

 `Hostdev.``boot_order`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.boot_order "Permalink to this definition")  

 `Hostdev.``hostdev_type`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.hostdev_type "Permalink to this definition")  

 `Hostdev.``managed`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.managed "Permalink to this definition")  

 `Hostdev.``mode`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.mode "Permalink to this definition")  

 `Hostdev.``new_source`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.new_source "Permalink to this definition")  

 `Hostdev.``source`[¶](#virttest.libvirt_xml.devices.hostdev.Hostdev.source "Permalink to this definition")  

virttest.libvirt\_xml.devices.hub module[¶](#module-virttest.libvirt_xml.devices.hub "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------

hub device support class(es)

[http://libvirt.org/formatdomain.html\#elementsHub](http://libvirt.org/formatdomain.html#elementsHub)

 *class*`virttest.libvirt_xml.devices.hub.``Hub`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.hub.Hub "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 *class*`Address`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.hub.Hub.Address "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `attrs`[¶](#virttest.libvirt_xml.devices.hub.Hub.Address.attrs "Permalink to this definition")  

 *classmethod*`new_from_dict`(*attributes*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.hub.Hub.Address.new_from_dict "Permalink to this definition")  

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.hub.Hub.Address.new_from_element "Permalink to this definition")  

 `Hub.``address`[¶](#virttest.libvirt_xml.devices.hub.Hub.address "Permalink to this definition")  

 `Hub.``new_hub_address`(*type\_name='usb'*, *\*\*dargs*)[¶](#virttest.libvirt_xml.devices.hub.Hub.new_hub_address "Permalink to this definition")  
Return a new hub Address instance and set properties from dargs

virttest.libvirt\_xml.devices.input module[¶](#module-virttest.libvirt_xml.devices.input "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------

input device support class(es)

[http://libvirt.org/formatdomain.html\#elementsInput](http://libvirt.org/formatdomain.html#elementsInput)

 *class*`virttest.libvirt_xml.devices.input.``Input`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.input.Input "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 *class*`Address`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.input.Input.Address "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `attrs`[¶](#virttest.libvirt_xml.devices.input.Input.Address.attrs "Permalink to this definition")  

 *classmethod*`new_from_dict`(*attributes*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.input.Input.Address.new_from_dict "Permalink to this definition")  

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.input.Input.Address.new_from_element "Permalink to this definition")  

 `Input.``address`[¶](#virttest.libvirt_xml.devices.input.Input.address "Permalink to this definition")  

 `Input.``input_bus`[¶](#virttest.libvirt_xml.devices.input.Input.input_bus "Permalink to this definition")  

 `Input.``new_input_address`(*type\_name='usb'*, *\*\*dargs*)[¶](#virttest.libvirt_xml.devices.input.Input.new_input_address "Permalink to this definition")  
Return a new input Address instance and set properties from dargs

virttest.libvirt\_xml.devices.interface module[¶](#module-virttest.libvirt_xml.devices.interface "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------------------

interface device support class(es)

[http://libvirt.org/formatdomain.html\#elementsNICS](http://libvirt.org/formatdomain.html#elementsNICS) [http://libvirt.org/formatnwfilter.html\#nwfconceptsvars](http://libvirt.org/formatnwfilter.html#nwfconceptsvars)

 *class*`virttest.libvirt_xml.devices.interface.``Interface`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.interface.Interface "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 *class*`Address`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.interface.Interface.Address "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `attrs`[¶](#virttest.libvirt_xml.devices.interface.Interface.Address.attrs "Permalink to this definition")  

 *classmethod*`new_from_dict`(*attributes*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.interface.Interface.Address.new_from_dict "Permalink to this definition")  

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.interface.Interface.Address.new_from_element "Permalink to this definition")  

 *class*`Interface.``Bandwidth`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.interface.Interface.Bandwidth "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Interface bandwidth xml class.

Properties:

inbound:  
dict. Keys: average, peak, floor, burst

outbound:  
dict. Keys: average, peak, floor, burst

 `inbound`[¶](#virttest.libvirt_xml.devices.interface.Interface.Bandwidth.inbound "Permalink to this definition")  

 `outbound`[¶](#virttest.libvirt_xml.devices.interface.Interface.Bandwidth.outbound "Permalink to this definition")  

 *class*`Interface.``Driver`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.interface.Interface.Driver "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Interface Driver xml class.

Properties:

driver:  
dict.

host:  
dict. Keys: csum, gso, tso4, tso6, ecn, ufo

guest:  
dict. Keys: csum, gso, tso4, tso6, ecn, ufo

 `driver_attr`[¶](#virttest.libvirt_xml.devices.interface.Interface.Driver.driver_attr "Permalink to this definition")  

 `driver_guest`[¶](#virttest.libvirt_xml.devices.interface.Interface.Driver.driver_guest "Permalink to this definition")  

 `driver_host`[¶](#virttest.libvirt_xml.devices.interface.Interface.Driver.driver_host "Permalink to this definition")  

 *class*`Interface.``Filterref`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.interface.Interface.Filterref "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Interface filterref xml class.

Properties:

name:  
string. filter name

parameters:  
list. parameters element dict list

 *static*`marshal_from_parameter`(*item*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.interface.Interface.Filterref.marshal_from_parameter "Permalink to this definition")  
Convert a dictionary into a tag + attributes

 *static*`marshal_to_parameter`(*tag*, *attr\_dict*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.interface.Interface.Filterref.marshal_to_parameter "Permalink to this definition")  
Convert a tag + attributes into a dictionary

 `name`[¶](#virttest.libvirt_xml.devices.interface.Interface.Filterref.name "Permalink to this definition")  

 `parameters`[¶](#virttest.libvirt_xml.devices.interface.Interface.Filterref.parameters "Permalink to this definition")  

 `Interface.``address`[¶](#virttest.libvirt_xml.devices.interface.Interface.address "Permalink to this definition")  

 `Interface.``backend`[¶](#virttest.libvirt_xml.devices.interface.Interface.backend "Permalink to this definition")  

 `Interface.``bandwidth`[¶](#virttest.libvirt_xml.devices.interface.Interface.bandwidth "Permalink to this definition")  

 `Interface.``boot_order`[¶](#virttest.libvirt_xml.devices.interface.Interface.boot_order "Permalink to this definition")  

 `Interface.``driver`[¶](#virttest.libvirt_xml.devices.interface.Interface.driver "Permalink to this definition")  

 `Interface.``filterref`[¶](#virttest.libvirt_xml.devices.interface.Interface.filterref "Permalink to this definition")  

 `Interface.``link_state`[¶](#virttest.libvirt_xml.devices.interface.Interface.link_state "Permalink to this definition")  

 `Interface.``mac_address`[¶](#virttest.libvirt_xml.devices.interface.Interface.mac_address "Permalink to this definition")  

 `Interface.``model`[¶](#virttest.libvirt_xml.devices.interface.Interface.model "Permalink to this definition")  

 `Interface.``new_bandwidth`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.interface.Interface.new_bandwidth "Permalink to this definition")  
Return a new interafce banwidth instance from dargs

 `Interface.``new_driver`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.interface.Interface.new_driver "Permalink to this definition")  
Return a new interafce driver instance from dargs

 `Interface.``new_filterref`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.interface.Interface.new_filterref "Permalink to this definition")  
Return a new interafce filterref instance from dargs

 `Interface.``new_iface_address`(*\*\*dargs*)[¶](#virttest.libvirt_xml.devices.interface.Interface.new_iface_address "Permalink to this definition")  
Return a new interface Address instance and set properties from dargs

 `Interface.``source`[¶](#virttest.libvirt_xml.devices.interface.Interface.source "Permalink to this definition")  

 `Interface.``target`[¶](#virttest.libvirt_xml.devices.interface.Interface.target "Permalink to this definition")  

 `Interface.``virtualport_type`[¶](#virttest.libvirt_xml.devices.interface.Interface.virtualport_type "Permalink to this definition")  

virttest.libvirt\_xml.devices.lease module[¶](#module-virttest.libvirt_xml.devices.lease "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------

lease device support class(es)

[http://libvirt.org/formatdomain.html\#elementsLease](http://libvirt.org/formatdomain.html#elementsLease)

 *class*`virttest.libvirt_xml.devices.lease.``Lease`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.lease.Lease "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.UntypedDeviceBase`](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "virttest.libvirt_xml.devices.base.UntypedDeviceBase")

Initialize stub un-typed device instance

virttest.libvirt\_xml.devices.librarian module[¶](#module-virttest.libvirt_xml.devices.librarian "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------------------

Module to hide underlying device xml handler class implementation

 `virttest.libvirt_xml.devices.librarian.``get`(*name*)[¶](#virttest.libvirt_xml.devices.librarian.get "Permalink to this definition")  
Returns named device xml element’s handler class

Parameters:

**name** – the device name

Returns:

the named device xml element’s handler class

virttest.libvirt\_xml.devices.memballoon module[¶](#module-virttest.libvirt_xml.devices.memballoon "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------------------

memballoon device support class(es)

[http://libvirt.org/formatdomain.html\#elementsMemBalloon](http://libvirt.org/formatdomain.html#elementsMemBalloon)

 *class*`virttest.libvirt_xml.devices.memballoon.``Memballoon`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.memballoon.Memballoon "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.UntypedDeviceBase`](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "virttest.libvirt_xml.devices.base.UntypedDeviceBase")

 `model`[¶](#virttest.libvirt_xml.devices.memballoon.Memballoon.model "Permalink to this definition")  

 `stats_period`[¶](#virttest.libvirt_xml.devices.memballoon.Memballoon.stats_period "Permalink to this definition")  

virttest.libvirt\_xml.devices.memory module[¶](#module-virttest.libvirt_xml.devices.memory "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------------

memory device support class(es)

 *class*`virttest.libvirt_xml.devices.memory.``Memory`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.memory.Memory "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.UntypedDeviceBase`](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "virttest.libvirt_xml.devices.base.UntypedDeviceBase")

 *class*`Address`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.memory.Memory.Address "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `attrs`[¶](#virttest.libvirt_xml.devices.memory.Memory.Address.attrs "Permalink to this definition")  

 *classmethod*`new_from_dict`(*attributes*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.memory.Memory.Address.new_from_dict "Permalink to this definition")  

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.memory.Memory.Address.new_from_element "Permalink to this definition")  

 *class*`Memory.``Source`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.memory.Memory.Source "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Memory source xml class.

Properties:

pagesize:  
int.

pagesize\_unit, nodemask:  
string.

 `nodemask`[¶](#virttest.libvirt_xml.devices.memory.Memory.Source.nodemask "Permalink to this definition")  

 `pagesize`[¶](#virttest.libvirt_xml.devices.memory.Memory.Source.pagesize "Permalink to this definition")  

 `pagesize_unit`[¶](#virttest.libvirt_xml.devices.memory.Memory.Source.pagesize_unit "Permalink to this definition")  

 *class*`Memory.``Target`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.memory.Memory.Target "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Memory target xml class.

Properties:

size, node:  
int.

size\_unit:  
string.

 `node`[¶](#virttest.libvirt_xml.devices.memory.Memory.Target.node "Permalink to this definition")  

 `size`[¶](#virttest.libvirt_xml.devices.memory.Memory.Target.size "Permalink to this definition")  

 `size_unit`[¶](#virttest.libvirt_xml.devices.memory.Memory.Target.size_unit "Permalink to this definition")  

 `Memory.``address`[¶](#virttest.libvirt_xml.devices.memory.Memory.address "Permalink to this definition")  

 `Memory.``mem_model`[¶](#virttest.libvirt_xml.devices.memory.Memory.mem_model "Permalink to this definition")  

 `Memory.``new_mem_address`(*type\_name='dimm'*, *\*\*dargs*)[¶](#virttest.libvirt_xml.devices.memory.Memory.new_mem_address "Permalink to this definition")  
Return a new disk Address instance and set properties from dargs

 `Memory.``source`[¶](#virttest.libvirt_xml.devices.memory.Memory.source "Permalink to this definition")  

 `Memory.``target`[¶](#virttest.libvirt_xml.devices.memory.Memory.target "Permalink to this definition")  

virttest.libvirt\_xml.devices.panic module[¶](#module-virttest.libvirt_xml.devices.panic "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------

panic device support class(es)

[http://libvirt.org/formatdomain.html\#elementsPanic](http://libvirt.org/formatdomain.html#elementsPanic)

 *class*`virttest.libvirt_xml.devices.panic.``Panic`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.panic.Panic "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.UntypedDeviceBase`](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "virttest.libvirt_xml.devices.base.UntypedDeviceBase")

 `addr_bus`[¶](#virttest.libvirt_xml.devices.panic.Panic.addr_bus "Permalink to this definition")  

 `addr_controller`[¶](#virttest.libvirt_xml.devices.panic.Panic.addr_controller "Permalink to this definition")  

 `addr_iobase`[¶](#virttest.libvirt_xml.devices.panic.Panic.addr_iobase "Permalink to this definition")  

 `addr_port`[¶](#virttest.libvirt_xml.devices.panic.Panic.addr_port "Permalink to this definition")  

 `addr_type`[¶](#virttest.libvirt_xml.devices.panic.Panic.addr_type "Permalink to this definition")  

 `model`[¶](#virttest.libvirt_xml.devices.panic.Panic.model "Permalink to this definition")  

virttest.libvirt\_xml.devices.parallel module[¶](#module-virttest.libvirt_xml.devices.parallel "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------------

Parallel device support class(es)

[http://libvirt.org/formatdomain.html\#elementCharSerial](http://libvirt.org/formatdomain.html#elementCharSerial)

 *class*`virttest.libvirt_xml.devices.parallel.``Parallel`(*type\_name='pty'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.parallel.Parallel "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.character.CharacterBase`](#virttest.libvirt_xml.devices.character.CharacterBase "virttest.libvirt_xml.devices.character.CharacterBase")

virttest.libvirt\_xml.devices.redirdev module[¶](#module-virttest.libvirt_xml.devices.redirdev "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------------

redirdev device support class(es)

[http://libvirt.org/formatdomain.html\#elementsRedir](http://libvirt.org/formatdomain.html#elementsRedir)

 *class*`virttest.libvirt_xml.devices.redirdev.``Redirdev`(*type\_name='spicevmc'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.redirdev.Redirdev "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

Initialize stub typed device instance

virttest.libvirt\_xml.devices.rng module[¶](#module-virttest.libvirt_xml.devices.rng "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------

random number generator device support class(es)

[http://libvirt.org/formatdomain.html\#elementsRng](http://libvirt.org/formatdomain.html#elementsRng)

 *class*`virttest.libvirt_xml.devices.rng.``Rng`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.rng.Rng "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.UntypedDeviceBase`](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "virttest.libvirt_xml.devices.base.UntypedDeviceBase")

 *class*`Backend`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.rng.Rng.Backend "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Rng backend xml class.

Properties:

model:  
string. backend model

type:  
string. backend type

 `backend_dev`[¶](#virttest.libvirt_xml.devices.rng.Rng.Backend.backend_dev "Permalink to this definition")  

 `backend_model`[¶](#virttest.libvirt_xml.devices.rng.Rng.Backend.backend_model "Permalink to this definition")  

 `backend_protocol`[¶](#virttest.libvirt_xml.devices.rng.Rng.Backend.backend_protocol "Permalink to this definition")  

 `backend_type`[¶](#virttest.libvirt_xml.devices.rng.Rng.Backend.backend_type "Permalink to this definition")  

 *static*`marshal_from_source`(*item*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.rng.Rng.Backend.marshal_from_source "Permalink to this definition")  
Convert a dictionary into a tag + attributes

 *static*`marshal_to_source`(*tag*, *attr\_dict*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.rng.Rng.Backend.marshal_to_source "Permalink to this definition")  
Convert a tag + attributes into a dictionary

 `source`[¶](#virttest.libvirt_xml.devices.rng.Rng.Backend.source "Permalink to this definition")  

 `Rng.``backend`[¶](#virttest.libvirt_xml.devices.rng.Rng.backend "Permalink to this definition")  

 `Rng.``rate`[¶](#virttest.libvirt_xml.devices.rng.Rng.rate "Permalink to this definition")  

 `Rng.``rng_model`[¶](#virttest.libvirt_xml.devices.rng.Rng.rng_model "Permalink to this definition")  

virttest.libvirt\_xml.devices.seclabel module[¶](#module-virttest.libvirt_xml.devices.seclabel "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------------

seclabel device support class(es)

[http://libvirt.org/formatdomain.html\#seclabel](http://libvirt.org/formatdomain.html#seclabel)

 *class*`virttest.libvirt_xml.devices.seclabel.``Seclabel`(*type\_name='dynamic'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.seclabel.Seclabel "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

Seclabel XML class

Properties:  
model:  
string, security driver model

relabel:  
string, ‘yes’ or ‘no’

baselabel:  
string, base label string

label:  
string, the sec label string

 `baselabel`[¶](#virttest.libvirt_xml.devices.seclabel.Seclabel.baselabel "Permalink to this definition")  

 `label`[¶](#virttest.libvirt_xml.devices.seclabel.Seclabel.label "Permalink to this definition")  

 `model`[¶](#virttest.libvirt_xml.devices.seclabel.Seclabel.model "Permalink to this definition")  

 `relabel`[¶](#virttest.libvirt_xml.devices.seclabel.Seclabel.relabel "Permalink to this definition")  

virttest.libvirt\_xml.devices.serial module[¶](#module-virttest.libvirt_xml.devices.serial "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------------

Classes to support XML for serial devices

[http://libvirt.org/formatdomain.html\#elementCharSerial](http://libvirt.org/formatdomain.html#elementCharSerial)

 *class*`virttest.libvirt_xml.devices.serial.``Serial`(*type\_name='pty'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.serial.Serial "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.character.CharacterBase`](#virttest.libvirt_xml.devices.character.CharacterBase "virttest.libvirt_xml.devices.character.CharacterBase")

 *static*`marshal_from_sources`(*item*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.serial.Serial.marshal_from_sources "Permalink to this definition")  
Convert a dict to serial source attributes.

 *static*`marshal_to_sources`(*tag*, *attr\_dict*, *index*, *libvirtxml*)[¶](#virttest.libvirt_xml.devices.serial.Serial.marshal_to_sources "Permalink to this definition")  
Convert a source tag and attributes to a dict.

 `protocol_type`[¶](#virttest.libvirt_xml.devices.serial.Serial.protocol_type "Permalink to this definition")  

 `sources`[¶](#virttest.libvirt_xml.devices.serial.Serial.sources "Permalink to this definition")  

 `target_port`[¶](#virttest.libvirt_xml.devices.serial.Serial.target_port "Permalink to this definition")  

 `target_type`[¶](#virttest.libvirt_xml.devices.serial.Serial.target_type "Permalink to this definition")  

virttest.libvirt\_xml.devices.smartcard module[¶](#module-virttest.libvirt_xml.devices.smartcard "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------------------

smartcard device support class(es)

[http://libvirt.org/formatdomain.html\#elementsSmartcard](http://libvirt.org/formatdomain.html#elementsSmartcard)

 *class*`virttest.libvirt_xml.devices.smartcard.``Smartcard`(*type\_name='spicevmc'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `address`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.address "Permalink to this definition")  

 `address_controller`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.address_controller "Permalink to this definition")  

 `address_slot`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.address_slot "Permalink to this definition")  

 `address_type`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.address_type "Permalink to this definition")  

 `protocol`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.protocol "Permalink to this definition")  

 `protocol_type`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.protocol_type "Permalink to this definition")  

 `smartcard_mode`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.smartcard_mode "Permalink to this definition")  

 `smartcard_type`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.smartcard_type "Permalink to this definition")  

 `source`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.source "Permalink to this definition")  

 `source_host`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.source_host "Permalink to this definition")  

 `source_mode`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.source_mode "Permalink to this definition")  

 `source_service`[¶](#virttest.libvirt_xml.devices.smartcard.Smartcard.source_service "Permalink to this definition")  

virttest.libvirt\_xml.devices.sound module[¶](#module-virttest.libvirt_xml.devices.sound "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------

sound device support class(es)

[http://libvirt.org/formatdomain.html\#elementsSound](http://libvirt.org/formatdomain.html#elementsSound)

 *class*`virttest.libvirt_xml.devices.sound.``Sound`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.sound.Sound "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.UntypedDeviceBase`](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "virttest.libvirt_xml.devices.base.UntypedDeviceBase")

 `address`[¶](#virttest.libvirt_xml.devices.sound.Sound.address "Permalink to this definition")  

 `codec_type`[¶](#virttest.libvirt_xml.devices.sound.Sound.codec_type "Permalink to this definition")  

 `model_type`[¶](#virttest.libvirt_xml.devices.sound.Sound.model_type "Permalink to this definition")  

virttest.libvirt\_xml.devices.video module[¶](#module-virttest.libvirt_xml.devices.video "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------

video device support class(es)

[http://libvirt.org/formatdomain.html\#elementsVideo](http://libvirt.org/formatdomain.html#elementsVideo)

 *class*`virttest.libvirt_xml.devices.video.``Video`(*type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.video.Video "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.TypedDeviceBase`](#virttest.libvirt_xml.devices.base.TypedDeviceBase "virttest.libvirt_xml.devices.base.TypedDeviceBase")

 `acceleration`[¶](#virttest.libvirt_xml.devices.video.Video.acceleration "Permalink to this definition")  

 `address`[¶](#virttest.libvirt_xml.devices.video.Video.address "Permalink to this definition")  

 `model_heads`[¶](#virttest.libvirt_xml.devices.video.Video.model_heads "Permalink to this definition")  

 `model_ram`[¶](#virttest.libvirt_xml.devices.video.Video.model_ram "Permalink to this definition")  

 `model_type`[¶](#virttest.libvirt_xml.devices.video.Video.model_type "Permalink to this definition")  

 `model_vram`[¶](#virttest.libvirt_xml.devices.video.Video.model_vram "Permalink to this definition")  

 `primary`[¶](#virttest.libvirt_xml.devices.video.Video.primary "Permalink to this definition")  

virttest.libvirt\_xml.devices.watchdog module[¶](#module-virttest.libvirt_xml.devices.watchdog "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------------

watchdog device support class(es)

[http://libvirt.org/formatdomain.html\#elementsWatchdog](http://libvirt.org/formatdomain.html#elementsWatchdog)

 *class*`virttest.libvirt_xml.devices.watchdog.``Watchdog`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.devices.watchdog.Watchdog "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.devices.base.UntypedDeviceBase`](#virttest.libvirt_xml.devices.base.UntypedDeviceBase "virttest.libvirt_xml.devices.base.UntypedDeviceBase")

 `action`[¶](#virttest.libvirt_xml.devices.watchdog.Watchdog.action "Permalink to this definition")  

 `address`[¶](#virttest.libvirt_xml.devices.watchdog.Watchdog.address "Permalink to this definition")  

 `model_type`[¶](#virttest.libvirt_xml.devices.watchdog.Watchdog.model_type "Permalink to this definition")  

Module contents[¶](#module-virttest.libvirt_xml.devices "Permalink to this headline")
-------------------------------------------------------------------------------------

### [Table Of Contents](../index.html)

-   [virttest.libvirt\_xml.devices package](#)
    -   [Submodules](#submodules)
    -   [virttest.libvirt\_xml.devices.address module](#module-virttest.libvirt_xml.devices.address)
    -   [virttest.libvirt\_xml.devices.base module](#module-virttest.libvirt_xml.devices.base)
    -   [virttest.libvirt\_xml.devices.channel module](#module-virttest.libvirt_xml.devices.channel)
    -   [virttest.libvirt\_xml.devices.character module](#module-virttest.libvirt_xml.devices.character)
    -   [virttest.libvirt\_xml.devices.console module](#module-virttest.libvirt_xml.devices.console)
    -   [virttest.libvirt\_xml.devices.controller module](#module-virttest.libvirt_xml.devices.controller)
    -   [virttest.libvirt\_xml.devices.disk module](#module-virttest.libvirt_xml.devices.disk)
    -   [virttest.libvirt\_xml.devices.emulator module](#module-virttest.libvirt_xml.devices.emulator)
    -   [virttest.libvirt\_xml.devices.filesystem module](#module-virttest.libvirt_xml.devices.filesystem)
    -   [virttest.libvirt\_xml.devices.graphics module](#module-virttest.libvirt_xml.devices.graphics)
    -   [virttest.libvirt\_xml.devices.hostdev module](#module-virttest.libvirt_xml.devices.hostdev)
    -   [virttest.libvirt\_xml.devices.hub module](#module-virttest.libvirt_xml.devices.hub)
    -   [virttest.libvirt\_xml.devices.input module](#module-virttest.libvirt_xml.devices.input)
    -   [virttest.libvirt\_xml.devices.interface module](#module-virttest.libvirt_xml.devices.interface)
    -   [virttest.libvirt\_xml.devices.lease module](#module-virttest.libvirt_xml.devices.lease)
    -   [virttest.libvirt\_xml.devices.librarian module](#module-virttest.libvirt_xml.devices.librarian)
    -   [virttest.libvirt\_xml.devices.memballoon module](#module-virttest.libvirt_xml.devices.memballoon)
    -   [virttest.libvirt\_xml.devices.memory module](#module-virttest.libvirt_xml.devices.memory)
    -   [virttest.libvirt\_xml.devices.panic module](#module-virttest.libvirt_xml.devices.panic)
    -   [virttest.libvirt\_xml.devices.parallel module](#module-virttest.libvirt_xml.devices.parallel)
    -   [virttest.libvirt\_xml.devices.redirdev module](#module-virttest.libvirt_xml.devices.redirdev)
    -   [virttest.libvirt\_xml.devices.rng module](#module-virttest.libvirt_xml.devices.rng)
    -   [virttest.libvirt\_xml.devices.seclabel module](#module-virttest.libvirt_xml.devices.seclabel)
    -   [virttest.libvirt\_xml.devices.serial module](#module-virttest.libvirt_xml.devices.serial)
    -   [virttest.libvirt\_xml.devices.smartcard module](#module-virttest.libvirt_xml.devices.smartcard)
    -   [virttest.libvirt\_xml.devices.sound module](#module-virttest.libvirt_xml.devices.sound)
    -   [virttest.libvirt\_xml.devices.video module](#module-virttest.libvirt_xml.devices.video)
    -   [virttest.libvirt\_xml.devices.watchdog module](#module-virttest.libvirt_xml.devices.watchdog)
    -   [Module contents](#module-virttest.libvirt_xml.devices)

#### Previous topic

[virttest.libvirt\_xml package](virttest.libvirt_xml.html "previous chapter")

#### Next topic

[virttest.libvirt\_xml.nwfilter\_protocols package](virttest.libvirt_xml.nwfilter_protocols.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.libvirt_xml.devices.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.libvirt_xml.nwfilter_protocols.html "virttest.libvirt_xml.nwfilter_protocols package") |
-   [previous](virttest.libvirt_xml.html "virttest.libvirt_xml package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.libvirt\_xml package](virttest.libvirt_xml.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
