### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.qemu_devices.html "virttest.qemu_devices package") |
-   [previous](virttest.libvirt_xml.devices.html "virttest.libvirt_xml.devices package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.libvirt\_xml package](virttest.libvirt_xml.html) »

virttest.libvirt\_xml.nwfilter\_protocols package[¶](#virttest-libvirt-xml-nwfilter-protocols-package "Permalink to this headline")
===================================================================================================================================

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.libvirt\_xml.nwfilter\_protocols.ah module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.ah "Permalink to this headline")
---------------------------------------------------------------------------------------------------------------------------------------

ah protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoMisc](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoMisc)

 *class*`virttest.libvirt_xml.nwfilter_protocols.ah.``Ah`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Ah xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Ah.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Ah attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacmask: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.dstipto "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.dstmacmask "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.srcmacmask "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.Attr.state "Permalink to this definition")  

 `Ah.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.attrs "Permalink to this definition")  

 `Ah.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.get_attr "Permalink to this definition")  
Return ah attribute dict

Returns:

None if no ah in xml, dict of ah’s attributes.

 `Ah.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ah.Ah.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.ah\_ipv6 module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.ah_ipv6 "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------------------------------------

ah-ipv6 protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoMiscv6](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoMiscv6)

 *class*`virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.``Ah_ipv6`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6 "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Ah\_ipv6 xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Ah\_ipv6.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Ah\_ipv6 attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacmask: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.dstipto "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.dstmacmask "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.srcmacmask "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.Attr.state "Permalink to this definition")  

 `Ah_ipv6.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.attrs "Permalink to this definition")  

 `Ah_ipv6.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.get_attr "Permalink to this definition")  
Return ah-ipv6 attribute dict

Returns:

None if no ah-ipv6 in xml, dict of ah-ipv6’s attributes.

 `Ah_ipv6.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ah_ipv6.Ah_ipv6.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.all module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.all "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------

all protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoMisc](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoMisc)

 *class*`virttest.libvirt_xml.nwfilter_protocols.all.``All`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new All xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.All.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

All attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacmask: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.dstipto "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.dstmacmask "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.srcmacmask "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.Attr.state "Permalink to this definition")  

 `All.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.attrs "Permalink to this definition")  

 `All.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.get_attr "Permalink to this definition")  
Return ‘all’ attribute dict

Returns:

None if no ‘all’ in xml, dict of all’s attributes.

 `All.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.all.All.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.all\_ipv6 module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.all_ipv6 "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------------------------------------

all-ipv6 protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoMiscv6](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoMiscv6)

 *class*`virttest.libvirt_xml.nwfilter_protocols.all_ipv6.``All_ipv6`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6 "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new All\_ipv6 xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.All\_ipv6.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

All\_ipv6 attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacmask: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.dstipto "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.dstmacmask "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.srcmacmask "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.Attr.state "Permalink to this definition")  

 `All_ipv6.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.attrs "Permalink to this definition")  

 `All_ipv6.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.get_attr "Permalink to this definition")  
Return all-ipv6 attribute dict

Returns:

None if no all-ipv6 in xml, dict of all-ipv6’s attributes.

 `All_ipv6.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.all_ipv6.All_ipv6.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.arp module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.arp "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------

arp protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoARP](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoARP)

 *class*`virttest.libvirt_xml.nwfilter_protocols.arp.``Arp`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Arp xml instances

Properties:

attrs: libvirt\_xml.nwfilter\_protocols.Arp.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Arp attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacaddr: string, Mask applied to MAC address of destination hwtype: string, Hardware type protocoltype: string, Protocol type opcode: string, Opcode arpsrcmacaddr: string, Source MAC address in ARP/RARP packet arpdstmacaddr: string, Destination MAC address in ARP/RARP packet arpsrcipaddr: string, Source IP address in ARP/RARP packet arpdstipaddr: string, Destination IP address in ARP/RARP packet comment: string, text with max. 256 characters gratuitous: string, boolean indicating whether to check for gratuitous ARP packet

 `arpdstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.arpdstipaddr "Permalink to this definition")  

 `arpdstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.arpdstmacaddr "Permalink to this definition")  

 `arpsrcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.arpsrcipaddr "Permalink to this definition")  

 `arpsrcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.arpsrcmacaddr "Permalink to this definition")  

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.comment "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.dstmacmask "Permalink to this definition")  

 `gratuitous`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.gratuitous "Permalink to this definition")  

 `hwtype`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.hwtype "Permalink to this definition")  

 `opcode`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.opcode "Permalink to this definition")  

 `protocoltype`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.protocoltype "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.Attr.srcmacmask "Permalink to this definition")  

 `Arp.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.attrs "Permalink to this definition")  

 `Arp.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.get_attr "Permalink to this definition")  
