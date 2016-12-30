### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-image_size.html "image_size") |
-   [previous](CartesianConfigReference-KVM-image_name.html "image_name") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

image\_raw\_device[¶](#image-raw-device "Permalink to this headline")
=====================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Flags whether the backing image for a given drive is a block device instead of a regular file.

By default we assume all images are backed by files:

    image_raw_device = no

But suppose you define a new variant, for another guest, that will have a disk backed by a block device (say, an LVM volume):

    CustomGuestLinux:
        image_name = /dev/vg/linux_guest
        image_raw_device = yes

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/tests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

-   [How to run virt-test tests on an existing guest image?](../../RunTestsExistingGuest)

### [Table Of Contents](../index.html)

-   [image\_raw\_device](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[image\_name](CartesianConfigReference-KVM-image_name.html "previous chapter")

#### Next topic

[image\_size](CartesianConfigReference-KVM-image_size.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-image_raw_device.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-image_size.html "image_size") |
-   [previous](CartesianConfigReference-KVM-image_name.html "image_name") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
