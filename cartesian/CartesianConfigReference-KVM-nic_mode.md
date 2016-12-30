### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-nics.html "nics") |
-   [previous](CartesianConfigReference-KVM-monitor_type.html "monitor_type") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

nic\_mode[¶](#nic-mode "Permalink to this headline")
====================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Configures the mode of a Network Interface Card.

Suitable values for this configuration item are either **user** or **tap**.

[User mode](http://wiki.qemu.org/Documentation/Networking#User_Networking_.28SLIRP.29) networking is the default **on QEMU**, but [Tap mode](http://wiki.qemu.org/Documentation/Networking#Tap) is the current default in Autotest:

    nic_mode = tap

When **nic\_mode** is set to [Tap](http://wiki.qemu.org/Documentation/Networking#Tap) you should also set a [bridge](CartesianConfigReference-KVM-bridge.html).

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)
-   [client/tests/kvm/migration\_control.srv](https://github.com/autotest/autotest/blob/master/client/tests/kvm/migration_control.srv)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)
-   [client/tests/kvm/tests/physical\_resources\_check.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/physical_resources_check.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [bridge](CartesianConfigReference-KVM-bridge.html)
-   [redirs](CartesianConfigReference-KVM-redirs.html)

### [Table Of Contents](../index.html)

-   [nic\_mode](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[monitor\_type](CartesianConfigReference-KVM-monitor_type.html "previous chapter")

#### Next topic

[nics](CartesianConfigReference-KVM-nics.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-nic_mode.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-nics.html "nics") |
-   [previous](CartesianConfigReference-KVM-monitor_type.html "monitor_type") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
