### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-monitors.html "monitors") |
-   [previous](CartesianConfigReference-KVM-mem.html "mem") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

migration\_mode[¶](#migration-mode "Permalink to this headline")
================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

If migration mode is specified, the VM will be started in incoming mode for migration. Valid modes for migration are: **tcp**, **unix** and **exec**.

To start a VM in incoming mode for receiving migration data via tcp:

    migration_mode = tcp

A port will be allocated from the range 5200 to 6000.

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

This configuration item is currently not defined on a sample cartesian configuration file.

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/tests/kvm/migration\_control.srv](https://github.com/autotest/autotest/blob/master/client/tests/kvm/migration_control.srv)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

### [Table Of Contents](../index.html)

-   [migration\_mode](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[mem](CartesianConfigReference-KVM-mem.html "previous chapter")

#### Next topic

[monitors](CartesianConfigReference-KVM-monitors.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-migration_mode.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-monitors.html "monitors") |
-   [previous](CartesianConfigReference-KVM-mem.html "mem") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
