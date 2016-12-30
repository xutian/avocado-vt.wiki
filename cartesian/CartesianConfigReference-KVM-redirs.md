### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-remove_image.html "remove_image") |
-   [previous](CartesianConfigReference-KVM-qxl.html "qxl") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

redirs[¶](#redirs "Permalink to this headline")
===============================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the network redirections between host and guest. These are only used and necessary when using ‘user’ mode network.

Example:

    redirs = remote_shell
    guest_port_remote_shell = 22

A port will be allocated on the host, usually within the range 5000-6000, and all traffic to/from this port will be redirect to guest’s port 22.

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/tests\_base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests_base.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [guest\_port](CartesianConfigReference-KVM-guest_port.html)
-   [guest\_port\_remote\_shell](CartesianConfigReference-KVM-guest_port_remote_shell.html)

### [Table Of Contents](../index.html)

-   [redirs](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See also](#see-also)

#### Previous topic

[qxl](CartesianConfigReference-KVM-qxl.html "previous chapter")

#### Next topic

[remove\_image](CartesianConfigReference-KVM-remove_image.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-redirs.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-remove_image.html "remove_image") |
-   [previous](CartesianConfigReference-KVM-qxl.html "qxl") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