Return arp attribute dict

Returns:

None if no arp in xml, dict of arp’s attributes.

 `Arp.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.arp.Arp.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.base module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.base "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------

Common base classes for filter rule protocols

 *class*`virttest.libvirt_xml.nwfilter_protocols.base.``TypedDeviceBase`(*protocol\_tag*, *type\_name*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.UntypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.UntypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.UntypedDeviceBase")

Base class implementing common functions for all filter rule XML w/o a type attr.

Initialize Typed filter rule protocol instance’s basic XML with type\_name & protocol\_tag

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase.new_from_element "Permalink to this definition")  
Hides type\_name from superclass new\_from\_element().

 `type_name`[¶](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase.type_name "Permalink to this definition")  

 *class*`virttest.libvirt_xml.nwfilter_protocols.base.``UntypedDeviceBase`(*protocol\_tag*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.base.UntypedDeviceBase "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Base class implementing common functions for all rule protocol XML w/o a type attr.

Initialize untyped filter rule instance’s basic XML with protocol\_tag

 `from_element`(*element*)[¶](#virttest.libvirt_xml.nwfilter_protocols.base.UntypedDeviceBase.from_element "Permalink to this definition")  
Stateful component to helper method for new\_from\_element.

 *classmethod*`new_from_dict`(*properties*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.base.UntypedDeviceBase.new_from_dict "Permalink to this definition")  
Create a new filter rule XML instance from a dict-like object

 *classmethod*`new_from_element`(*element*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.base.UntypedDeviceBase.new_from_element "Permalink to this definition")  
Create a new filter rule XML instance from an single ElementTree element

 `protocol_tag`[¶](#virttest.libvirt_xml.nwfilter_protocols.base.UntypedDeviceBase.protocol_tag "Permalink to this definition")  

virttest.libvirt\_xml.nwfilter\_protocols.esp module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.esp "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------

esp protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoMisc](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoMisc)

 *class*`virttest.libvirt_xml.nwfilter_protocols.esp.``Esp`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Esp xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Esp.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Esp attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacmask: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.dstipto "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.dstmacmask "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.srcmacmask "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.Attr.state "Permalink to this definition")  

 `Esp.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.attrs "Permalink to this definition")  

 `Esp.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.get_attr "Permalink to this definition")  
Return esp attribute dict

Returns:

None if no esp in xml, dict of esp’s attributes.

 `Esp.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.esp.Esp.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.esp\_ipv6 module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.esp_ipv6 "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------------------------------------

esp-ipv6 protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoMiscv6](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoMiscv6)

 *class*`virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.``Esp_ipv6`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6 "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Esp\_ipv6 xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Esp\_ipv6.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Esp\_ipv6 attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacmask: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.dstipto "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.dstmacmask "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.srcmacmask "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.Attr.state "Permalink to this definition")  

 `Esp_ipv6.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.attrs "Permalink to this definition")  

 `Esp_ipv6.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.get_attr "Permalink to this definition")  
Return esp-ipv6 attribute dict

Returns:

None if no esp-ipv6 in xml, dict of esp-ipv6’s attributes.

 `Esp_ipv6.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.esp_ipv6.Esp_ipv6.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.icmp module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.icmp "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------

icmp protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoICMP](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoICMP)

 *class*`virttest.libvirt_xml.nwfilter_protocols.icmp.``Icmp`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Icmp xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Icmp.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Icmp attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacmask: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address type: string, ICMP type code: string, ICMP code comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `code`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.code "Permalink to this definition")  

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.dstipto "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.dstmacmask "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.srcmacmask "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.state "Permalink to this definition")  

 `type`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.Attr.type "Permalink to this definition")  

 `Icmp.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.attrs "Permalink to this definition")  

 `Icmp.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.get_attr "Permalink to this definition")  
Return icmp attribute dict

Returns:

None if no icmp in xml, dict of icmp’s attributes.

 `Icmp.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.icmp.Icmp.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.icmpv6 module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.icmpv6 "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------------

