### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-images.html "images") |
-   [previous](CartesianConfigReference-KVM-guest_port_file_transfer.html "guest_port_file_tranfer") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

guest\_port\_unattended\_install[¶](#guest-port-unattended-install "Permalink to this headline")
================================================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the port of the helper application/script running inside guests that will be used for flagging the end of the unattended install.

Both on Linux and Windows VMs, the default value is 12323:

    guest_port_unattended_install = 12323

This must match with the port number on unattended install files. On Linux VMs, this is hardcoded on kickstart files ‘%post’ section:

    %post --interpreter /usr/bin/python
    ...
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.bind(('', 12323))
    server.listen(1)
    (client, addr) = server.accept()
    client.send("done")
    client.close()

This is a specialization of the [guest\_port](guest_port) configuration entry.

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/tests/kvm/tests/unattended\_install.py](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests/unattended_install.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [redirs](CartesianConfigReference-KVM-redirs.html)

### [Table Of Contents](../index.html)

-   [guest\_port\_unattended\_install](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[guest\_port\_file\_tranfer](CartesianConfigReference-KVM-guest_port_file_transfer.html "previous chapter")

#### Next topic

[images](CartesianConfigReference-KVM-images.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-guest_port_unattended_install.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-images.html "images") |
-   [previous](CartesianConfigReference-KVM-guest_port_file_transfer.html "guest_port_file_tranfer") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
