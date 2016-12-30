### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-kill_unresponsive_vms.html "kill_unresponsive_vms") |
-   [previous](CartesianConfigReference-KVM-keep_ppm_files.html "keep_ppm_files") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

keep\_screendumps[¶](#keep-screendumps "Permalink to this headline")
====================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Flags whether screendumps (screenshots of the VM console) should be kept or delete during post processing.

To keep the screendumps:

    keep_screendumps = yes

Usually we’re only interested in keeping screendumps on situations with failures, to ease the debugging:

    keep_screendumps_on_error = yes

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

The stock configuration key (without suffix) is not currently defined on any sample cartesian configuration file.

The configuration key with the ‘on\_error’ suffix is defined on:

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/virt\_env\_process.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_env_process.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

### [Table Of Contents](../index.html)

-   [keep\_screendumps](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[keep\_ppm\_files](CartesianConfigReference-KVM-keep_ppm_files.html "previous chapter")

#### Next topic

[kill\_unresponsive\_vms](CartesianConfigReference-KVM-kill_unresponsive_vms.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-keep_screendumps.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-kill_unresponsive_vms.html "kill_unresponsive_vms") |
-   [previous](CartesianConfigReference-KVM-keep_ppm_files.html "keep_ppm_files") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
