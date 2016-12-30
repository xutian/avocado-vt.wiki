### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](Networking.html "Networking") |
-   [previous](CartesianConfig.html "Cartesian Configuration") |
-   [Avocado VT 44.0 documentation](index.html) »

Building test applications[¶](#building-test-applications "Permalink to this headline")
=======================================================================================

This is a description of how to build test applications from a test case.

Dependencies[¶](#dependencies "Permalink to this headline")
-----------------------------------------------------------

If you write an application that is supposed to be run on the test-target, place it in the directory ../deps/\<name\>/ relative to where your test case is placed. The easiest way to obtain the full path to this directory is by calling data\_dir.get\_deps\_dir(“\<name\>”). Don’t forget to add from virttest import data\_dir to your test case.

Besides the source file, create a Makefile that will be used to build your test application. The below example shows a Makefile for the application for the timedrift test cases. The remote\_build module requires that a Makefile is included with all test applications.

    CFLAGS+=-Wall
    LDLIBS+=-lrt

    .PHONY: clean

    all: clktest get_tsc

    clktest: clktest.o

    get_tsc: get_tsc.o

    clean:
            rm -f clktest get_tsc

remote\_build[¶](#remote-build "Permalink to this headline")
------------------------------------------------------------

To simplify the building of applications on target, and to simplify avoiding the building of applications on target when they are installed pre-built, use the remote\_build module. This module handles both the transfer of files, and running make on target.

A simple example:

    address = vm.get_address(0)
    source_dir = data_dir.get_deps_dir("<testapp>")
    builder = remote_build.Builder(params, address, source_dir)
    full_build_path = builder.build()

In this case, we utilize the .build() method, which execute the necessary methods in builder to copy all files to target and run make (if needed). When done, .build() will return the full path on target to the application that was just built. Be sure to use this path when running your test application, as the path is changed if the parameters of the build is changed. For example:

    session.cmd_status("%s --test" % os.path.join(full_build_path, "testapp"))

The remote\_build.Builder class can give you fine-grained control over your build process as well. Another way to write the above .build() invocation above is:

    builder = remote_build.Builder(params, address, source_dir)
    if builder.sync_directories():
        builder.make()
    full_build_path = builder.full_build_path

This pattern can be useful if you e.g. would like to add an additional command to run before builder.make(), perhaps to install some extra dependencies.

### [Table Of Contents](index.html)

-   [Building test applications](#)
    -   [Dependencies](#dependencies)
    -   [remote\_build](#remote-build)

#### Previous topic

[Cartesian Configuration](CartesianConfig.html "previous chapter")

#### Next topic

[Networking](Networking.html "next chapter")

### This Page

-   [Show Source](_sources/BuildingTestApplications.rst.txt)

### Quick search

### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](Networking.html "Networking") |
-   [previous](CartesianConfig.html "Cartesian Configuration") |
-   [Avocado VT 44.0 documentation](index.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
