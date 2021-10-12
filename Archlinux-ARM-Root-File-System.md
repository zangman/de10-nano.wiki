## Summary

Here we'll walk through the steps to creating an Archlinux ARM root filesystem. I built this in Manjaro linux which is an Archlinux variant. If you use Debian or some other distro to build this, the steps might be a bit different.

## Initial setup

One of the main differences with creating the Archlinux ARM rootfs is we need to create the SD Card image first, mount it and then create our rootfs. I'm not entirely sure why this is required, but I suspect the reason is to take care of the various mount points correctly i.e. `/proc`, `/dev` etc.

In any case, to get started, we'll need to go through all the steps listed [here](https://github.com/zangman/de10-nano/wiki/Building-the-SD-Card-image) all the way up to copying the [kernel and device tree](https://github.com/zangman/de10-nano/wiki/Building-the-SD-Card-image#kernel-and-device-tree-partition-1) and jump back here for the rootfs.

## 