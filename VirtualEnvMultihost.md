### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](MultiHostMigration.html "Multi Host Migration Tests") |
-   [previous](PerformanceTesting.html "Performance Testing") |
-   [Avocado VT 44.0 documentation](index.html) »

Setup a virtual environment for multi host tests[¶](#setup-a-virtual-environment-for-multi-host-tests "Permalink to this headline")
===================================================================================================================================

Problem:[¶](#problem "Permalink to this headline")
--------------------------------------------------

For multi-host tests multiple physical systems are often required. It is possible to use two virtual guests for most of autotest tests except for Avocado-VTs (kvm, libvirt, ...).

However, It is possible to use Nested Virtualization to serve as first level (L0) guests and run nested guests inside them.

This page explains, how to setup (Fedora/RHEL) and use single computer with nested virtualization for such cases. Be careful that nested virtualization works usually right, but there are cases where it might lead to hidden problems. Do not use nested virtualization for production testing.

Nested Virtualization:[¶](#nested-virtualization "Permalink to this headline")
------------------------------------------------------------------------------

1.  Emulated:  
    -   qemu very slow

2.  Hardware accelerated:  
    -   Hardware for the accelerated nested virtualization AMD Phenom and never core extension (smv, NPT) Intel Nehalem and never core extension (vmx, EPT)
    -   Software which supports the accelerated nested virtualization kvm, xen, vmware, .... almost the same speed like native guest (1.0-0.1 of native quest performance). Performance depends on the type of load. IO load could be quite slow. Without vt-d or AMD-Vi and network device pass through.

Configuration for multi-host virt tests:[¶](#configuration-for-multi-host-virt-tests "Permalink to this headline")
------------------------------------------------------------------------------------------------------------------

![](_images/nested-virt.png)

Config of host system[¶](#config-of-host-system "Permalink to this headline")
-----------------------------------------------------------------------------

-   Intel CPU

    > `options kvm_intel nested=1` to the end of some modules config file /etc/modprobe.d/modules.conf

-   AMD CPU

    > `options kvm_amd nested=1` to the end of some modules config file /etc/modprobe.d/modules.conf

Config of Guest L0[¶](#config-of-guest-l0 "Permalink to this headline")
-----------------------------------------------------------------------

-   Intel CPU  
    -   Virtual manager  
        `Procesor config->CPU Features->vmx set to require`

    -   Native qemu-kvm  
        `qemu-kvm -cpu core2duo,+vmx -enable-kvm .....`

-   AMD CPU  
    -   Virtual manager  
        `Procesor config->CPU Features->svm set to require`

    -   Native qemu-kvm  
        `qemu-kvm -cpu qemu64,+svm -enable-kvm .....`

Config of Guest L0 System[¶](#config-of-guest-l0-system "Permalink to this headline")
-------------------------------------------------------------------------------------

Connect to host bridge with guest L0 bridge without DHCP (dhcp collision with host system dhcp).

1.  Destroy libvirt bridge which contain dhcp.
2.  Enable network service systemctl enable network.service
3.  Add new bridge `virbr0` manually and insert to them L0 network adapter `eth0` which is connected to host bridge

<!-- -->

    # interface connected to host system bridge
    $ vi /etc/sysconfig/network-scripts/ifcfg-eth0
         NM_CONTROLLED="no"
         DEVICE="eth0"
         ONBOOT="yes"
         BRIDGE=virbr0

    # Bridge has name virbr0 for compatibility with standard autotest settings.
    $ vi /etc/sysconfig/network-scripts/ifcfg-virbr0
        DHCP_HOSTNAME="atest-guest"
        NM_CONTROLLED="no"
        BOOTPROTO="dhcp"
        ONBOOT="yes"
        IPV6INIT="no"
        DEVICE=virbr0
        TYPE=Bridge
        DELAY=0

and for sure disable NetworkManager `systemctl disable NetworkManager.service`

Check Guest L0 System[¶](#check-guest-l0-system "Permalink to this headline")
-----------------------------------------------------------------------------

`modprobe kvm-intel` or `modprobe kvm-amd` should work

Start for multi-host virt tests:[¶](#start-for-multi-host-virt-tests "Permalink to this headline")
--------------------------------------------------------------------------------------------------

Manually from host machine[¶](#manually-from-host-machine "Permalink to this headline")
---------------------------------------------------------------------------------------

    $ cd autotest/client/tests/virt/qemu/
    $ sudo rm -rf results.*; sudo ../../../../server/autoserv -m guestL0_1,guestL0_2 multi_host.srv

More details:[¶](#more-details "Permalink to this headline")
------------------------------------------------------------

Set up/configuration, the root directory (of this git repo) also has simple scripts to create L1 and L2 guests. And reference of L1, L2 libvirt files are also added – [https://github.com/kashyapc/nvmx-haswell/blob/master/SETUP-nVMX.rst](https://github.com/kashyapc/nvmx-haswell/blob/master/SETUP-nVMX.rst)

### [Table Of Contents](index.html)

-   [Setup a virtual environment for multi host tests](#)
    -   [Problem:](#problem)
    -   [Nested Virtualization:](#nested-virtualization)
    -   [Configuration for multi-host virt tests:](#configuration-for-multi-host-virt-tests)
    -   [Config of host system](#config-of-host-system)
    -   [Config of Guest L0](#config-of-guest-l0)
    -   [Config of Guest L0 System](#config-of-guest-l0-system)
    -   [Check Guest L0 System](#check-guest-l0-system)
    -   [Start for multi-host virt tests:](#start-for-multi-host-virt-tests)
    -   [Manually from host machine](#manually-from-host-machine)
    -   [More details:](#more-details)

#### Previous topic

[Performance Testing](PerformanceTesting.html "previous chapter")

#### Next topic

[Multi Host Migration Tests](MultiHostMigration.html "next chapter")

### This Page

-   [Show Source](_sources/VirtualEnvMultihost.rst.txt)

### Quick search

### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](MultiHostMigration.html "Multi Host Migration Tests") |
-   [previous](PerformanceTesting.html "Performance Testing") |
-   [Avocado VT 44.0 documentation](index.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
