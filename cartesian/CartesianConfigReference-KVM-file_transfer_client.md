### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-file_transfer_port.html "file_transfer_port") |
-   [previous](CartesianConfigReference-KVM-drive_serial.html "drive_serial") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

file\_transfer\_client[¶](#file-transfer-client "Permalink to this headline")
=============================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the kind of application, thus protocol, that will be spoken when transfering files to and from the guest.

Avocado-VT currently allows for two options: ‘scp’ or ‘rss’.

For Linux VMs, we default to SSH:

    variants:
        - @Linux:
            file_transfer_client = scp

And for Microsoft Windows VMs we default to rss:

    variants:
        - @Windows:
            file_transfer_client = rss

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/guest-os.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/guest-os.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/kvm\_vm.py](https://github.com/autotest/autotest/blob/master/client/virt/kvm_vm.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [redirs](CartesianConfigReference-KVM-redirs.html)
-   [file\_transfer\_port](CartesianConfigReference-KVM-file_transfer_port.html)
-   [guest\_port\_file\_transfer](CartesianConfigReference-KVM-guest_port_file_transfer.html)

### [Table Of Contents](../index.html)

-   [file\_transfer\_client](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[drive\_serial](CartesianConfigReference-KVM-drive_serial.html "previous chapter")

#### Next topic

[file\_transfer\_port](CartesianConfigReference-KVM-file_transfer_port.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-file_transfer_client.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-file_transfer_port.html "file_transfer_port") |
-   [previous](CartesianConfigReference-KVM-drive_serial.html "drive_serial") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
