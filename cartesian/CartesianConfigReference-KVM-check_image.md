### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-convert_ppm_files_to_png.html "convert_ppm_files_to_png") |
-   [previous](CartesianConfigReference-KVM-cd_format.html "cd_format") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

check\_image[¶](#check-image "Permalink to this headline")
==========================================================

Description[¶](#description "Permalink to this headline")
---------------------------------------------------------

Configures if we want to run a check on the image files during post processing. A check usually means running ‘qemu-img info’ and ‘qemu-img check’.

This is currently only enabled when [image\_format](CartesianConfigReference-KVM-image_format.html) is set to ‘qcow2’.

    variants:
        - @qcow2:
            image_format = qcow2
            check_image = yes

Defined On[¶](#defined-on "Permalink to this headline")
-------------------------------------------------------

-   [client/tests/kvm/base.cfg.sample](https://github.com/autotest/autotest/blob/master/client/tests/kvm/base.cfg.sample)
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
-   [remove\_image](CartesianConfigReference-KVM-remove_image.html)

### [Table Of Contents](../index.html)

-   [check\_image](#)
    -   [Description](#description)
    -   [Defined On](#defined-on)
    -   [Used By](#used-by)
    -   [Referenced By](#referenced-by)
    -   [See Also](#see-also)

#### Previous topic

[cd\_format](CartesianConfigReference-KVM-cd_format.html "previous chapter")

#### Next topic

[convert\_ppm\_files\_to\_png](CartesianConfigReference-KVM-convert_ppm_files_to_png.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/CartesianConfigReference-KVM-check_image.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigReference-KVM-convert_ppm_files_to_png.html "convert_ppm_files_to_png") |
-   [previous](CartesianConfigReference-KVM-cd_format.html "cd_format") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Cartesian Config](index.html) »
-   [Cartesian Config Reference](CartesianConfigReference.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
