### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-pre_command.html "pre_command") |
-   [previous](CartesianConfigReference-KVM-nic_mode.html "nic_mode") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

nics[¶](#nics "Permalink to this headline")
===========================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the list of network interface cards that a VM will have.

Usually a VM will start with a single nic, named nic1:

    nics = nic1

But a VM can have other nics. Some tests (usually network related) add other nics. One obvious example is the [bonding](http://www.linuxfoundation.org/collaborate/workgroups/networking/bonding) test:

    # Tests
    variants:
        - nic_bonding: install setup image_copy unattended_install.cdrom
            nics += ' nic2 nic3 nic4'

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/virt\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_vm.py)
-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)
-   [client/tests/kvm/tests/nic\_bonding.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/nic_bonding.py)
-   [client/tests/kvm/tests/physical\_resources\_check.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/physical_resources_check.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

### [Table Of Contents](../index.html)

-   [nics](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[nic\_mode](CartesianConfigReference-KVM-nic_mode.html "previous chapter")

#### Next topic

[pre\_command](CartesianConfigReference-KVM-pre_command.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-nics.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-pre_command.html "pre_command") |
-   [previous](CartesianConfigReference-KVM-nic_mode.html "nic_mode") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
