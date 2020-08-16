## Useful reference

There are some wiki links to help you understand the WMI protocol.

https://wiki.ubuntu.com/Kernel/Reference/WMI

https://lwn.net/Articles/391230/

## 0x01: Check out the WMI Blocks

Once you install and `VoodooWMI.kext` and `VoodooWMIHotkey.kext` with debug mode enabled (default), you will see the WMI devices are attached by the driver and all the available WMI blocks will be listed in the `WMI-Blocks` property of `VoodooWMIController`.