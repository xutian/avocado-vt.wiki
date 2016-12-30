### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-mem.html "mem") |
-   [previous](CartesianConfigReference-KVM-main_monitor.html "main_monitor") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

main\_vm[¶](#main-vm "Permalink to this headline")
==================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets name of the main VM.

There’s nothing special about this configuration item, except that most tests will also reference its value when fetching a VM from the Environment (see class **Env** on file [client/virt/virt\_utils.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_utils.py)).

The default name of the main VM is **vm1**:

    main_vm = vm1

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/unittests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/unittests.cfg.sample)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

### [Table Of Contents](../index.html)

-   [main\_vm](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Referenced By](#referenced-by)

#### Previous topic

[main\_monitor](CartesianConfigReference-KVM-main_monitor.html "previous chapter")

#### Next topic

[mem](CartesianConfigReference-KVM-mem.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-main_vm.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-mem.html "mem") |
-   [previous](CartesianConfigReference-KVM-main_monitor.html "main_monitor") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