icmpv6 protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoICMPv6](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoICMPv6)

 *class*`virttest.libvirt_xml.nwfilter_protocols.icmpv6.``Icmpv6`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6 "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Icmpv6 xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Icmpv6.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Icmpv6 attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcipaddr: string, Source IPv6 address srcipmask: string, Mask applied to source IPv6 address dstipaddr: string, Destination IPv6 address dstipmask: string, Mask applied to destination IPv6 address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address type: string, ICMPv6 type code: string, ICMPv6 code comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `code`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.code "Permalink to this definition")  

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.dstipto "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.srcmacaddr "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.state "Permalink to this definition")  

 `type`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.Attr.type "Permalink to this definition")  

 `Icmpv6.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.attrs "Permalink to this definition")  

 `Icmpv6.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.get_attr "Permalink to this definition")  
Return icmpv6 attribute dict

Returns:

None if no icmpv6 in xml, dict of icmpv6’s attributes.

 `Icmpv6.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.icmpv6.Icmpv6.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.igmp module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.igmp "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------

igmp protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoMisc](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoMisc)

 *class*`virttest.libvirt_xml.nwfilter_protocols.igmp.``Igmp`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Igmp xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Igmp.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Igmp attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacmask: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.dstipto "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.dstmacmask "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.srcmacmask "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.Attr.state "Permalink to this definition")  

 `Igmp.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.attrs "Permalink to this definition")  

 `Igmp.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.get_attr "Permalink to this definition")  
Return igmp attribute dict

Returns:

None if no igmp in xml, dict of igmp’s attributes.

 `Igmp.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.igmp.Igmp.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.ip module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.ip "Permalink to this headline")
---------------------------------------------------------------------------------------------------------------------------------------

ipv4 protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoIP](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoIP)

 *class*`virttest.libvirt_xml.nwfilter_protocols.ip.``Ip`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Ip xml instances

Properties:

attrs: libvirt\_xml.nwfilter\_protocols.Ip.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Ip attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacaddr: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address ip\_protocol: string, Layer 4 protocol identifier srcportstart: string, Start of range of valid source ports; requires protocol srcportend: string, End of range of valid source ports; requires protocol dstportstart: string, Start of range of valid destination ports; requires protocol dstportend: string, End of range of valid destination ports; requires protocol comment: string, text with max. 256 characters

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.dstipaddr "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.dstipmask "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.dstmacmask "Permalink to this definition")  

 `dstportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.dstportend "Permalink to this definition")  

 `dstportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.dstportstart "Permalink to this definition")  

 `ip_protocol`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.ip_protocol "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.srcipaddr "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.srcipmask "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.srcmacmask "Permalink to this definition")  

 `srcportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.srcportend "Permalink to this definition")  

 `srcportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.Attr.srcportstart "Permalink to this definition")  

 `Ip.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.attrs "Permalink to this definition")  

 `Ip.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.get_attr "Permalink to this definition")  
Return ip attribute dict

Returns:

None if no ip in xml, dict of ip’s attributes.

 `Ip.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ip.Ip.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.ipv6 module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.ipv6 "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------

ipv6 protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoIPv6](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoIPv6)

 *class*`virttest.libvirt_xml.nwfilter_protocols.ipv6.``Ipv6`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6 "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Ipv6 xml instances

Properties:

attrs: libvirt\_xml.nwfilter\_protocols.Ipv6.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Ipv6 attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacaddr: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address ip\_protocol: string, Layer 4 protocol identifier srcportstart: string, Start of range of valid source ports; requires protocol srcportend: string, End of range of valid source ports; requires protocol dstportstart: string, Start of range of valid destination ports; requires protocol dstportend: string, End of range of valid destination ports; requires protocol comment: string, text with max. 256 characters

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.dstipaddr "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.dstipmask "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.dstmacmask "Permalink to this definition")  

 `dstportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.dstportend "Permalink to this definition")  

 `dstportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.dstportstart "Permalink to this definition")  

 `ip_protocol`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.ip_protocol "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.srcipaddr "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.srcipmask "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.srcmacmask "Permalink to this definition")  

 `srcportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.srcportend "Permalink to this definition")  

 `srcportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.Attr.srcportstart "Permalink to this definition")  

 `Ipv6.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.attrs "Permalink to this definition")  

 `Ipv6.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.get_attr "Permalink to this definition")  
Return ipv6 attribute dict

Returns:

None if no ipv6 in xml, dict of ipv6’s attributes.

 `Ipv6.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.ipv6.Ipv6.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.librarian module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.librarian "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------------------

