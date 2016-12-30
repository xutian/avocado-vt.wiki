### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-keep_ppm_files.html "keep_ppm_files") |
-   [previous](CartesianConfigReference-KVM-image_raw_device.html "image_raw_device") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

image\_size[¶](#image-size "Permalink to this headline")
========================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the size of image files. This applies to images creation and also validation tests (when checking that a image was properly created according to what was requested).

By default the image size is set to 10G:

    image_size = 10G

But a VM can have other drives, backed by other image files (or block devices), with different sizes:

    # Tests
    variants:
        - block_hotplug: install setup image_copy unattended_install.cdrom
            images += " stg"
            boot_drive_stg = no
            image_name_stg = storage
            image_size_stg = 1G

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/guest-os.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/guest-os.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)
-   [client/tests/kvm/tests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)
-   [client/tests/kvm/tests/qemu\_img.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/qemu_img.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [images](CartesianConfigReference-KVM-images.html)
-   [image\_name](CartesianConfigReference-KVM-image_name.html)
-   [image\_format](CartesianConfigReference-KVM-image_format.html)

### [Table Of Contents](../index.html)

-   [image\_size](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[image\_raw\_device](CartesianConfigReference-KVM-image_raw_device.html "previous chapter")

#### Next topic

[keep\_ppm\_files](CartesianConfigReference-KVM-keep_ppm_files.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-image_size.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-keep_ppm_files.html "keep_ppm_files") |
-   [previous](CartesianConfigReference-KVM-image_raw_device.html "image_raw_device") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
