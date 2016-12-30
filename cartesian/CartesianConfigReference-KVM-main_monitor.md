### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-main_vm.html "main_vm") |
-   [previous](CartesianConfigReference-KVM-login_timeout.html "login_timeout") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

main\_monitor[¶](#main-monitor "Permalink to this headline")
============================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the default monitor for a VM, meaning that when a test accesses the **monitor** property of a **VM** class instance, that one monitor will be returned.

Usually a VM will have a single monitor, and that will be a regular Human monitor:

    main_monitor = humanmonitor1

If a **main\_monitor** is not defined, the **monitor** property of a **VM** class instance will assume that the first monitor set in the [monitors](CartesianConfigReference-KVM-monitors.html) list is the main monitor.

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/unittests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/unittests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [monitors](CartesianConfigReference-KVM-monitors.html)
-   [monitor\_type](CartesianConfigReference-KVM-monitor_type.html)
-   [client/virt/kvm\_monitor.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_monitor.py)

### [Table Of Contents](../index.html)

-   [main\_monitor](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[login\_timeout](CartesianConfigReference-KVM-login_timeout.html "previous chapter")

#### Next topic

[main\_vm](CartesianConfigReference-KVM-main_vm.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-main_monitor.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-main_vm.html "main_vm") |
-   [previous](CartesianConfigReference-KVM-login_timeout.html "login_timeout") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
