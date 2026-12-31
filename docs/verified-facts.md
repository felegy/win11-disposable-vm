# Verified facts

Date: 2026-12-31. Add the date to each later entry. "Tested" means Ubuntu 26.04 packages from `resolute-updates` in a chroot, as a normal user, without KVM, Windows or systemd. Nothing was tested on the notebook.

## Tested

| Fact | How |
|---|---|
| libvirt 12.0.0 in the session starts a q35 guest with OVMF, Secure Boot keys and `swtpm`, with NVRAM and TPM state at a path of our own | `virsh create`, reduced version of the sketch |
| `virsh undefine --nvram` deletes the TPM state too, also at an own path. `--keep-tpm` keeps it | files listed before and after |
| A transient domain loses its TPM state at power-off, unless `persistent_state='yes'` is set | same |
| `virsh undefine` cannot delete files in a read-only subvolume, but reports success. A start from there fails | same |
| The owner can create a snapshot, set it read-only and remove an empty subvolume without root | Btrfs on a loop device, kernel 6.18 |
| A writable snapshot of a base took 8 ms. The guest changed NVRAM and TPM state of the copy only | checksums of both |
| `cp --reflink=always` fails from a normal file to a `+C` file, and works between two `+C` files | same |
| `ovmf` 2025.11 enrolls the Microsoft certificates of 2011 and 2023 | `virt-fw-vars --print` on `OVMF_VARS_4M.ms.fd` |
| `udev` tags `/dev/kvm` with `uaccess`, so the user at the screen needs no `kvm` group | rule in `70-uaccess.rules` |
| The packages enable `libvirtd`, `virtlogd`, `libvirt-guests`, `qemu-kvm` and `machines.target` for the system | links in `/etc/systemd/system` |
| The kernel shows the QEMU process as `qemu-system-x86`, cut to 15 characters. `earlyoom` compares this name | `/proc/<pid>/comm` |
| `passt` in `resolute-updates` has the flag `attach_disconnected` in its AppArmor profile | content of the package |

Package set of the test, without recommended packages: `qemu-system-x86 qemu-system-modules-spice qemu-utils ovmf-generic swtpm swtpm-tools libvirt-daemon libvirt-daemon-driver-qemu libvirt-clients passt virt-viewer`. Versions: QEMU 10.2.1, libvirt 12.0.0, swtpm 0.10.1, virt-viewer 11.0.

## Read in the host repository

| Fact | Where |
|---|---|
| A snapshot of `@` before `apt`, the newest five are kept | `workstation-snapshot` |
| A reinstall replaces `@`, keeps `@home`, and refuses nested subvolumes in `@` | `scripts/install.sh` |
| Automatic updates come from `-security` only | `52workstation-unattended` |
| `earlyoom` acts at 5 % free memory and 10 % free swap. QEMU is in neither of its name lists | `/etc/default/earlyoom` |
| zram is half of the memory, about 7.5 GiB. The brief reports about 15 GiB, so the notebook differs from the repository | `zram-generator.conf` |

## Looked up

| Fact | Source |
|---|---|
| Since October 2026, Windows updates enable memory integrity on eligible devices, and VBS with it | [Windows IT Pro Blog](https://techcommunity.microsoft.com/blog/windows-itpro-blog/expanding-memory-integrity-protection-across-windows-devices/4551984) |
| VBS in a KVM guest needs `vmx`. Users report clear slowdowns | [Proxmox forum](https://forum.proxmox.com/threads/virtual-machine-config-windows-11-pro-memory-integrity-does-it-require-nested-virtualization.168788/page-2) |
| Btrfs turns direct writes into buffered ones if the file has checksums. The Btrfs manual says kernel 6.14, LWN says 6.15 | [Btrfs manual](https://btrfs.readthedocs.io/en/stable/Checksumming.html) |
| The AppArmor problem of `passt` in the session is LP #2165771, fixed for 26.04 in December 2026 | [package history](https://www.ubuntuupdates.org/package/core/resolute/universe/updates/passt) |
| `viogpudo` has no 3D. `viogpu3d` is alpha, and the published builds are test-signed | [fork with viogpu3d](https://github.com/milesbuckton/kvm-guest-drivers-windows) |
| virtio-win 0.1.302 is the recommended release on 2026-12-02 | [Proxmox wiki](https://pve.proxmox.com/wiki/Windows_VirtIO_Drivers) |
| With a local account, device encryption can prepare the disk but does not protect it | [Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) |
| Windows 11 Pro still offers a local account through "Domain join instead". Reports about the other ways differ by build | [sigmawire](https://sigmawire.net/oobe-bypassnro-not-working-fix) |

## Not verified

- `passt` with a guest. The test environment does not allow user namespaces.
- Everything with KVM: `host-passthrough`, the Hyper-V flags, speed.
- Windows with this domain: installation, drivers, activation after a clone, VBS really off.
- `virt-viewer` in the session with a display that listens on no address, on Wayland.
- Smooth video in OBS, and the resolution and scale of the notebook screen.
