### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](Introduction.html "About Avocado-VT") |
-   [Avocado VT 44.0 documentation](#) »

Avocado-VT User’s Guide[¶](#avocado-vt-user-s-guide "Permalink to this headline")
=================================================================================

Contents:

-   [About Avocado-VT](Introduction.html)
    -   [About virt-test](Introduction.html#about-virt-test)
-   [Getting Started](GetStartedGuide.html)
    -   [Installing Avocado](GetStartedGuide.html#installing-avocado)
    -   [Installing Avocado-VT](GetStartedGuide.html#installing-avocado-vt)
    -   [First steps with Avocado-VT](GetStartedGuide.html#first-steps-with-avocado-vt)
-   [Writing Tests](WritingTests/index.html)
    -   [Test Providers](WritingTests/TestProviders.html)
    -   [Development workflow after the Repository Split](WritingTests/DevelEnvSetup.html)
    -   [Writing your own avocado VT test](WritingTests/WritingSimpleTests.html)
    -   [Defining New Guests](WritingTests/DefiningNewGuests.html)
-   [Install Optional Packages](InstallOptionalPackages.html)
    -   [Fedora and EL](InstallOptionalPackages.html#fedora-and-el)
    -   [Debian](InstallOptionalPackages.html#debian)
-   [Listing guests](ListingGuests.html)

Advanced Topics and Maintenance[¶](#advanced-topics-and-maintenance "Permalink to this headline")
=================================================================================================

Contents:

-   [How tests are run](HowTestsAreRun.html)
-   [Cartesian Configuration](CartesianConfig.html)
    -   [Keys and values](CartesianConfig.html#keys-and-values)
    -   [Variants](CartesianConfig.html#variants)
    -   [Named variants](CartesianConfig.html#named-variants)
    -   [Dependencies](CartesianConfig.html#dependencies)
    -   [Filters](CartesianConfig.html#filters)
    -   [Value Substitutions](CartesianConfig.html#value-substitutions)
    -   [Key sub-arrays](CartesianConfig.html#key-sub-arrays)
    -   [Include statements](CartesianConfig.html#include-statements)
    -   [Combinatorial outcome](CartesianConfig.html#combinatorial-outcome)
    -   [Formal definition](CartesianConfig.html#formal-definition)
    -   [Examples](CartesianConfig.html#examples)
    -   [Default Configuration Files](CartesianConfig.html#default-configuration-files)
-   [Building test applications](BuildingTestApplications.html)
    -   [Dependencies](BuildingTestApplications.html#dependencies)
    -   [remote\_build](BuildingTestApplications.html#remote-build)
-   [Networking](Networking.html)
    -   [Configuration](Networking.html#configuration)
    -   [TestCases](Networking.html#testcases)
-   [Performance Testing](PerformanceTesting.html)
    -   [Performance subtests](PerformanceTesting.html#performance-subtests)
    -   [Environment setup](PerformanceTesting.html#environment-setup)
    -   [Execute testing](PerformanceTesting.html#execute-testing)
    -   [Analysis result](PerformanceTesting.html#analysis-result)
    -   [Regression results](PerformanceTesting.html#regression-results)
-   [Setup a virtual environment for multi host tests](VirtualEnvMultihost.html)
    -   [Problem:](VirtualEnvMultihost.html#problem)
    -   [Nested Virtualization:](VirtualEnvMultihost.html#nested-virtualization)
    -   [Configuration for multi-host virt tests:](VirtualEnvMultihost.html#configuration-for-multi-host-virt-tests)
    -   [Config of host system](VirtualEnvMultihost.html#config-of-host-system)
    -   [Config of Guest L0](VirtualEnvMultihost.html#config-of-guest-l0)
    -   [Config of Guest L0 System](VirtualEnvMultihost.html#config-of-guest-l0-system)
    -   [Check Guest L0 System](VirtualEnvMultihost.html#check-guest-l0-system)
    -   [Start for multi-host virt tests:](VirtualEnvMultihost.html#start-for-multi-host-virt-tests)
    -   [Manually from host machine](VirtualEnvMultihost.html#manually-from-host-machine)
    -   [More details:](VirtualEnvMultihost.html#more-details)
-   [Multi Host Migration Tests](MultiHostMigration.html)
    -   [Running Multi Host Migration Tests](MultiHostMigration.html#running-multi-host-migration-tests)
    -   [Prerequesites](MultiHostMigration.html#prerequesites)
    -   [Setup step by step](MultiHostMigration.html#setup-step-by-step)
-   [Links with downloadable images for virt tests](DownloadableImages.html)
    -   [Winutils ISO](DownloadableImages.html#winutils-iso)
    -   [JeOS image](DownloadableImages.html#jeos-image)
-   [GlusterFS support](GlusterFs.html)
    -   [How to use in Avocado-VT](GlusterFs.html#how-to-use-in-avocado-vt)
    -   [How to use manually](GlusterFs.html#how-to-use-manually)
    -   [Starting Gluster daemon](GlusterFs.html#starting-gluster-daemon)
    -   [Gluster volume creation](GlusterFs.html#gluster-volume-creation)
    -   [Qemu Img creation](GlusterFs.html#qemu-img-creation)
    -   [Example of qemu cmd Line](GlusterFs.html#example-of-qemu-cmd-line)
-   [Setting up a Regression Test Farm for KVM](RegressionTestFarm.html)
    -   [Some conventions](RegressionTestFarm.html#some-conventions)
    -   [CLI vs Web UI](RegressionTestFarm.html#cli-vs-web-ui)
    -   [Step 1 - Install an autotest server](RegressionTestFarm.html#step-1-install-an-autotest-server)
    -   [Step 2 - Add test machines](RegressionTestFarm.html#step-2-add-test-machines)
    -   [Step 3 - Prepare the test jobs](RegressionTestFarm.html#step-3-prepare-the-test-jobs)
    -   [sanity job](RegressionTestFarm.html#sanity-job)
    -   [stable job](RegressionTestFarm.html#stable-job)
    -   [Setup cobbler to install hosts](RegressionTestFarm.html#setup-cobbler-to-install-hosts)
    -   [Painful trial and error process to adjust details](RegressionTestFarm.html#painful-trial-and-error-process-to-adjust-details)
-   [Installing Windows virtio drivers with Avocado-VT](InstallWinVirtio.html)
    -   [A bit of context on windows virtio drivers install](InstallWinVirtio.html#a-bit-of-context-on-windows-virtio-drivers-install)
    -   [Step by step procedure](InstallWinVirtio.html#step-by-step-procedure)
-   [Running QEMU kvm-unit-tests](RunQemuUnittests.html)
    -   [Run kvm-unit-tests in avocado](RunQemuUnittests.html#run-kvm-unit-tests-in-avocado)
    -   [Run kvm-unit-tests in avocado-vt](RunQemuUnittests.html#run-kvm-unit-tests-in-avocado-vt)
-   [Parallel Jobs](ParallelJobs.html)
    -   [Checking Installation](ParallelJobs.html#checking-installation)
    -   [Configuration](ParallelJobs.html#configuration)
    -   [Running Parallel Jobs](ParallelJobs.html#running-parallel-jobs)
-   [Contribution and Community Guide](contributing/index.html)
    -   [Contact information](contributing/ContactInfo.html)
    -   [Downloading the Source](contributing/DownloadSource.html)
    -   [Avocado VT Development Workflow](contributing/DevelopmentWorkflow.html)
    -   [Contributions Guidelines and Tips](contributing/Guidelines.html)

API Reference[¶](#api-reference "Permalink to this headline")
=============================================================

-   [virttest](api/modules.html)

Cartesian Config Reference[¶](#cartesian-config-reference "Permalink to this headline")
=======================================================================================

-   [Cartesian Config](cartesian/index.html)

Indices and tables[¶](#indices-and-tables "Permalink to this headline")
-----------------------------------------------------------------------

-   [Index](genindex.html)
-   [Module Index](py-modindex.html)
-   [Search Page](search.html)

### [Table Of Contents](#)

-   [Avocado-VT User’s Guide](#)
-   [Advanced Topics and Maintenance](#advanced-topics-and-maintenance)
-   [API Reference](#api-reference)
-   [Cartesian Config Reference](#cartesian-config-reference)
    -   [Indices and tables](#indices-and-tables)

#### Next topic

[About Avocado-VT](Introduction.html "next chapter")

### This Page

-   [Show Source](_sources/index.rst.txt)

### Quick search

### Navigation

-   [index](genindex.html "General Index")
-   [modules](py-modindex.html "Python Module Index") |
-   [next](Introduction.html "About Avocado-VT") |
-   [Avocado VT 44.0 documentation](#) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
