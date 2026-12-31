---
name: domain-xml
description: Write, change or debug the libvirt domain of the Windows 11 guest, that is firmware, TPM, CPU flags, Hyper-V enlightenments, disk, network, display and sound. Use when a device or flag changes, when Windows does not boot or feels slow, when the network is dead, or after an update of libvirt, QEMU, OVMF or virtio-win.
---

# The domain

`sketch.xml` next to this file is the starting point. It passes the schema of libvirt 12.0.0, and a reduced version boots the firmware. Nobody has started Windows with it yet. From M2 on, `vm/domain.xml.in` is the only source, and the sketch goes away.

A change needs a reason that somebody can observe. Copying a line from a tuning guide is not one.

## Fixed parts

| Part | Value | Reason |
|---|---|---|
| Connection | `qemu:///session`, `virsh create` | no root, no definition that stays behind |
| Firmware | `firmware='efi'` with `secure-boot` and `enrolled-keys` | libvirt picks the signed OVMF pair itself. Do not write a path to `/usr/share/OVMF` |
| TPM | emulator 2.0, `source type='dir'`, `persistent_state='yes'` | `vm-state` explains what happens without it |
| CPU | `host-passthrough`, `vmx` disabled | see below |
| Identity | UUID, MAC address and disk serial come from the base | a new value can cost the activation |

## Virtualization-based security

Memory integrity is on by default in a clean Windows 11, and since October 2026 updates also switch it on in existing installations. In a VM it needs nested virtualization and makes Windows slow. The sketch hides `vmx`, so the guest cannot run it.

The price is that WSL 2, Hyper-V, Windows Sandbox and Docker Desktop do not work in the guest. If a demo needs one of them, this is a new decision (`adr`) and a new measurement, not a quick switch.

To see the state in Windows: `Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard`. `VirtualizationBasedSecurityStatus` must be `0`.

## Disk

- Without `+C`, Btrfs has checksums, and since kernel 6.14 or 6.15 it turns direct writes into buffered ones. `cache='none'` then avoids the page cache for reads only. Remember this when you read numbers.
- `discard='unmap'` keeps the file sparse. It needs TRIM to work in the guest.
- Do not use `cache='unsafe'` for the base.

## Display

The driver `viogpudo` is a display driver without 3D. `viogpu3d` is alpha and test-signed, so it is no option with Secure Boot. Windows draws everything on the CPU. That is why vCPUs, resolution and window effects matter more here than the graphics device.

`virtio-gpu-gl` and `gl enable='yes'` do not help a Windows guest without a 3D driver.

## When it does not work

| Sign | Look at |
|---|---|
| Permission denied for `/dev/kvm` | `getfacl /dev/kvm`. The logged-in user gets access from `systemd-logind`, but an SSH session does not |
| passt fails, or there is no network | `journalctl -k -g apparmor`. The profile needs `attach_disconnected`. The fix is in `passt` from `resolute-updates`, and the automatic updates of the notebook install only `-security` |
| `Operation is not valid: ... already exists` | a domain with the same name or UUID runs. `virsh list --all` |
| Setup of Windows sees no disk | load `viostor` from the virtio-win ISO |
| Windows says that Secure Boot blocks a driver | the driver is not signed by Microsoft. Take the stable virtio-win release |
| The VM vanished during the recording | `journalctl -u earlyoom`. QEMU is the biggest process on the machine |

Look at the log of the domain in `~/.cache/libvirt/qemu/log/` before you change the XML.
