### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-check_image.html "check_image") |
-   [previous](CartesianConfigReference-KVM-cdroms.html "cdroms") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

cd\_format[¶](#cd-format "Permalink to this headline")
======================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the format for a given cdrom drive. This directive exists to do some special magic for cd drive formats ‘ahci’ and ‘usb2’ (see [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py) for more information).

Currently used options in Avocado-VT are: ahci and usb2.

Example:

    variants:
        - usb.cdrom:
            cd_format = usb2

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [drive\_format](CartesianConfigReference-KVM-drive_format.html)

### [Table Of Contents](../index.html)

-   [cd\_format](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See also](#see-also)

#### Previous topic

[cdroms](CartesianConfigReference-KVM-cdroms.html "previous chapter")

#### Next topic

[check\_image](CartesianConfigReference-KVM-check_image.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-cd_format.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-check_image.html "check_image") |
-   [previous](CartesianConfigReference-KVM-cdroms.html "cdroms") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
