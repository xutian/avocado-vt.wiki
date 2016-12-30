### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-keep_screendumps.html "keep_screendumps") |
-   [previous](CartesianConfigReference-KVM-image_size.html "image_size") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

keep\_ppm\_files[¶](#keep-ppm-files "Permalink to this headline")
=================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Configures whether should we keep the original screedump files in [PPM](http://en.wikipedia.org/wiki/Netpbm_format) format when converting them to [PNG](http://en.wikipedia.org/wiki/PNG_file_format), according to [convert\_ppm\_files\_to\_png](convert_ppm_files_to_png)

To keep the PPM files:

    keep_ppm_files = yes

To keep the PPM files only on situations with failures:

    keep_ppm_files_on_error = yes

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

This configuration key is not currently defined on any sample cartesian configuration file, but a sample (commented out) appears on:

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/virt\_env\_process.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_env_process.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

### [Table Of Contents](../index.html)

-   [keep\_ppm\_files](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[image\_size](CartesianConfigReference-KVM-image_size.html "previous chapter")

#### Next topic

[keep\_screendumps](CartesianConfigReference-KVM-keep_screendumps.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-keep_ppm_files.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-keep_screendumps.html "keep_screendumps") |
-   [previous](CartesianConfigReference-KVM-image_size.html "image_size") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
