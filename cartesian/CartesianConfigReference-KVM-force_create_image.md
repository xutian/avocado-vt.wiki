### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-guest_port.html "guest_port") |
-   [previous](CartesianConfigReference-KVM-file_transfer_port.html "file_transfer_port") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

force\_create\_image[¶](#force-create-image "Permalink to this headline")
=========================================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Configures if we want to create an image file during pre processing, **even if it already exists**. To create an image file only if it **does not** exist, use [create\_image](CartesianConfigReference-KVM-create_image.html) instead.

To create an image file **even if it already exists**:

    force_create_image = yes

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/subtests.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/subtests.cfg.sample)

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
-   [check\_image](CartesianConfigReference-KVM-check_image.html)
-   [remove\_image](CartesianConfigReference-KVM-remove_image.html)

### [Table Of Contents](../index.html)

-   [force\_create\_image](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[file\_transfer\_port](CartesianConfigReference-KVM-file_transfer_port.html "previous chapter")

#### Next topic

[guest\_port](CartesianConfigReference-KVM-guest_port.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-force_create_image.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-guest_port.html "guest_port") |
-   [previous](CartesianConfigReference-KVM-file_transfer_port.html "file_transfer_port") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
