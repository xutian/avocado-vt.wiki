### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-create_image.html "create_image") |
-   [previous](CartesianConfigReference-KVM-check_image.html "check_image") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

convert\_ppm\_files\_to\_png[¶](#convert-ppm-files-to-png "Permalink to this headline")
=======================================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Configures whether files generated from screenshots in [PPM format](http://en.wikipedia.org/wiki/Netpbm_format) should be automatically converted to [PNG](http://en.wikipedia.org/wiki/PNG_file_format) files.

    convert_ppm_files_to_png = yes

Usually we’re only interested in spending time converting files for easier viewing on situations with failures:

    convert_ppm_files_to_png_on_error = yes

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

-   [convert\_ppm\_files\_to\_png](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)

#### Previous topic

[check\_image](CartesianConfigReference-KVM-check_image.html "previous chapter")

#### Next topic

[create\_image](CartesianConfigReference-KVM-create_image.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-convert_ppm_files_to_png.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-create_image.html "create_image") |
-   [previous](CartesianConfigReference-KVM-check_image.html "check_image") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
