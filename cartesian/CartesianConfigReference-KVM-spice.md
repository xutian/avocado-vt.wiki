### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [previous](CartesianConfigReference-KVM-remove_image.html "remove_image") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

spice[¶](#spice "Permalink to this headline")
=============================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets extra arguments to be passed to the QEMU **-spice** command line argument.

Note that there’s no need to pass a port number, as this will be automatically allocated from the 8000 - 8100 range.

By default, the extra arguments disable authentication:

    spice = disable-ticketing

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
-   [qxl\_dev\_nr](CartesianConfigReference-KVM-qxl_dev_nr.html)
-   vga?
-   [display](CartesianConfigReference-KVM-display.html)

### [Table Of Contents](../index.html)

-   [spice](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[remove\_image](CartesianConfigReference-KVM-remove_image.html "previous chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-spice.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [previous](CartesianConfigReference-KVM-remove_image.html "remove_image") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
