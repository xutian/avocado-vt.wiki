### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-post_command.html "post_command") |
-   [previous](CartesianConfigReference-KVM-pre_command_noncritical.html "pre_command_noncritical") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

profilers[¶](#profilers "Permalink to this headline")
=====================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Sets the list of Autotest profilers to be enabled during the test run (they’re removed from the job’s list of profilers when the test finishes).

This is commonly used to enable the [kvm\_stat](https://github.com/autotest/autotest/blob/master/client/profilers/kvm_stat/kvm_stat.py) profiler:

    profilers = kvm_stat

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/virt\_utils.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_utils.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [Setting up profiling on virt-test](../../Profiling)
-   [Using and developing job profilers](../../../AddingProfiler)

### [Table Of Contents](../index.html)

-   [profilers](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[pre\_command\_noncritical](CartesianConfigReference-KVM-pre_command_noncritical.html "previous chapter")

#### Next topic

[post\_command](CartesianConfigReference-KVM-post_command.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-profilers.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-post_command.html "post_command") |
-   [previous](CartesianConfigReference-KVM-pre_command_noncritical.html "pre_command_noncritical") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