Module to hide underlying filter protocol xml handler class implementation

 `virttest.libvirt_xml.nwfilter_protocols.librarian.``get`(*name*)[¶](#virttest.libvirt_xml.nwfilter_protocols.librarian.get "Permalink to this definition")  
Returns named filter protocol xml element’s handler class

Parameters:

**name** – the filter protocol name

Returns:

named filter protocol xml element’s handler class

virttest.libvirt\_xml.nwfilter\_protocols.mac module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.mac "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------

mac protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoMAC](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoMAC)

 *class*`virttest.libvirt_xml.nwfilter_protocols.mac.``Mac`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Mac xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Mac.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Mac attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacaddr: string, Mask applied to MAC address of destination protocolid: string, Layer 3 protocol ID comment: string, text with max. 256 characters

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac.Attr.comment "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac.Attr.dstmacmask "Permalink to this definition")  

 `protocolid`[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac.Attr.protocolid "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac.Attr.srcmacmask "Permalink to this definition")  

 `Mac.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac.attrs "Permalink to this definition")  

 `Mac.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac.get_attr "Permalink to this definition")  
Return mac attribute dict

Returns:

None if no mac in xml, dict of mac’s attributes.

 `Mac.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.mac.Mac.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.rarp module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.rarp "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------

rarp protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoARP](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoARP)

 *class*`virttest.libvirt_xml.nwfilter_protocols.rarp.``Rarp`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Rarp xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Rarp.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Rarp attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacaddr: string, Mask applied to MAC address of destination hwtype: string, Hardware type protocoltype: string, Protocol type opcode: string, Opcode arpsrcmacaddr: string, Source MAC address in ARP/RARP packet arpdstmacaddr: string, Destination MAC address in ARP/RARP packet arpsrcipaddr: string, Source IP address in ARP/RARP packet arpdstipaddr: string, Destination IP address in ARP/RARP packet comment: string, text with max. 256 characters gratuitous: string, boolean indicating whether to check for gratuitous ARP packet

 `arpdstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.arpdstipaddr "Permalink to this definition")  

 `arpdstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.arpdstmacaddr "Permalink to this definition")  

 `arpsrcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.arpsrcipaddr "Permalink to this definition")  

 `arpsrcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.arpsrcmacaddr "Permalink to this definition")  

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.comment "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.dstmacmask "Permalink to this definition")  

 `gratuitous`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.gratuitous "Permalink to this definition")  

 `hwtype`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.hwtype "Permalink to this definition")  

 `opcode`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.opcode "Permalink to this definition")  

 `protocoltype`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.protocoltype "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.Attr.srcmacmask "Permalink to this definition")  

 `Rarp.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.attrs "Permalink to this definition")  

 `Rarp.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.get_attr "Permalink to this definition")  
Return rarp attribute dict

Returns:

None if no rarp in xml, dict of rarp’s attributes.

 `Rarp.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.rarp.Rarp.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.sctp module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.sctp "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------

sctp protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoTCP-ipv4](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoTCP-ipv4)

 *class*`virttest.libvirt_xml.nwfilter_protocols.sctp.``Sctp`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Sctp xml instances

Properties:

attrs: libvirt\_xml.nwfilter\_protocols.Sctp.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Sctp attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address srcportstart: string, Start of range of valid source ports; requires protocol srcportend: string, End of range of valid source ports; requires protocol dstportstart: string, Start of range of valid destination ports; requires protocol dstportend: string, End of range of valid destination ports; requires protocol comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.dstipto "Permalink to this definition")  

 `dstportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.dstportend "Permalink to this definition")  

 `dstportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.dstportstart "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.srcmacaddr "Permalink to this definition")  

 `srcportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.srcportend "Permalink to this definition")  

 `srcportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.srcportstart "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.Attr.state "Permalink to this definition")  

 `Sctp.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.attrs "Permalink to this definition")  

 `Sctp.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.get_attr "Permalink to this definition")  
Return sctp attribute dict

Returns:

