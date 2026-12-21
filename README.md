# HXWRT

HXWRT is an ImmortalWrt-based x86_64 Generic firmware project. It follows the latest stable OpenWrt release series while retaining ImmortalWrt as the build source.

## Build policy

- Base source: `immortalwrt/immortalwrt`, branch `openwrt-25.12`.
- Version tracking: latest non-prerelease release published by `openwrt/openwrt`.
- Target: `x86/64`, Generic; intended for Proxmox VE (PVE) virtual machines.
- Default packages: PassWall (not PassWall2), PassWall Simplified Chinese translation, LuCI Simplified Chinese, Argon theme, TTYD Web SSH and required dependencies.
- Release artifacts: version-prefixed firmware images, matching QCOW2 copies of combined disk images, and SHA256 checksums.

The HXWRT release version tracks the OpenWrt stable release identifier. The release notes also record the exact ImmortalWrt branch and source commit used for the build; the version label does not imply that ImmortalWrt and upstream OpenWrt have identical source trees.

## Automated builds

GitHub Actions checks for a new stable OpenWrt release daily and can also be started manually. A release is published only after the build, image validation, QCOW2 conversion and checksum generation succeed.

Workflow: **Actions → HXWRT Build → Run workflow**.

## PVE installation

Use the `*-ext4-combined.qcow2` image for a writable virtual disk, or the matching squashfs QCOW2 image if provided. Create a VM with an x86-64 CPU, attach the disk, and select SeaBIOS or OVMF according to the image/bootloader compatibility noted in the release. Start with a suitable disk size and VirtIO network/storage devices. Back up the VM before replacing an existing router disk.

## Important

- This project builds from ImmortalWrt, not directly from OpenWrt.
- PassWall is sourced from its upstream package feeds. Third-party feeds can change independently; feed update, package installation and compilation errors fail the workflow rather than being silently ignored.
- Review release notes and checksums before deployment.
