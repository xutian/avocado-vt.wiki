### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-kill_vm_gracefully.html "kill_vm_gracefully") |
-   [previous](CartesianConfigReference-KVM-kill_unresponsive_vms.html "kill_unresponsive_vms") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

kill\_vm[¶](#kill-vm "Permalink to this headline")
==================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Configures whether a VM should be shutdown during post processing. How exactly the VM will be shutdown is configured by other parameters such as [kill\_vm\_gracefully](CartesianConfigReference-KVM-kill_vm_gracefully.html) and [kill\_vm\_timeout](CartesianConfigReference-KVM-kill_vm_timeout.html).

To force shutdown during post processing:

    kill_vm = yes

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/guest-os.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/guest-os.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)
-   [client/tests/kvm/unittests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/unittests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/virt\_env\_process.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_env_process.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [kill\_vm\_timeout](CartesianConfigReference-KVM-kill_vm_timeout.html)
-   [kill\_vm\_gracefully](CartesianConfigReference-KVM-kill_vm_gracefully.html)
-   [kill\_unresponsive\_vms](CartesianConfigReference-KVM-kill_unresponsive_vms.html)

### [Table Of Contents](../index.html)

-   [kill\_vm](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See also](#see-also)

#### Previous topic

[kill\_unresponsive\_vms](CartesianConfigReference-KVM-kill_unresponsive_vms.html "previous chapter")

#### Next topic

[kill\_vm\_gracefully](CartesianConfigReference-KVM-kill_vm_gracefully.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-kill_vm.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-kill_vm_gracefully.html "kill_vm_gracefully") |
-   [previous](CartesianConfigReference-KVM-kill_unresponsive_vms.html "kill_unresponsive_vms") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
