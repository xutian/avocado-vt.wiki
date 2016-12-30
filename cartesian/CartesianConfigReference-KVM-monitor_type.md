### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-nic_mode.html "nic_mode") |
-   [previous](CartesianConfigReference-KVM-monitors.html "monitors") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

monitor\_type[¶](#monitor-type "Permalink to this headline")
============================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the type of the [monitor](http://qemu.weilnetz.de/qemu-doc#pcsys_005fmonitor). QEMU has two types of monitors:

-   The regular, also known as Human monitor, intended for interaction with people (but also very much used by other tools, Autotest inclusive)
-   The QMP monitor, a monitor that speaks the [QMP](http://wiki.qemu.org/QMP) protocol.

To set the default monitor type to be a [QMP](http://wiki.qemu.org/QMP) monitor:

    monitor_type = qmp

To set the type of a specific monitor use:

    monitor_type_humanmonitor1 = human

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/unittests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/unittests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [client/virt/kvm\_monitor.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_monitor.py)

### [Table Of Contents](../index.html)

-   [monitor\_type](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[monitors](CartesianConfigReference-KVM-monitors.html "previous chapter")

#### Next topic

[nic\_mode](CartesianConfigReference-KVM-nic_mode.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-monitor_type.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-nic_mode.html "nic_mode") |
-   [previous](CartesianConfigReference-KVM-monitors.html "monitors") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
