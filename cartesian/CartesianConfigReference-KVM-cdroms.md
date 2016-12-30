### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-cd_format.html "cd_format") |
-   [previous](CartesianConfigReference-KVM-bridge.html "bridge") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

cdroms[¶](#cdroms "Permalink to this headline")
===============================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the list of cdrom devices that a VM will have.

Usually a VM will start with a single cdrom, named ‘cd1’.

    cdroms = cd1

But a VM can have other cdroms such as ‘unattended’ for unattended installs:

    variants:
        - @Linux:
            unattended_install:
                cdroms += " unattended"

And ‘winutils’ for Microsoft Windows VMs:

    variants:
        - @Windows:
            unattended_install.cdrom, whql.support_vm_install:
                cdroms += " winutils"

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/guest-os.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/guest-os.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)
-   [client/tests/kvm/virtio-win.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/virtio-win.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

### [Table Of Contents](../index.html)

-   [cdroms](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[bridge](CartesianConfigReference-KVM-bridge.html "previous chapter")

#### Next topic

[cd\_format](CartesianConfigReference-KVM-cd_format.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-cdroms.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-cd_format.html "cd_format") |
-   [previous](CartesianConfigReference-KVM-bridge.html "bridge") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
