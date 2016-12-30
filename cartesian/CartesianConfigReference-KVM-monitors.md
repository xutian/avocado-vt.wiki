### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-monitor_type.html "monitor_type") |
-   [previous](CartesianConfigReference-KVM-migration_mode.html "migration_mode") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

monitors[¶](#monitors "Permalink to this headline")
===================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the list of [monitors](http://qemu.weilnetz.de/qemu-doc#pcsys_005fmonitor) that a VM currently has running. See [ QEMU has two types of monitors:

-   The regular, also known as Human monitor, intended for interaction with people (but also very much used by other tools, Autotest inclusive)
-   The QMP monitor, a monitor that speaks the [QMP](http://wiki.qemu.org/QMP) protocol.

Usually a VM will have a single monitor, and that will be a regular Human monitor:

    monitors = humanmonitor1
    main_monitor = humanmonitor1
    monitor_type_humanmonitor1 = human
    monitor_type = human

The monitor type is defined by [monitor\_type](monitor_type).

Here’s a more detailed exaplanation of the configuration snippet above:

    monitors = humanmonitor1

The default VM will have only one monitor, named **humanmonitor1**.

    main_monitor = humanmonitor1

The main monitor will also be **humanmonitor1**. When a test has to talk to a monitor, it usually does so through the main monitor.

    monitor_type_humanmonitor1 = human

This configuration sets the specific type of the **humanmonitor1** to be **human**.

    monitor_type = human

And finally this configuration sets the default monitor type also to be **human**.

Suppose you define a new monitor for your VMs:

    monitors += ' monitor2'

Unless you also define:

    monitor_type_monitor2 = qmp

**monitor2** will also be a human monitor.

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/unittests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/unittests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/tests/kvm/kvm.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/kvm.py)
-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)
-   [client/virt/virt\_test\_utils.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_test_utils.py)

Note: most tests that interact with the monitor do so through the **monitor** property of the **VM** class, and not by evaluating this parameter value. This is usally only done by the **VM** class.

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [client/virt/kvm\_monitor.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_monitor.py)

### [Table Of Contents](../index.html)

-   [monitors](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[migration\_mode](CartesianConfigReference-KVM-migration_mode.html "previous chapter")

#### Next topic

[monitor\_type](CartesianConfigReference-KVM-monitor_type.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-monitors.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-monitor_type.html "monitor_type") |
-   [previous](CartesianConfigReference-KVM-migration_mode.html "migration_mode") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
