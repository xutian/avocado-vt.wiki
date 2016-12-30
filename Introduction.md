### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](GetStartedGuide.html "Getting Started") |
-   [previous](index.html "Avocado-VT User’s Guide") |
-   [Avocado VT 44.0 documentation](index.html) »

About Avocado-VT[¶](#about-avocado-vt "Permalink to this headline")
===================================================================

Avocado-VT is a compatibility plugin that lets you execute virtualization related tests (then known as virt-test), with all conveniences provided by Avocado.

Its main purpose is to serve as an automated regression testing tool for virt developers, and for doing regular automated testing of virt technologies (provided you use it with the server testing infrastructure).

Avocado-VT aims to be a centralizing project for most of the virt functional and performance testing needs. We cover:

-   Guest OS install, for both Windows (WinXP - Win7) and Linux (RHEL, Fedora, OpenSUSE and others through step engine mechanism)
-   Serial output for Linux guests
-   Migration, networking, timedrift and other types of tests

For the qemu subtests, we can do things like:

-   Monitor control for both human and QMP protocols
-   Build and use qemu using various methods (source tarball, git repo, rpm)
-   Some level of performance testing can be made.
-   The KVM unit tests can be run comfortably from inside virt-test, we do have full integration with the unittest execution

We support x86\_64 hosts with hardware virtualization support (AMD and Intel), and Intel 32 and 64 bit guest operating systems.

About virt-test[¶](#about-virt-test "Permalink to this headline")
-----------------------------------------------------------------

Virt-test is the project that became Avocado-VT. It used to live under the Autotest umbrella, under:

[http://github.com/autotest/virt-test](http://github.com/autotest/virt-test)

That repository is now frozen and only available at that location for historical purposes.

### [Table Of Contents](index.html)

-   [About Avocado-VT](#)
    -   [About virt-test](#about-virt-test)

#### Previous topic

[Avocado-VT User’s Guide](index.html "previous chapter")

#### Next topic

[Getting Started](GetStartedGuide.html "next chapter")

### This Page

-   [Show Source](_sources/Introduction.rst.txt)

### Quick search

### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](GetStartedGuide.html "Getting Started") |
-   [previous](index.html "Avocado-VT User’s Guide") |
-   [Avocado VT 44.0 documentation](index.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