None if no sctp in xml, dict of sctp’s attributes.

 `Sctp.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp.Sctp.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.sctp\_ipv6 module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6 "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------------------------------------------

sctp-ipv6 protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoTCP-ipv6](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoTCP-ipv6)

 *class*`virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.``Sctp_ipv6`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6 "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Sctp\_ipv6 xml instances

Properties:

attrs: libvirt\_xml.nwfilter\_protocols.Sctp\_ipv6.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Sctp\_ipv6 attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address srcportstart: string, Start of range of valid source ports; requires protocol srcportend: string, End of range of valid source ports; requires protocol dstportstart: string, Start of range of valid destination ports; requires protocol dstportend: string, End of range of valid destination ports; requires protocol comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED,INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.dstipto "Permalink to this definition")  

 `dstportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.dstportend "Permalink to this definition")  

 `dstportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.dstportstart "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.srcmacaddr "Permalink to this definition")  

 `srcportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.srcportend "Permalink to this definition")  

 `srcportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.srcportstart "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.Attr.state "Permalink to this definition")  

 `Sctp_ipv6.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.attrs "Permalink to this definition")  

 `Sctp_ipv6.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.get_attr "Permalink to this definition")  
Return sctp-ipv6 attribute dict

Returns:

None if no sctp-ipv6 in xml, dict of sctp-ipv6’s attributes.

 `Sctp_ipv6.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6.Sctp_ipv6.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.stp module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.stp "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------

stp protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoSTP](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoSTP)

 *class*`virttest.libvirt_xml.nwfilter_protocols.stp.``Stp`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Stp xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Stp.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Stp attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender type: string, Bridge Protocol Data Unit (BPDU) type flags: string, BPDU flag root\_priority: string, Root priority (range start) root\_priority\_hi: string, Root priority range end root\_address: string, Root MAC address root\_address\_mask: string, BPDU sender MAC address root\_cost: string, Root path cost (range start) root\_cost\_hi: string, Root path cost range end sender\_priority: string, Sender priority (range start) sender\_priority\_hi: string, Sender priority range end sender\_address: string, BPDU sender MAC address sender\_address\_mask: string, BPDU sender MAC address mask port: string, Port identifier (range start) port\_hi: string, Port identifier range end msg\_age: string, Message age timer (range start) msg\_age\_hi: string, Message age timer range end max\_age: string, Maximum age timer (range start) max\_age\_hi: string, Maximum age timer range end hello\_time: string, Hello time timer (range start) hello\_time\_hi: string, Hello time timer range end forward\_delay: string, Forward delay (range start) forward\_delay\_hi: string, Forward delay range end comment: string, text with max. 256 characters

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.comment "Permalink to this definition")  

 `flags`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.flags "Permalink to this definition")  

 `forward_delay`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.forward_delay "Permalink to this definition")  

 `forward_delay_hi`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.forward_delay_hi "Permalink to this definition")  

 `hello_time`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.hello_time "Permalink to this definition")  

 `hello_time_hi`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.hello_time_hi "Permalink to this definition")  

 `max_age`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.max_age "Permalink to this definition")  

 `max_age_hi`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.max_age_hi "Permalink to this definition")  

 `msg_age`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.msg_age "Permalink to this definition")  

 `msg_age_hi`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.msg_age_hi "Permalink to this definition")  

 `port`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.port "Permalink to this definition")  

 `port_hi`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.port_hi "Permalink to this definition")  

 `root_address`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.root_address "Permalink to this definition")  

 `root_address_mask`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.root_address_mask "Permalink to this definition")  

 `root_cost`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.root_cost "Permalink to this definition")  

 `root_cost_hi`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.root_cost_hi "Permalink to this definition")  

 `root_priority`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.root_priority "Permalink to this definition")  

 `root_priority_hi`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.root_priority_hi "Permalink to this definition")  

 `sender_address`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.sender_address "Permalink to this definition")  

 `sender_address_mask`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.sender_address_mask "Permalink to this definition")  

 `sender_priority`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.sender_priority "Permalink to this definition")  

 `sender_priority_hi`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.sender_priority_hi "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.srcmacmask "Permalink to this definition")  

 `type`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.Attr.type "Permalink to this definition")  

 `Stp.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.attrs "Permalink to this definition")  

 `Stp.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.get_attr "Permalink to this definition")  
Return stp attribute dict

Returns:

None if no stp in xml, dict of stp’s attributes.

 `Stp.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.stp.Stp.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.tcp module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.tcp "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------

tcp protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoTCP-ipv4](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoTCP-ipv4)

 *class*`virttest.libvirt_xml.nwfilter_protocols.tcp.``Tcp`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Tcp xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Tcp.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Tcp attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address srcportstart: string, Start of range of valid source ports; requires protocol srcportend: string, End of range of valid source ports; requires protocol dstportstart: string, Start of range of valid destination ports; requires protocol dstportend: string, End of range of valid destination ports; requires protocol comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED, INVALID or NONE flags: string, TCP-only: format of mask/flags with mask and flags each being a comma separated list of SYN,ACK,URG,PSH,FIN,RST or NONE or ALL ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.dstipto "Permalink to this definition")  

 `dstportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.dstportend "Permalink to this definition")  

 `dstportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.dstportstart "Permalink to this definition")  

 `flags`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.flags "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.srcmacaddr "Permalink to this definition")  

 `srcportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.srcportend "Permalink to this definition")  

 `srcportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.srcportstart "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.Attr.state "Permalink to this definition")  

 `Tcp.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.attrs "Permalink to this definition")  

 `Tcp.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.get_attr "Permalink to this definition")  
Return tcp attribute dict

Returns:

None if no tcp in xml, dict of tcp’s attributes.

 `Tcp.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp.Tcp.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.tcp\_ipv6 module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6 "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------------------------------------

