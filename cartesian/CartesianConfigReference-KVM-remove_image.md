### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-spice.html "spice") |
-   [previous](CartesianConfigReference-KVM-redirs.html "redirs") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

remove\_image[¶](#remove-image "Permalink to this headline")
============================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Configures if we want to remove image files during post processing.

To keep all images after running tests:

    remove_image = no

On a test with multiple transient images, to remove all but the main image (**image1**), use:

    remove_image = yes
    remove_image_image1 = no

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/tests\_base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/tests_base.cfg.sample)

Used By[¶](#used-by "Permalink to this headline")
-------------------------------------------------

-   [client/virt/virt\_env\_process.py](https://github.com/autotest/autotest/blob/master/client/virt/virt_env_process.py)

Referenced By[¶](#referenced-by "Permalink to this headline")
-------------------------------------------------------------

No other documentation currently references this configuration key.

See Also[¶](#see-also "Permalink to this headline")
---------------------------------------------------

-   [images](CartesianConfigReference-KVM-images.html)
-   [image\_name](CartesianConfigReference-KVM-image_name.html)
-   [image\_format](CartesianConfigReference-KVM-image_format.html)
-   [create\_image](CartesianConfigReference-KVM-create_image.html)
-   [force\_create\_image](CartesianConfigReference-KVM-force_create_image.html)

### [Table Of Contents](../index.html)

-   [remove\_image](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[redirs](CartesianConfigReference-KVM-redirs.html "previous chapter")

#### Next topic

[spice](CartesianConfigReference-KVM-spice.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-remove_image.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-spice.html "spice") |
-   [previous](CartesianConfigReference-KVM-redirs.html "redirs") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
