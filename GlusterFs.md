### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](RegressionTestFarm.html "Setting up a Regression Test Farm for KVM") |
-   [previous](DownloadableImages.html "Links with downloadable images for virt tests") |
-   [Avocado VT 44.0 documentation](index.html) »

GlusterFS support[¶](#glusterfs-support "Permalink to this headline")
=====================================================================

GlusterFS is an open source, distributed file system capable of scaling to several petabytes (actually, 72 brontobytes!) and handling thousands of clients. GlusterFS clusters together storage building blocks over Infiniband RDMA or TCP/IP interconnect, aggregating disk and memory resources and managing data in a single global namespace. GlusterFS is based on a stackable user space design and can deliver exceptional performance for diverse workloads.

More details of GlusterFS can be found under

[http://www.gluster.org/about/](http://www.gluster.org/about/)

GlusterFS is added as a new block backend for qemu and to make use of this feature we require the following components.

More details of GlusterFS-QEMU Integration can be found under

[http://raobharata.wordpress.com/2012/10/29/qemu-glusterfs-native-integration/](http://raobharata.wordpress.com/2012/10/29/qemu-glusterfs-native-integration/)

1.  Qemu- 1.3, 03Dec2012
2.  GlusterFS-3.4
3.  Libvirt-1.0.1, 15Dec2012

How to use in Avocado-VT[¶](#how-to-use-in-avocado-vt "Permalink to this headline")
-----------------------------------------------------------------------------------

You can use Avocado-VT to test GlusterFS support with following steps.

1.  Edit qemu/cfg/tests.cfg with following changes,

<!-- -->

    only glusterfs_support
    remove ‘only no_glusterfs_support’ line from the file

2) Optionally, edit shared/cfg/guest-hw.cfg for the gluster volume name and brick path, default is going to be,

    gluster_volume_name = test-vol
    gluster_brick = /tmp/gluster

How to use manually[¶](#how-to-use-manually "Permalink to this headline")
-------------------------------------------------------------------------

The following is just an example to show how we create gluster volume and run a guest on that volume manually.

Starting Gluster daemon[¶](#starting-gluster-daemon "Permalink to this headline")
---------------------------------------------------------------------------------

    $ service glusterd start

Gluster volume creation[¶](#gluster-volume-creation "Permalink to this headline")
---------------------------------------------------------------------------------

    $ gluster volume create [volume-name]  [hostname/host_ip]:/[brick_path]

E.g.: gluster volume create test-vol satheesh.ibm.com://home/satheesh/images\_gluster

Qemu Img creation[¶](#qemu-img-creation "Permalink to this headline")
---------------------------------------------------------------------

    $ qemu-img create gluster://[hostname]:0/[volume-name]/[image-name] [size]

E.g.: qemu-img create gluster://satheesh.ibm.com:0/test-vol/test\_gluster.img 10G

Example of qemu cmd Line[¶](#example-of-qemu-cmd-line "Permalink to this headline")
-----------------------------------------------------------------------------------

    $ qemu-system-x86_64 --enable-kvm -smp 4 -m 2048 -drive file=gluster://satheesh.ibm.com/test-vol/test_gluster.img,if=virtio -net nic,macaddr=52:54:00:09:0a:0b -net tap,script=/path/to/qemu-ifupVirsh

### [Table Of Contents](index.html)

-   [GlusterFS support](#)
    -   [How to use in Avocado-VT](#how-to-use-in-avocado-vt)
    -   [How to use manually](#how-to-use-manually)
    -   [Starting Gluster daemon](#starting-gluster-daemon)
    -   [Gluster volume creation](#gluster-volume-creation)
    -   [Qemu Img creation](#qemu-img-creation)
    -   [Example of qemu cmd Line](#example-of-qemu-cmd-line)

#### Previous topic

[Links with downloadable images for virt tests](DownloadableImages.html "previous chapter")

#### Next topic

[Setting up a Regression Test Farm for KVM](RegressionTestFarm.html "next chapter")

### This Page

-   [Show Source](_sources/GlusterFs.rst.txt)

### Quick search

### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](RegressionTestFarm.html "Setting up a Regression Test Farm for KVM") |
-   [previous](DownloadableImages.html "Links with downloadable images for virt tests") |
-   [Avocado VT 44.0 documentation](index.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
