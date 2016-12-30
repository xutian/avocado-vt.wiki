### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-image_raw_device.html "image_raw_device") |
-   [previous](CartesianConfigReference-KVM-image_format.html "image_format") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

image\_name[¶](#image-name "Permalink to this headline")
========================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the name of an image file.

If the image file is not a block device (see [image\_raw\_device](CartesianConfigReference-KVM-image_raw_device.html)) the actual file created will be named accordingly (together with the extension, according to [image\_format](CartesianConfigReference-KVM-image_format.html)).

When this configuration key is used without a suffix, it’s setting the name of all images without a specific name. The net effect is that it sets the name of the ‘default’ image. Example:

    # Guests
    variants:
        - @Linux:
            variants:
                - Fedora:
                    variants:
                        - 15.64:
                            image_name = f15-64

This example means that when a Fedora 15 64 bits is installed, and has a backing image file created, it’s going to be named starting with ‘f15-64’. If the [image\_format](CartesianConfigReference-KVM-image_format.html) specified is ‘qcow2’, then the complete filename will be ‘f15-64.qcow2’.

When this configuration key is used with a suffix, it sets the name of a specific image. Example:

    # Tests
    variants:
        - block_hotplug: install setup image_copy unattended_install.cdrom
            images += " stg"
            image_name_stg = storage

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/guest-os.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/guest-os.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)
-   [client/tests/kvm/tests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)
-   [client/tests/kvm/tests/qemu\_img.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/qemu_img.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

-   [How to run virt-test tests on an existing guest image?](../../RunTestsExistingGuest)

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [images](CartesianConfigReference-KVM-images.html)
-   [image\_format](CartesianConfigReference-KVM-image_format.html)
-   [image\_raw\_device](CartesianConfigReference-KVM-image_raw_device.html)

### [Table Of Contents](../index.html)

-   [image\_name](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[image\_format](CartesianConfigReference-KVM-image_format.html "previous chapter")

#### Next topic

[image\_raw\_device](CartesianConfigReference-KVM-image_raw_device.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-image_name.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-image_raw_device.html "image_raw_device") |
-   [previous](CartesianConfigReference-KVM-image_format.html "image_format") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
