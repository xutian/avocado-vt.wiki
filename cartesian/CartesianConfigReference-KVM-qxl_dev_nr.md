### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-qxl.html "qxl") |
-   [previous](CartesianConfigReference-KVM-qemu_img_binary.html "qemu_img_binary") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

qxl\_dev\_nr[¶](#qxl-dev-nr "Permalink to this headline")
=========================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the number of display devices available through [SPICE](http://spice-space.org/faq). This is only valid when [qxl](CartesianConfigReference-KVM-qxl.html) is set.

The default configuration enables a single display device:

    qxl_dev_nr = 1

Note that due to a limitation in the current Autotest code (see [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)) this setting is only applied when the QEMU syntax is:

    # qemu -qxl 2

and not applied when the syntax is:

    # qemu -vga qxl

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [qxl](CartesianConfigReference-KVM-qxl.html)
-   vga?
-   [display](CartesianConfigReference-KVM-display.html)

### [Table Of Contents](../index.html)

-   [qxl\_dev\_nr](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[qemu\_img\_binary](CartesianConfigReference-KVM-qemu_img_binary.html "previous chapter")

#### Next topic

[qxl](CartesianConfigReference-KVM-qxl.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-qxl_dev_nr.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-qxl.html "qxl") |
-   [previous](CartesianConfigReference-KVM-qemu_img_binary.html "qemu_img_binary") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
