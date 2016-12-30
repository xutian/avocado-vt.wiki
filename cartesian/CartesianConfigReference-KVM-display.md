### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-drive_cache.html "drive_cache") |
-   [previous](CartesianConfigReference-KVM-create_image.html "create_image") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

display[¶](#display "Permalink to this headline")
=================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the VM display type. Of course, only one display type is allowed, and current valid options are: vnc, sdl, spice and nographic.

    display = vnc

For VNC displays, the port number is dynamically allocated within the 5900 - 6100 range.

    display = sdl

An SDL display does not use a port, but simply behaves as an X client. If you want to send the SDL display to a different X Server, see x11\_display?

    display = spice

For spice displays, the port number is dynamically allocated within the 8000 - 8100 range.

    display = nographic

nographic for qemu/kvm means that the VM will have no graphical display and that serial I/Os will be redirected to console.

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

### [Table Of Contents](../index.html)

-   [display](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[create\_image](CartesianConfigReference-KVM-create_image.html "previous chapter")

#### Next topic

[drive\_cache](CartesianConfigReference-KVM-drive_cache.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-display.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-drive_cache.html "drive_cache") |
-   [previous](CartesianConfigReference-KVM-create_image.html "create_image") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
