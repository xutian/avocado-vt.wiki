### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](WritingSimpleTests.html "Writing your own avocado VT test") |
-   [previous](TestProviders.html "Test Providers") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Writing Tests](index.html) »

Development workflow after the Repository Split[¶](#development-workflow-after-the-repository-split "Permalink to this headline")
=================================================================================================================================

1.  Fork the test provider you want to contribute to in github

[https://help.github.com/articles/fork-a-repo](https://help.github.com/articles/fork-a-repo)

1.  Clone the forked repository. In this example, we’ll assume you cloned the forked repo to

<!-- -->

    /home/user/code/tp-libvirt

1.  Add a file in `~/avocado/data/avocado-vt/test-providers.d`, with a name you like. We’ll assume you chose

<!-- -->

    user-libvirt.ini

1.  Contents of user-libvirt.ini:

<!-- -->

    [provider]
    uri: file:///home/user/code/tp-libvirt
    [libvirt]
    subdir: libvirt/
    [libguestfs]
    subdir: libguestfs/
    [lvsb]
    subdir: lvsb/
    [v2v]
    subdir: v2v/

1.  This should be enough. Now, when you use `--list-tests`, you’ll be able to see entries like:

<!-- -->

    ...
    1 user-libvirt.unattended_install.cdrom.extra_cdrom_ks.default_install.aio_native
    2 user-libvirt.unattended_install.cdrom.extra_cdrom_ks.default_install.aio_threads
    3 user-libvirt.unattended_install.cdrom.extra_cdrom_ks.perf.aio_native
    ...

1.  Modify tests, or add new ones to your heart’s content. When you’re happy with your changes, you may create branches and [send us pull requests](https://help.github.com/articles/using-pull-requests).

#### Previous topic

[Test Providers](TestProviders.html "previous chapter")

#### Next topic

[Writing your own avocado VT test](WritingSimpleTests.html "next chapter")

### This Page

-   [Show Source](../_sources/WritingTests/DevelEnvSetup.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](WritingSimpleTests.html "Writing your own avocado VT test") |
-   [previous](TestProviders.html "Test Providers") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [Writing Tests](index.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
