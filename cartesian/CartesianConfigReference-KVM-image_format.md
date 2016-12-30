### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-image_name.html "image_name") |
-   [previous](CartesianConfigReference-KVM-images_good.html "images_good") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

image\_format[¶](#image-format "Permalink to this headline")
============================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the format of the backing image file for a given drive.

The value of this configuration key is usually passed verbatim to image creation commands. It’s worth noticing that QEMU has support for many formats, while Avocado-VT currently plays really well only with **qcow2** and **raw**.

You can also use **vmdk**, but it’s considered ‘not supported’, at least on image conversion tests.

To set the default image format:

    image_format = qcow2

To set the image format for another image:

    # Tests
    variants:
        - block_hotplug: install setup image_copy unattended_install.cdrom
            images += " stg"
            image_format_stg = raw

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/virt\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_vm.py)
-   [client/tests/kvm/tests/qemu\_img.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/qemu_img.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [images](CartesianConfigReference-KVM-images.html)
-   [image\_name](CartesianConfigReference-KVM-image_name.html)
-   [image\_size](CartesianConfigReference-KVM-image_size.html)

### [Table Of Contents](../index.html)

-   [image\_format](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[images\_good](CartesianConfigReference-KVM-images_good.html "previous chapter")

#### Next topic

[image\_name](CartesianConfigReference-KVM-image_name.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-image_format.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-image_name.html "image_name") |
-   [previous](CartesianConfigReference-KVM-images_good.html "images_good") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
