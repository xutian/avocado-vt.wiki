### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-login_timeout.html "login_timeout") |
-   [previous](CartesianConfigReference-KVM-kill_vm_gracefully.html "kill_vm_gracefully") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

kill\_vm\_timeout[¶](#kill-vm-timeout "Permalink to this headline")
===================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Configures the amount of time, in seconds, to wait for VM shutdown during the post processing.

This is only relevant if [kill\_vm](CartesianConfigReference-KVM-kill_vm.html) is actually set to ‘yes’.

To set the timeout to one minute:

    kill_vm_timeout = 60

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/guest-os.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/guest-os.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/virt\_env\_process.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_env_process.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [kill\_vm](CartesianConfigReference-KVM-kill_vm.html)
-   [kill\_vm\_gracefully](CartesianConfigReference-KVM-kill_vm_gracefully.html)
-   [kill\_unresponsive\_vms](CartesianConfigReference-KVM-kill_unresponsive_vms.html)

### [Table Of Contents](../index.html)

-   [kill\_vm\_timeout](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See also](#see-also)

#### Previous topic

[kill\_vm\_gracefully](CartesianConfigReference-KVM-kill_vm_gracefully.html "previous chapter")

#### Next topic

[login\_timeout](CartesianConfigReference-KVM-login_timeout.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-kill_vm_timeout.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-login_timeout.html "login_timeout") |
-   [previous](CartesianConfigReference-KVM-kill_vm_gracefully.html "kill_vm_gracefully") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