tcp-ipv6 protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoTCP-ipv6](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoTCP-ipv6)

 *class*`virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.``Tcp_ipv6`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6 "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Tcp\_ipv6 xml instances

Properties:  
attrs: `libvirt_xml.nwfilter_protocols.Tcp_ipv6.Attr` instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Tcp\_ipv6 attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address srcportstart: string, Start of range of valid source ports; requires protocol srcportend: string, End of range of valid source ports; requires protocol dstportstart: string, Start of range of valid destination ports; requires protocol dstportend: string, End of range of valid destination ports; requires protocol comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED, INVALID or NONE flags: string, TCP-only: format of mask/flags with mask and flags each being a comma separated list of SYN,ACK,URG,PSH,FIN,RST or NONE or ALL ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.dstipto "Permalink to this definition")  

 `dstportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.dstportend "Permalink to this definition")  

 `dstportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.dstportstart "Permalink to this definition")  

 `flags`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.flags "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.srcmacaddr "Permalink to this definition")  

 `srcportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.srcportend "Permalink to this definition")  

 `srcportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.srcportstart "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.Attr.state "Permalink to this definition")  

 `Tcp_ipv6.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.attrs "Permalink to this definition")  

 `Tcp_ipv6.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.get_attr "Permalink to this definition")  
Return tcp-ipv6 attribute dict

Returns:

None if no tcp-ipv6 in xml, dict of tcp-ipv6’s attributes.

 `Tcp_ipv6.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6.Tcp_ipv6.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.udp module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.udp "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------------------

udp protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoTCP-ipv4](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoTCP-ipv4)

 *class*`virttest.libvirt_xml.nwfilter_protocols.udp.``Udp`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Udp xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Udp.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Udp attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address srcportstart: string, Start of range of valid source ports; requires protocol srcportend: string, End of range of valid source ports; requires protocol dstportstart: string, Start of range of valid destination ports; requires protocol dstportend: string, End of range of valid destination ports; requires protocol comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED, INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.dstipto "Permalink to this definition")  

 `dstportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.dstportend "Permalink to this definition")  

 `dstportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.dstportstart "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.srcmacaddr "Permalink to this definition")  

 `srcportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.srcportend "Permalink to this definition")  

 `srcportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.srcportstart "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.Attr.state "Permalink to this definition")  

 `Udp.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.attrs "Permalink to this definition")  

 `Udp.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.get_attr "Permalink to this definition")  
Return udp attribute dict

Returns:

None if no udp in xml, dict of udp’s attributes.

 `Udp.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udp.Udp.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.udp\_ipv6 module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.udp_ipv6 "Permalink to this headline")
----------------------------------------------------------------------------------------------------------------------------------------------------

udp-ipv6 protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoTCP-ipv6](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoTCP-ipv6)

 *class*`virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.``Udp_ipv6`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6 "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Udp\_ipv6 xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Udp\_ipv6.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Udp\_ipv6 attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address srcportstart: string, Start of range of valid source ports; requires protocol srcportend: string, End of range of valid source ports; requires protocol dstportstart: string, Start of range of valid destination ports; requires protocol dstportend: string, End of range of valid destination ports; requires protocol comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED, INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.dstipto "Permalink to this definition")  

 `dstportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.dstportend "Permalink to this definition")  

 `dstportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.dstportstart "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.srcmacaddr "Permalink to this definition")  

 `srcportend`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.srcportend "Permalink to this definition")  

 `srcportstart`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.srcportstart "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.Attr.state "Permalink to this definition")  

 `Udp_ipv6.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.attrs "Permalink to this definition")  

 `Udp_ipv6.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.get_attr "Permalink to this definition")  
Return udp-ipv6 attribute dict

Returns:

