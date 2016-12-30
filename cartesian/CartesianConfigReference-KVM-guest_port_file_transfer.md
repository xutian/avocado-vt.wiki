### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-guest_port_unattended_install.html "guest_port_unattended_install") |
-   [previous](CartesianConfigReference-KVM-guest_port_remote_shell.html "guest_port_remote_shell") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

guest\_port\_file\_tranfer[¶](#guest-port-file-tranfer "Permalink to this headline")
====================================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the port of the server application running inside guests that will be used for transferring files to and from this guest.

On Linux VMs, the [file\_transfer\_client](CartesianConfigReference-KVM-file_transfer_client.html) is set by default to ‘scp’, and this the port is set by default to the standard SSH port (22).

For Windows guests, the [file\_transfer\_client](CartesianConfigReference-KVM-file_transfer_client.html) is set by default to ‘rss’, and the port is set by default to 10023.

This is a specialization of the [guest\_port](CartesianConfigReference-KVM-guest_port.html) configuration entry.

Example, default entry:

    guest_port_file_transfer = 22

Overridden on Windows variants:

    variants:
        - @Windows:
            guest_port_file_transfer = 10023

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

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
-   [file\_transfer\_port](CartesianConfigReference-KVM-file_transfer_port.html)
-   [file\_transfer\_client](CartesianConfigReference-KVM-file_transfer_client.html)

### [Table Of Contents](../index.html)

-   [guest\_port\_file\_tranfer](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[guest\_port\_remote\_shell](CartesianConfigReference-KVM-guest_port_remote_shell.html "previous chapter")

#### Next topic

[guest\_port\_unattended\_install](CartesianConfigReference-KVM-guest_port_unattended_install.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-guest_port_file_transfer.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-guest_port_unattended_install.html "guest_port_unattended_install") |
-   [previous](CartesianConfigReference-KVM-guest_port_remote_shell.html "guest_port_remote_shell") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
