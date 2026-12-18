# FriendlyWrt x86-64 for Proxmox VE

This fork builds FriendlyWrt for x86-64 virtual machines, with a UEFI bootable disk image and VirtIO support.

## Build

The GitHub Actions workflow `.github/workflows/build-x86_64.yml` builds the FriendlyWrt `master-v25.12` source tree.

- Run manually: **Actions → Build FriendlyWrt x86-64 (Proxmox) → Run workflow**.
- A push changing `config/x86_64.config` or the workflow also starts a build.
- Successful builds publish a GitHub Release and a 30-day Actions artifact.

## Image target

- Architecture: x86-64 (generic)
- Hypervisor: Proxmox VE / KVM
- Boot: UEFI (OVMF); BIOS image is also enabled in the build configuration
- Disk image: GPT, ext4 root filesystem
- Network: VirtIO plus common Intel and Realtek NIC drivers
- Management: LuCI web interface with Russian language support
- Default image filename: `FriendlyWrt-x86-64-Proxmox-UEFI.img.gz`

## Important

This is an experimental x86-64 port using FriendlyWrt's upstream source tree and package feeds. The first successful compile does not by itself prove boot or network functionality in Proxmox; test it as an isolated VM before using it as a production gateway.

Do not expose the initial web interface to an untrusted network. Change default credentials and configure WAN/LAN firewall zones before deployment.

## Upstream

- [FriendlyWrt build project](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [FriendlyWrt source](https://github.com/friendlyarm/friendlywrt)