None if no udp-ipv6 in xml, dict of udp-ipv6’s attributes.

 `Udp_ipv6.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udp_ipv6.Udp_ipv6.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.udplite module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.udplite "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------------

udplite protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoMisc](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoMisc)

 *class*`virttest.libvirt_xml.nwfilter_protocols.udplite.``Udplite`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Udplite xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Udplite.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Udplite attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacmask: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED, INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.dstipto "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.dstmacmask "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.srcmacmask "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.Attr.state "Permalink to this definition")  

 `Udplite.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.attrs "Permalink to this definition")  

 `Udplite.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.get_attr "Permalink to this definition")  
Return udplite attribute dict

Returns:

None if no udplite in xml, dict of udplite’s attributes.

 `Udplite.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite.Udplite.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.udplite\_ipv6 module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6 "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------------------------------------------------

udplite-ipv6 protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoMiscv6](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoMiscv6)

 *class*`virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.``Udplite_ipv6`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6 "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Udplite\_ipv6 xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Udplite\_ipv6.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Udplite\_ipv6 attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacmask: string, Mask applied to MAC address of destination srcipaddr: string, Source IP address srcipmask: string, Mask applied to source IP address dstipaddr: string, Destination IP address dstipmask: string, Mask applied to destination IP address srcipfrom: string, Start of range of source IP address srcipto: string, End of range of source IP address dstipfrom: string, Start of range of destination IP address dstipto: string, End of range of destination IP address comment: string, text with max. 256 characters state: string, comma separated list of NEW,ESTABLISHED,RELATED, INVALID or NONE ipset: The name of an IPSet managed outside of libvirt ipsetflags: flags for the IPSet; requires ipset attribute

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.comment "Permalink to this definition")  

 `dscp`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.dscp "Permalink to this definition")  

 `dstipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.dstipaddr "Permalink to this definition")  

 `dstipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.dstipfrom "Permalink to this definition")  

 `dstipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.dstipmask "Permalink to this definition")  

 `dstipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.dstipto "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.dstmacmask "Permalink to this definition")  

 `ipset`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.ipset "Permalink to this definition")  

 `ipsetflags`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.ipsetflags "Permalink to this definition")  

 `srcipaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.srcipaddr "Permalink to this definition")  

 `srcipfrom`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.srcipfrom "Permalink to this definition")  

 `srcipmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.srcipmask "Permalink to this definition")  

 `srcipto`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.srcipto "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.srcmacmask "Permalink to this definition")  

 `state`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.Attr.state "Permalink to this definition")  

 `Udplite_ipv6.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.attrs "Permalink to this definition")  

 `Udplite_ipv6.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.get_attr "Permalink to this definition")  
Return udplite-ipv6 attribute dict

Returns:

