### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-qemu_img_binary.html "qemu_img_binary") |
-   [previous](CartesianConfigReference-KVM-post_command_noncritical.html "post_command_noncritical") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

qemu\_binary[¶](#qemu-binary "Permalink to this headline")
==========================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets either the name or full path for the QEMU binary.

By default this is as simple as possible:

    qemu_binary = qemu

But while testing the qemu-kvm userspace, one could use:

    qemu_binary = /usr/bin/qemu-kvm

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/tests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests.cfg.sample)
-   [client/tests/kvm/unittests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/unittests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)
-   [client/virt/virt\_env\_process.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_env_process.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [qemu\_img\_binary](CartesianConfigReference-KVM-qemu_img_binary.html)

### [Table Of Contents](../index.html)

-   [qemu\_binary](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[post\_command\_noncritical](CartesianConfigReference-KVM-post_command_noncritical.html "previous chapter")

#### Next topic

[qemu\_img\_binary](CartesianConfigReference-KVM-qemu_img_binary.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-qemu_binary.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-qemu_img_binary.html "qemu_img_binary") |
-   [previous](CartesianConfigReference-KVM-post_command_noncritical.html "post_command_noncritical") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
