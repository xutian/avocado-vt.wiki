### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-drive_serial.html "drive_serial") |
-   [previous](CartesianConfigReference-KVM-drive_index.html "drive_index") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

drive\_werror[¶](#drive-werror "Permalink to this headline")
============================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the behavior for the VM when a drive encounters a read or write error. This is passed to QEMU ‘werror’ sub-option of the ‘-drive’ command line option.

Valid for QEMU are: ignore, stop, report, enospc.

Example:

    drive_werror = stop

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

### [Table Of Contents](../index.html)

-   [drive\_werror](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[drive\_index](CartesianConfigReference-KVM-drive_index.html "previous chapter")

#### Next topic

[drive\_serial](CartesianConfigReference-KVM-drive_serial.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-drive_werror.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-drive_serial.html "drive_serial") |
-   [previous](CartesianConfigReference-KVM-drive_index.html "drive_index") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
