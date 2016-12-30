### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-guest_port_file_transfer.html "guest_port_file_tranfer") |
-   [previous](CartesianConfigReference-KVM-guest_port.html "guest_port") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

guest\_port\_remote\_shell[¶](#guest-port-remote-shell "Permalink to this headline")
====================================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the port of the remote shell server that runs inside guests. On Linux VMs, this is the set by default to the standard SSH port (22), and for Windows guests, set by default to port 10022.

This is a specialization of the [guest\_port](guest_port) configuration entry.

Example, default entry:

    guest_port_remote_shell = 22

Overridden on Windows variants:

    variants:
        - @Windows:
            guest_port_remote_shell = 10022

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/guest-os.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/guest-os.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)
-   [client/virt/virt\_utils.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_utils.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [redirs](CartesianConfigReference-KVM-redirs.html)
-   shell\_port?

### [Table Of Contents](../index.html)

-   [guest\_port\_remote\_shell](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[guest\_port](CartesianConfigReference-KVM-guest_port.html "previous chapter")

#### Next topic

[guest\_port\_file\_tranfer](CartesianConfigReference-KVM-guest_port_file_transfer.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-guest_port_remote_shell.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-guest_port_file_transfer.html "guest_port_file_tranfer") |
-   [previous](CartesianConfigReference-KVM-guest_port.html "guest_port") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
