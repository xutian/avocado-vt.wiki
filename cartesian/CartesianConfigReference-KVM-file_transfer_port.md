### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-force_create_image.html "force_create_image") |
-   [previous](CartesianConfigReference-KVM-file_transfer_client.html "file_transfer_client") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

file\_transfer\_port[¶](#file-transfer-port "Permalink to this headline")
=========================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the port on which the application used to transfer files to and from the guest will be listening on.

When [file\_transfer\_client](CartesianConfigReference-KVM-file_transfer_client.html) is scp, this is by default 22:

    variants:
        - @Linux:
            file_transfer_client = scp
            file_transfer_port = 22

And for rss, the default is port 10023:

    variants:
        - @Windows:
            file_transfer_client = rss
            file_transfer_port = 10023:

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
-   [file\_transfer\_client](CartesianConfigReference-KVM-file_transfer_client.html)
-   [guest\_port\_file\_transfer](CartesianConfigReference-KVM-guest_port_file_transfer.html)

### [Table Of Contents](../index.html)

-   [file\_transfer\_port](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[file\_transfer\_client](CartesianConfigReference-KVM-file_transfer_client.html "previous chapter")

#### Next topic

[force\_create\_image](CartesianConfigReference-KVM-force_create_image.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-file_transfer_port.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-force_create_image.html "force_create_image") |
-   [previous](CartesianConfigReference-KVM-file_transfer_client.html "file_transfer_client") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
