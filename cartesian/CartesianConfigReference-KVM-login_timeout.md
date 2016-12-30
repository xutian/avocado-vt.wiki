### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-main_monitor.html "main_monitor") |
-   [previous](CartesianConfigReference-KVM-kill_vm_timeout.html "kill_vm_timeout") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

login\_timeout[¶](#login-timeout "Permalink to this headline")
==============================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the amount of time, in seconds, to wait for a session (SSH/Telnet/Netcat) with the VM.

To set the timeout to 6 minutes:

    login_timeout = 360

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/tests/autotest.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/autotest.py)
-   [client/virt/tests/boot.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/boot.py)
-   [client/virt/tests/clock\_getres.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/clock_getres.py)
-   [client/virt/tests/ethtool.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/ethtool.py)
-   [client/virt/tests/file\_transfer.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/file_transfer.py)
-   [client/virt/tests/fillup\_disk.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/fillup_disk.py)
-   [client/virt/tests/guest\_s4.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/guest_s4.py)
-   [client/virt/tests/guest\_test.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/guest_test.py)
-   [client/virt/tests/iofuzz.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/iofuzz.py)
-   [client/virt/tests/ioquit.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/ioquit.py)
-   [client/virt/tests/iozone\_windows.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/iozone_windows.py)
-   [client/virt/tests/jumbo.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/jumbo.py)
-   [client/virt/tests/kdump.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/kdump.py)
-   [client/virt/tests/linux\_s3.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/linux_s3.py)
-   [client/virt/tests/lvm.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/lvm.py)
-   [client/virt/tests/mac\_change.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/mac_change.py)
-   [client/virt/tests/multicast.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/multicast.py)
-   [client/virt/tests/netperf.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/netperf.py)
-   [client/virt/tests/nicdriver\_unload.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/nicdriver_unload.py)
-   [client/virt/tests/nic\_promisc.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/nic_promisc.py)
-   [client/virt/tests/ping.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/ping.py)
-   [client/virt/tests/shutdown.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/shutdown.py)
-   [client/virt/tests/softlockup.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/softlockup.py)
-   [client/virt/tests/stress\_boot.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/stress_boot.py)
-   [client/virt/tests/vlan.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/vlan.py)
-   [client/virt/tests/watchdog.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/watchdog.py)
-   [client/virt/tests/whql\_client\_install.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/whql_client_install.py)
-   [client/virt/tests/whql\_submission.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/whql_submission.py)
-   [client/virt/tests/yum\_update.py](https://github.com/autotest/autotest/blob/master/client/virt/tests/yum_update.py)
-   [client/tests/kvm/tests/balloon\_check.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/balloon_check.py)
-   [client/tests/kvm/tests/cdrom.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/cdrom.py)
-   [client/tests/kvm/tests/cpu\_hotplug.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/cpu_hotplug.py)
-   [client/tests/kvm/tests/enospc.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/enospc.py)
-   [client/tests/kvm/tests/floppy.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/floppy.py)
-   [client/tests/kvm/tests/hdparm.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/hdparm.py)
-   [client/tests/kvm/tests/migration\_multi\_host.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/migration_multi_host.py)
-   [client/tests/kvm/tests/migration.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/migration.py)
-   [client/tests/kvm/tests/migration\_with\_file\_transfer.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/migration_with_file_transfer.py)
-   [client/tests/kvm/tests/migration\_with\_reboot.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/migration_with_reboot.py)
-   [client/tests/kvm/tests/multi\_disk.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/multi_disk.py)
-   [client/tests/kvm/tests/nic\_bonding.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/nic_bonding.py)
-   [client/tests/kvm/tests/nic\_hotplug.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/nic_hotplug.py)
-   [client/tests/kvm/tests/nmi\_watchdog.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/nmi_watchdog.py)
-   [client/tests/kvm/tests/pci\_hotplug.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/pci_hotplug.py)
-   [client/tests/kvm/tests/physical\_resources\_check.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/physical_resources_check.py)
-   [client/tests/kvm/tests/qemu\_img.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/qemu_img.py)
-   [client/tests/kvm/tests/set\_link.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/set_link.py)
-   [client/tests/kvm/tests/smbios\_table.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/smbios_table.py)
-   [client/tests/kvm/tests/stop\_continue.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/stop_continue.py)
-   [client/tests/kvm/tests/system\_reset\_bootable.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/system_reset_bootable.py)
-   [client/tests/kvm/tests/timedrift.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/timedrift.py)
-   [client/tests/kvm/tests/timedrift\_with\_migration.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/timedrift_with_migration.py)
-   [client/tests/kvm/tests/timedrift\_with\_reboot.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/timedrift_with_reboot.py)
-   [client/tests/kvm/tests/timedrift\_with\_stop.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/timedrift_with_stop.py)
-   [client/tests/kvm/tests/trans\_hugepage\_defrag.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/trans_hugepage_defrag.py)
-   [client/tests/kvm/tests/trans\_hugepage.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/trans_hugepage.py)
-   [client/tests/kvm/tests/trans\_hugepage\_swapping.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/trans_hugepage_swapping.py)
-   [client/tests/kvm/tests/usb.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/usb.py)
-   [client/tests/kvm/tests/vmstop.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/vmstop.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

### [Table Of Contents](../index.html)

-   [login\_timeout](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[kill\_vm\_timeout](CartesianConfigReference-KVM-kill_vm_timeout.html "previous chapter")

#### Next topic

[main\_monitor](CartesianConfigReference-KVM-main_monitor.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-login_timeout.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-main_monitor.html "main_monitor") |
-   [previous](CartesianConfigReference-KVM-kill_vm_timeout.html "kill_vm_timeout") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
