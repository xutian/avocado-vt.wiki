### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-kill_vm.html "kill_vm") |
-   [previous](CartesianConfigReference-KVM-keep_screendumps.html "keep_screendumps") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

kill\_unresponsive\_vms[¶](#kill-unresponsive-vms "Permalink to this headline")
===============================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Configures whether VMs that are running, but do not have a responsive session (for example via SSH), should be destroyed (of course, not [gracefully](kill_vm_gracefully)) during post processing.

This behavior is enabled by default. To turn it off and leave unresponsive VMs lying around (usually **not** recommended):

    kill_unresponsive_vms = no

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/virt\_env\_process.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_env_process.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [kill\_vm](CartesianConfigReference-KVM-kill_vm.html)
-   [kill\_vm\_timeout](CartesianConfigReference-KVM-kill_vm_timeout.html)
-   [kill\_vm\_gracefully](CartesianConfigReference-KVM-kill_vm_gracefully.html)

### [Table Of Contents](../index.html)

-   [kill\_unresponsive\_vms](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See also](#see-also)

#### Previous topic

[keep\_screendumps](CartesianConfigReference-KVM-keep_screendumps.html "previous chapter")

#### Next topic

[kill\_vm](CartesianConfigReference-KVM-kill_vm.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-kill_unresponsive_vms.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-kill_vm.html "kill_vm") |
-   [previous](CartesianConfigReference-KVM-keep_screendumps.html "keep_screendumps") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
