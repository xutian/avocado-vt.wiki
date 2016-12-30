### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigParametersIntro.html "Parameters") |
-   [previous](../api/virttest.utils_test.qemu.html "virttest.utils_test.qemu package") |
-   [Avocado VT 44.0 documentation](../index.html) »

Cartesian Config[¶](#cartesian-config "Permalink to this headline")
===================================================================

Reference documentation of the cartesian config format.

Contents:

-   [Parameters](CartesianConfigParametersIntro.html)
    -   [Addressing objects (VMs, images, NICs etc)](CartesianConfigParametersIntro.html#addressing-objects-vms-images-nics-etc)
    -   [Parameters used by the test dispatching system](CartesianConfigParametersIntro.html#parameters-used-by-the-test-dispatching-system)
    -   [Parameters used by the preprocessor](CartesianConfigParametersIntro.html#parameters-used-by-the-preprocessor)
    -   [Parameters used by the postprocessor](CartesianConfigParametersIntro.html#parameters-used-by-the-postprocessor)
    -   [Test parameters](CartesianConfigParametersIntro.html#test-parameters)
    -   [Real world example](CartesianConfigParametersIntro.html#real-world-example)
-   [Cartesian Config Reference](CartesianConfigReference.html)
    -   [bridge](CartesianConfigReference-KVM-bridge.html)
    -   [cdroms](CartesianConfigReference-KVM-cdroms.html)
    -   [cd\_format](CartesianConfigReference-KVM-cd_format.html)
    -   [check\_image](CartesianConfigReference-KVM-check_image.html)
    -   [convert\_ppm\_files\_to\_png](CartesianConfigReference-KVM-convert_ppm_files_to_png.html)
    -   [create\_image](CartesianConfigReference-KVM-create_image.html)
    -   [display](CartesianConfigReference-KVM-display.html)
    -   [drive\_cache](CartesianConfigReference-KVM-drive_cache.html)
    -   [drive\_format](CartesianConfigReference-KVM-drive_format.html)
    -   [drive\_index](CartesianConfigReference-KVM-drive_index.html)
    -   [drive\_werror](CartesianConfigReference-KVM-drive_werror.html)
    -   [drive\_serial](CartesianConfigReference-KVM-drive_serial.html)
    -   [file\_transfer\_client](CartesianConfigReference-KVM-file_transfer_client.html)
    -   [file\_transfer\_port](CartesianConfigReference-KVM-file_transfer_port.html)
    -   [force\_create\_image](CartesianConfigReference-KVM-force_create_image.html)
    -   [guest\_port](CartesianConfigReference-KVM-guest_port.html)
    -   [guest\_port\_remote\_shell](CartesianConfigReference-KVM-guest_port_remote_shell.html)
    -   [guest\_port\_file\_tranfer](CartesianConfigReference-KVM-guest_port_file_transfer.html)
    -   [guest\_port\_unattended\_install](CartesianConfigReference-KVM-guest_port_unattended_install.html)
    -   [images](CartesianConfigReference-KVM-images.html)
    -   [images\_good](CartesianConfigReference-KVM-images_good.html)
    -   [image\_format](CartesianConfigReference-KVM-image_format.html)
    -   [image\_name](CartesianConfigReference-KVM-image_name.html)
    -   [image\_raw\_device](CartesianConfigReference-KVM-image_raw_device.html)
    -   [image\_size](CartesianConfigReference-KVM-image_size.html)
    -   [keep\_ppm\_files](CartesianConfigReference-KVM-keep_ppm_files.html)
    -   [keep\_screendumps](CartesianConfigReference-KVM-keep_screendumps.html)
    -   [kill\_unresponsive\_vms](CartesianConfigReference-KVM-kill_unresponsive_vms.html)
    -   [kill\_vm](CartesianConfigReference-KVM-kill_vm.html)
    -   [kill\_vm\_gracefully](CartesianConfigReference-KVM-kill_vm_gracefully.html)
    -   [kill\_vm\_timeout](CartesianConfigReference-KVM-kill_vm_timeout.html)
    -   [login\_timeout](CartesianConfigReference-KVM-login_timeout.html)
    -   [main\_monitor](CartesianConfigReference-KVM-main_monitor.html)
    -   [main\_vm](CartesianConfigReference-KVM-main_vm.html)
    -   [mem](CartesianConfigReference-KVM-mem.html)
    -   [migration\_mode](CartesianConfigReference-KVM-migration_mode.html)
    -   [monitors](CartesianConfigReference-KVM-monitors.html)
    -   [monitor\_type](CartesianConfigReference-KVM-monitor_type.html)
    -   [nic\_mode](CartesianConfigReference-KVM-nic_mode.html)
    -   [nics](CartesianConfigReference-KVM-nics.html)
    -   [pre\_command](CartesianConfigReference-KVM-pre_command.html)
    -   [pre\_command\_timeout](CartesianConfigReference-KVM-pre_command_timeout.html)
    -   [pre\_command\_noncritical](CartesianConfigReference-KVM-pre_command_noncritical.html)
    -   [profilers](CartesianConfigReference-KVM-profilers.html)
    -   [post\_command](CartesianConfigReference-KVM-post_command.html)
    -   [post\_command\_timeout](CartesianConfigReference-KVM-post_command_timeout.html)
    -   [post\_command\_noncritical](CartesianConfigReference-KVM-post_command_noncritical.html)
    -   [qemu\_binary](CartesianConfigReference-KVM-qemu_binary.html)
    -   [qemu\_img\_binary](CartesianConfigReference-KVM-qemu_img_binary.html)
    -   [qxl\_dev\_nr](CartesianConfigReference-KVM-qxl_dev_nr.html)
    -   [qxl](CartesianConfigReference-KVM-qxl.html)
    -   [redirs](CartesianConfigReference-KVM-redirs.html)
    -   [remove\_image](CartesianConfigReference-KVM-remove_image.html)
    -   [spice](CartesianConfigReference-KVM-spice.html)

#### Previous topic

[virttest.utils\_test.qemu package](../api/virttest.utils_test.qemu.html "previous chapter")

#### Next topic

[Parameters](CartesianConfigParametersIntro.html "next chapter")

### This Page

-   [Show Source](../_sources/cartesian/index.rst.txt)

### Quick search

### Navigation

-   [index](../genindex.html "General Index")
-   [modules](../py-modindex.html "Python Module Index") |
-   [next](CartesianConfigParametersIntro.html "Parameters") |
-   [previous](../api/virttest.utils_test.qemu.html "virttest.utils_test.qemu package") |
-   [Avocado VT 44.0 documentation](../index.html) »

© Copyright 2014, Red Hat. Created using [Sphinx](http://sphinx-doc.org/) 1.5.1.
