### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](contributing/index.html "Contribution and Community Guide") |
-   [previous](RunQemuUnittests.html "Running QEMU kvm-unit-tests") |
-   [Avocado VT 44.0 documentation](index.html) »

Parallel Jobs[¶](#parallel-jobs "Permalink to this headline")
=============================================================

Avocado-VT ships with a plugin that creates a lock file in a known public location (`/tmp` by default, but configurable) to prevent multiple runs of jobs that include VT tests.

The reason is that, by default, multiple jobs running at the same can access the same data files and cause corruption. Example of data files are the guest images, which are usually modified, either directly or indirectly by the tests.

Checking Installation[¶](#checking-installation "Permalink to this headline")
-----------------------------------------------------------------------------

The vt-joblock is installed and registered by default. To make sure it’s active, run:

    $ avocado plugins

The VT Job lock plugin should be listed:

    Plugins that run before/after the execution of jobs (avocado.plugins.job.prepost):
    ...
    vt-joblock Avocado-VT Job Lock/Unlock
    ...

Configuration[¶](#configuration "Permalink to this headline")
-------------------------------------------------------------

The configuration for the vt-joblock plugin can be found at `/etc/avocado/conf.d/vt_joblock.conf`. Example of a configuration file content follows:

    [plugins.vtjoblock]
    # Directory where the lock file will be located. Avocado should have permission
    # to write to this directory.
    dir=/tmp

The configuration key `dir` lets you set the directory where Avocado will look for an existing lock file before running, and create one if it doesn’t exist yet.

Running Parallel Jobs[¶](#running-parallel-jobs "Permalink to this headline")
-----------------------------------------------------------------------------

Supposing that you have multiple users on a single machine, using different data directories, you can allow parallel VT jobs by setting different lock directories for each user.

To do so, you can add the customized lock directory to the user’s own Avocado configuration file. Start by creating a lock directory:

    [user1@localhost] $ mkdir ~/avocado/data/avocado-vt/lockdir

Then modify the user’s own configuration to point to the newly created lock directory:

    [user1@localhost] $ cat >> ~/.config/avocado/avocado.conf <<EOF
    [plugins.vtjoblock]
    dir=/home/user1/avocado/data/avocado-vt/lockdir
    EOF

Then verify with:

    [user1@localhost] $ avocado config | grep plugins.vtjoblock
    ...
    plugins.vtjoblock.dir          /home/user1/avocado/data/avocado-vt/lockdir
    ...

Do the same thing for other users and their jobs will not be locked by one another.

### [Table Of Contents](index.html)

-   [Parallel Jobs](#)
    -   [Checking Installation](#checking-installation)
    -   [Configuration](#configuration)
    -   [Running Parallel Jobs](#running-parallel-jobs)

#### Previous topic

[Running QEMU kvm-unit-tests](RunQemuUnittests.html "previous chapter")

#### Next topic

[Contribution and Community Guide](contributing/index.html "next chapter")

### This Page

-   [Show Source](_sources/ParallelJobs.rst.txt)

### Quick search

### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](contributing/index.html "Contribution and Community Guide") |
-   [previous](RunQemuUnittests.html "Running QEMU kvm-unit-tests") |
-   [Avocado VT 44.0 documentation](index.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
