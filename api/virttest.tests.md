### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.unittest_utils.html "virttest.unittest_utils package") |
-   [previous](virttest.staging.backports.simplejson.html "virttest.staging.backports.simplejson package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

virttest.tests package[¶](#virttest-tests-package "Permalink to this headline")
===============================================================================

Submodules[¶](#submodules "Permalink to this headline")
-------------------------------------------------------

virttest.tests.unattended\_install module[¶](#module-virttest.tests.unattended_install "Permalink to this headline")
--------------------------------------------------------------------------------------------------------------------

 *class*`virttest.tests.unattended_install.``RemoteInstall`(*path*, *ip*, *port*, *filename*)[¶](#virttest.tests.unattended_install.RemoteInstall "Permalink to this definition")  
Bases: `object`

Represents a install http server that we can master according to our needs.

 `close`()[¶](#virttest.tests.unattended_install.RemoteInstall.close "Permalink to this definition")  

 `get_answer_file_path`(*filename*)[¶](#virttest.tests.unattended_install.RemoteInstall.get_answer_file_path "Permalink to this definition")  

 `get_url`()[¶](#virttest.tests.unattended_install.RemoteInstall.get_url "Permalink to this definition")  

 *class*`virttest.tests.unattended_install.``UnattendedInstallConfig`(*test*, *params*, *vm*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig "Permalink to this definition")  
Bases: `object`

Creates a floppy disk image that will contain a config file for unattended OS install. The parameters to the script are retrieved from environment variables.

Sets class attributes from test parameters.

Parameters:

-   **test** – QEMU test object.
-   **params** – Dictionary with test parameters.

 `answer_kickstart`(*answer\_path*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.answer_kickstart "Permalink to this definition")  
Replace KVM\_TEST\_CDKEY (in the unattended file) with the cdkey provided for this test and replace the KVM\_TEST\_MEDIUM with the tree url or nfs address provided for this test.

Returns:

Answer file contents

 `answer_suse_xml`(*answer\_path*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.answer_suse_xml "Permalink to this definition")  

 `answer_windows_ini`(*answer\_path*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.answer_windows_ini "Permalink to this definition")  

 `answer_windows_xml`(*answer\_path*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.answer_windows_xml "Permalink to this definition")  

 `get_driver_hardware_id`(*\*args*, *\*\*kwargs*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.get_driver_hardware_id "Permalink to this definition")  
Get windows driver’s hardware id from inf files.

Parameters:

-   **dirver** – Configurable driver name.
-   **run\_cmd** – Use hardware id in windows cmd command or not.

Returns:

Windows driver’s hardware id

 `preseed_initrd`()[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.preseed_initrd "Permalink to this definition")  
Puts a preseed file inside a gz compressed initrd file.

Debian and Ubuntu use preseed as the OEM install mechanism. The only way to get fully automated setup without resorting to kernel params is to add a preseed.cfg file at the root of the initrd image.

 `set_unattended_param_in_kernel`(*unattended\_file\_url*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.set_unattended_param_in_kernel "Permalink to this definition")  
Check if kernel parameter that sets the unattended installation file is present. Add the parameter with the passed URL if it does not exist, otherwise replace the existing URL.

Parameters:

**unattended\_file\_url** – URL to unattended installation file

Returns:

modified kernel parameters

 `setup`()[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.setup "Permalink to this definition")  
Configure the environment for unattended install.

Uses an appropriate strategy according to each install model.

 `setup_boot_disk`()[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.setup_boot_disk "Permalink to this definition")  

 `setup_cdrom`(*\*args*, *\*\*kwargs*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.setup_cdrom "Permalink to this definition")  
Mount cdrom and copy vmlinuz and initrd.img.

 `setup_import`()[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.setup_import "Permalink to this definition")  

 `setup_nfs`()[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.setup_nfs "Permalink to this definition")  
Copy the vmlinuz and initrd.img from nfs.

 `setup_unattended_http_server`()[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.setup_unattended_http_server "Permalink to this definition")  
Setup a builtin http server for serving the kickstart file

Does nothing if unattended file is not a kickstart file

 `setup_url`(*\*args*, *\*\*kwargs*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.setup_url "Permalink to this definition")  
Download the vmlinuz and initrd.img from URL.

 `setup_url_auto`(*\*args*, *\*\*kwargs*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.setup_url_auto "Permalink to this definition")  
Configures the builtin web server for serving content

 `update_driver_hardware_id`(*\*args*, *\*\*kwargs*)[¶](#virttest.tests.unattended_install.UnattendedInstallConfig.update_driver_hardware_id "Permalink to this definition")  
Update driver string with the hardware id get from inf files

@driver: driver string :return: new driver string

 `virttest.tests.unattended_install.``copy_file_from_nfs`(*src*, *dst*, *mount\_point*, *image\_name*)[¶](#virttest.tests.unattended_install.copy_file_from_nfs "Permalink to this definition")  

 `virttest.tests.unattended_install.``start_auto_content_server_thread`(*port*, *path*)[¶](#virttest.tests.unattended_install.start_auto_content_server_thread "Permalink to this definition")  

 `virttest.tests.unattended_install.``start_syslog_server_thread`(*address*, *port*, *tcp*)[¶](#virttest.tests.unattended_install.start_syslog_server_thread "Permalink to this definition")  

 `virttest.tests.unattended_install.``start_unattended_server_thread`(*port*, *path*)[¶](#virttest.tests.unattended_install.start_unattended_server_thread "Permalink to this definition")  

 `virttest.tests.unattended_install.``string_in_serial_log`(*serial\_log\_file\_path*, *string*)[¶](#virttest.tests.unattended_install.string_in_serial_log "Permalink to this definition")  
Check if string appears in serial console log file.

Parameters:

-   **serial\_log\_file\_path** – Path to the installation serial log file.
-   **string** – String to look for in serial log file.

Returns:

Whether the string is found in serial log file.

Raise:

IOError: Serial console log file could not be read.

 `virttest.tests.unattended_install.``terminate_auto_content_server_thread`()[¶](#virttest.tests.unattended_install.terminate_auto_content_server_thread "Permalink to this definition")  

 `virttest.tests.unattended_install.``terminate_syslog_server_thread`()[¶](#virttest.tests.unattended_install.terminate_syslog_server_thread "Permalink to this definition")  

 `virttest.tests.unattended_install.``terminate_unattended_server_thread`()[¶](#virttest.tests.unattended_install.terminate_unattended_server_thread "Permalink to this definition")  

Module contents[¶](#module-virttest.tests "Permalink to this headline")
-----------------------------------------------------------------------

### [Table Of Contents](../index.html)

-   [virttest.tests package](#)
    -   [Submodules](#submodules)
    -   [virttest.tests.unattended\_install module](#module-virttest.tests.unattended_install)
    -   [Module contents](#module-virttest.tests)

#### Previous topic

[virttest.staging.backports.simplejson package](virttest.staging.backports.simplejson.html "previous chapter")

#### Next topic

[virttest.unittest\_utils package](virttest.unittest_utils.html "next chapter")

### This Page

-   [Show Source](../_sources/api/virttest.tests.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](virttest.unittest_utils.html "virttest.unittest_utils package") |
-   [previous](virttest.staging.backports.simplejson.html "virttest.staging.backports.simplejson package") |
-   [Avocado VT 44.0 documentation](../index.html) »
-   [virttest](modules.html) »
-   [virttest package](virttest.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
