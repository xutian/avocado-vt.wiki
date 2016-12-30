### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-images_good.html "images_good") |
-   [previous](CartesianConfigReference-KVM-guest_port_unattended_install.html "guest_port_unattended_install") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

images[¶](#images "Permalink to this headline")
===============================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the list of disk devices (backed by a image file or device) that a VM will have.

Usually a VM will start with a single image, named image1:

    images = image1

But a VM can have other images. One example is when we test the maximum number of disk devices supported on a VM:

    # Tests
    variants:
        - multi_disk: install setup image_copy unattended_install.cdrom
            variants:
                - max_disk:
                    images += " stg stg2 stg3 stg4 stg5 stg6 stg7 stg8 stg9 stg10 stg11 stg12 stg13 stg14 stg15 stg16 stg17 stg18 stg19 stg20 stg21 stg22 stg23"

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/guest-os.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/guest-os.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)
-   [virt\_env\_process.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_env_process.py)
-   [client/tests/kvm/tests/enospc.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/enospc.py)
-   [client/tests/kvm/tests/image\_copy.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/image_copy.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

### [Table Of Contents](../index.html)

-   [images](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[guest\_port\_unattended\_install](CartesianConfigReference-KVM-guest_port_unattended_install.html "previous chapter")

#### Next topic

[images\_good](CartesianConfigReference-KVM-images_good.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-images.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-images_good.html "images_good") |
-   [previous](CartesianConfigReference-KVM-guest_port_unattended_install.html "guest_port_unattended_install") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
