### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-drive_werror.html "drive_werror") |
-   [previous](CartesianConfigReference-KVM-drive_format.html "drive_format") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

drive\_index[¶](#drive-index "Permalink to this headline")
==========================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the index, that is, ordering precedence of a given drive. Valid values are integers starting with 0.

Example:

    drive_index_image1 = 0
    drive_index_cd1 = 1

This will make the drive that has ‘image1’ appear before the drive that has ‘cd1’.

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

-   [drive\_index](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[drive\_format](CartesianConfigReference-KVM-drive_format.html "previous chapter")

#### Next topic

[drive\_werror](CartesianConfigReference-KVM-drive_werror.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-drive_index.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-drive_werror.html "drive_werror") |
-   [previous](CartesianConfigReference-KVM-drive_format.html "drive_format") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