None if no udplite-ipv6 in xml, dict of udplite-ipv6’s attributes.

 `Udplite_ipv6.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6.Udplite_ipv6.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

virttest.libvirt\_xml.nwfilter\_protocols.vlan module[¶](#module-virttest.libvirt_xml.nwfilter_protocols.vlan "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------------------------------------

vlan protocl support class(es)

[http://libvirt.org/formatnwfilter.html\#nwfelemsRulesProtoVLAN](http://libvirt.org/formatnwfilter.html#nwfelemsRulesProtoVLAN)

 *class*`virttest.libvirt_xml.nwfilter_protocols.vlan.``Vlan`(*type\_name='file'*, *virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase`](#virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase "virttest.libvirt_xml.nwfilter_protocols.base.TypedDeviceBase")

Create new Vlan xml instances

Properties:  
attrs: libvirt\_xml.nwfilter\_protocols.Vlan.Attr instance

 *class*`Attr`(*virsh\_instance=\<module 'virttest.virsh' from '/tmp/avocado-vt/virttest/virsh.py'\>*)[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.Attr "Permalink to this definition")  
Bases: [`virttest.libvirt_xml.base.LibvirtXMLBase`](virttest.libvirt_xml.html#virttest.libvirt_xml.base.LibvirtXMLBase "virttest.libvirt_xml.base.LibvirtXMLBase")

Vlan attribute XML class

Properties:

srcmacaddr: string, MAC address of sender srcmacmask: string, Mask applied to MAC address of sender dstmacaddr: string, MAC address of destination dstmacaddr: string, Mask applied to MAC address of destination vlanid: string, VLAN ID encap\_protocol: string, Encapsulated layer 3 protocol ID comment: string, text with max. 256 characters

 `comment`[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.Attr.comment "Permalink to this definition")  

 `dstmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.Attr.dstmacaddr "Permalink to this definition")  

 `dstmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.Attr.dstmacmask "Permalink to this definition")  

 `encap_protocol`[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.Attr.encap_protocol "Permalink to this definition")  

 `srcmacaddr`[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.Attr.srcmacaddr "Permalink to this definition")  

 `srcmacmask`[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.Attr.srcmacmask "Permalink to this definition")  

 `vlanid`[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.Attr.vlanid "Permalink to this definition")  

 `Vlan.``attrs`[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.attrs "Permalink to this definition")  

 `Vlan.``get_attr`()[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.get_attr "Permalink to this definition")  
Return vlan attribute dict

Returns:

None if no vlan in xml, dict of vlan’s attributes.

 `Vlan.``new_attr`(*\*\*dargs*)[¶](#virttest.libvirt_xml.nwfilter_protocols.vlan.Vlan.new_attr "Permalink to this definition")  
Return a new Attr instance and set properties from dargs

Parameters:

**dargs** – dict of attributes

Returns:

new Attr instance

Module contents[¶](#module-virttest.libvirt_xml.nwfilter_protocols "Permalink to this headline")
------------------------------------------------------------------------------------------------

### [Table Of Contents](../index.html)

-   [virttest.libvirt\_xml.nwfilter\_protocols package](#)
    -   [Submodules](#submodules)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.ah module](#module-virttest.libvirt_xml.nwfilter_protocols.ah)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.ah\_ipv6 module](#module-virttest.libvirt_xml.nwfilter_protocols.ah_ipv6)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.all module](#module-virttest.libvirt_xml.nwfilter_protocols.all)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.all\_ipv6 module](#module-virttest.libvirt_xml.nwfilter_protocols.all_ipv6)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.arp module](#module-virttest.libvirt_xml.nwfilter_protocols.arp)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.base module](#module-virttest.libvirt_xml.nwfilter_protocols.base)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.esp module](#module-virttest.libvirt_xml.nwfilter_protocols.esp)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.esp\_ipv6 module](#module-virttest.libvirt_xml.nwfilter_protocols.esp_ipv6)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.icmp module](#module-virttest.libvirt_xml.nwfilter_protocols.icmp)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.icmpv6 module](#module-virttest.libvirt_xml.nwfilter_protocols.icmpv6)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.igmp module](#module-virttest.libvirt_xml.nwfilter_protocols.igmp)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.ip module](#module-virttest.libvirt_xml.nwfilter_protocols.ip)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.ipv6 module](#module-virttest.libvirt_xml.nwfilter_protocols.ipv6)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.librarian module](#module-virttest.libvirt_xml.nwfilter_protocols.librarian)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.mac module](#module-virttest.libvirt_xml.nwfilter_protocols.mac)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.rarp module](#module-virttest.libvirt_xml.nwfilter_protocols.rarp)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.sctp module](#module-virttest.libvirt_xml.nwfilter_protocols.sctp)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.sctp\_ipv6 module](#module-virttest.libvirt_xml.nwfilter_protocols.sctp_ipv6)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.stp module](#module-virttest.libvirt_xml.nwfilter_protocols.stp)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.tcp module](#module-virttest.libvirt_xml.nwfilter_protocols.tcp)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.tcp\_ipv6 module](#module-virttest.libvirt_xml.nwfilter_protocols.tcp_ipv6)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.udp module](#module-virttest.libvirt_xml.nwfilter_protocols.udp)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.udp\_ipv6 module](#module-virttest.libvirt_xml.nwfilter_protocols.udp_ipv6)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.udplite module](#module-virttest.libvirt_xml.nwfilter_protocols.udplite)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.udplite\_ipv6 module](#module-virttest.libvirt_xml.nwfilter_protocols.udplite_ipv6)
    -   [virttest.libvirt\_xml.nwfilter\_protocols.vlan module](#module-virttest.libvirt_xml.nwfilter_protocols.vlan)
    -   [Module contents](#module-virttest.libvirt_xml.nwfilter_protocols)

#### Previous topic

[virttest.libvirt\_xml.devices package](virttest.libvirt_xml.devices.html "previous chapter")

#### Next topic

[virttest.qemu\_devices package](virttest.qemu_devices.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.libvirt_xml.nwfilter_protocols.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.qemu_devices.html "virttest.qemu_devices package") |
-   [previous](virttest.libvirt_xml.devices.html "virttest.libvirt_xml.devices package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »
-   [virttest.libvirt\_xml package](virttest.libvirt_xml.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
