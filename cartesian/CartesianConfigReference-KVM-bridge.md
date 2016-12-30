### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-cdroms.html "cdroms") |
-   [previous](CartesianConfigReference.html "Cartesian Config Reference") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

bridge[¶](#bridge "Permalink to this headline")
===============================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the name of the bridge to which a VM nic will be added to. This only applies to scenarios where ‘nic\_mode’ is set to ‘tap’.

It can be set as a default to all nics:

    bridge = virbr0

Or to a specific nic, by prefixing the parameter key with the nic name, that is for attaching ‘nic1’ to bridge ‘virbr1’:

    bridge_nic1 = virbr1

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/tests\_base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests_base.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)
-   [client/virt/virt\_utils.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_utils.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

### [Table Of Contents](../index.html)

-   [bridge](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[Cartesian Config Reference](CartesianConfigReference.html "previous chapter")

#### Next topic

[cdroms](CartesianConfigReference-KVM-cdroms.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-bridge.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-cdroms.html "cdroms") |
-   [previous](CartesianConfigReference.html "Cartesian Config Reference") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
