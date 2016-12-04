* [Grab a copy of `xboot`.](https://github.com/real-xinu/xinu-galileo/tree/xboot) It contains the TFTP code, validation, and loading functions for the main Xinu copy. In order to setup a galileo board from scratch to `netboot` Xinu, you will need `xboot` but you will also need to place several files on the sdcard. [These files can be found here.](https://github.com/real-xinu/xinu-galileo-sdcard)

* To setup xinu for `netboot`, you essentially copy the files from the `...-sdcard` repository as well as a built version of `xboot` (should go in the 'root' directory of the sdcard) onto your sdcard that you will ultimately insert into your galileo.

* The grub configuration files included in the sdcard repository are set up to boot `xboot`. The `xboot` image then contacts the DHCP server to perform the `netboot`. The DHCP server and your TFTP server will need to be set up externally.
