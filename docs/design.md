# Design

Status: proposal, 2026-12-31. The maintainer has not accepted a decision yet. M0 turns this page into ADRs.

## Summary

Windows 11 runs in QEMU/KVM, started by libvirt in the session of the user. The base is a read-only Btrfs subvolume with disk, NVRAM and TPM state. `win11 start` takes a writable snapshot of it and boots the snapshot. `win11 reset` throws the snapshot away. libvirt stores no definition, so the files are the whole truth.

The five biggest risks:

1. Windows draws without 3D acceleration, and four cores must do that, run the demo and feed OBS. Smooth 1080p is likely for a terminal and a browser, but nobody has measured it.
2. Memory is tight: 8 GiB for the guest on a host with 15 GiB. `earlyoom` may choose QEMU, because it is the biggest process.
3. Security features in Windows that need nested virtualization make a VM slow, and updates switch them on (see [CPU](#cpu)).
4. The base ages. An old base downloads updates in the middle of a recording.
5. A careless `virsh undefine` deletes TPM state. The design makes that harmless for the base.

## Differences from the original brief

The brief asks for a concrete reason before a decision changes. These four need an explicit yes.

| Brief | Proposal | Reason |
|---|---|---|
| libvirt NAT network | user-mode network with `passt` | It fits the session mode. There is no bridge, no `dnsmasq`, no firewall rule and no service. The guest still sits behind NAT, and nobody can connect to it |
| `cp --reflink=always` per file | one snapshot of a subvolume | The blocks are shared in the same way, but disk, NVRAM and TPM state are copied in one step that cannot stop halfway |
| `cache` and direct I/O open | plan with buffered writes | On this kernel, Btrfs turns direct writes to files with checksums into buffered ones |
| keep copy-on-write, avoid `chattr +C` | keep it, but measure `+C` once | Clones also work between `+C` files. It costs checksums and compression, so it needs a clear gain |

## State

```text
~/.local/share/win11/            the store, a Btrfs subvolume on @home
├── bases/2027-01-10/            read-only subvolume, one per generation
│   ├── disk.raw                 sparse, 80 GiB virtual
│   ├── nvram.fd
│   ├── tpm/
│   └── base.env                 UUID, MAC address, versions, date
├── current -> bases/2027-01-10
├── build/                       writable subvolume, only during base work
├── run/                         writable snapshot of the current base
└── iso/                         Windows and virtio-win, with checksums
```

The place matters on this host. `/var/lib/libvirt/images` is inside `@`. The image takes a snapshot of `@` before `apt` runs and keeps five, and each one would hold old blocks of a VM disk. `install.sh --reinstall` replaces `@` and refuses to run if it contains nested subvolumes. `@home` has none of these problems. Do not place the store in a folder that a sync tool watches.

| State | What exists | Allowed |
|---|---|---|
| empty | no base | `base install` |
| building | `build/` | `base install` to go on, `base seal`, `base discard` |
| ready | a base | `start`, `base update` |
| running | `run/`, VM on | `stop`, `status`, `view` |
| stopped | `run/`, VM off | `start` goes on with it, `reset`, `destroy` |
| anything else | for example `run.deleting` or `build.deleting`, or a file is missing | `status` explains it, `reset` finishes a deletion, the rest refuses |

`base seal` takes a read-only snapshot of `build/`. `base update` takes a writable snapshot of the current base as the new `build/`. The old generation stays until the maintainer removes it, so a bad update is undone by moving the link `current`.

## Commands

| Command | Effect | Refuses if |
|---|---|---|
| `win11 start [--offline]` | creates `run/` if it is absent, starts the VM, opens the viewer | there is no base, or too little free memory or disk space |
| `win11 view` | opens the viewer again | the VM is off |
| `win11 stop [--timeout S]` | asks Windows to shut down and waits. After the time limit it reports that and changes nothing | |
| `win11 reset [--yes]` | deletes `run/`. The next `start` is clean | the VM is on |
| `win11 destroy [--yes]` | like `reset`, but also after a crash: it switches the VM off without a shutdown first | |
| `win11 status` | VM, generation, age of the base, exclusive size of `run/`, free memory and space | |
| `win11 doctor` | read-only check of the host | |
| `win11 base install`, `seal`, `update`, `discard`, `list`, `remove NAME` | base work | a runtime exists, or `remove` names the current generation |

`reset` and `destroy` are close to each other. M0 decides whether one command with `--force` is enough.

Exit codes: 0 done, 1 failed, 2 wrong usage, 3 refused because of the state.

The configuration is `vm/win11.env` (memory, vCPUs, disk size, store) and `vm/domain.xml.in`. The tool is one Bash script, because the host repository is written the same way and the script only calls other programs.

```text
bin/win11
vm/domain.xml.in   vm/win11.env
tests/run.sh
docs/              design, verified facts, ADR, base installation, recording, measurements
eng/git-hooks/
.claude/  .github/prompts/
```

## Connection

| | `qemu:///session` (proposed) | `qemu:///system` |
|---|---|---|
| Rights | the user | root service, and the `libvirt` group is close to root |
| Files | belong to the user, survive a reinstall of the root | libvirt changes the owner of images, state is in `/var/lib` and `/etc` |
| Network | `passt` | bridge, `dnsmasq`, firewall rules |
| Isolation of QEMU | process of the user, without an own AppArmor profile per VM | AppArmor profile per VM |

The isolation is the real price: a guest that breaks out of QEMU has the rights of the user. That is acceptable for a guest that starts from a known base and runs trusted demos. It is not acceptable for malware tests, and this project does not offer them.

## CPU

The guest gets the real CPU model, but not `vmx`. Without it, Windows cannot switch on virtualization-based security, which is slow in a VM. This also excludes WSL 2, Hyper-V and Docker Desktop in the guest. Whether that is acceptable is the first question to the maintainer.

Start with 4 vCPUs and 8 GiB. M4 compares 4 with 6 vCPUs, and 8 GiB with 6 GiB.

## Display and recording

Start with the virtio display, SPICE over a local socket and `virt-viewer`. Fix the guest to 1920 × 1080 and show it without scaling, because scaled text is hard to read in a video. OBS captures the window.

If that is not smooth, compare it with RDP (FreeRDP on the host), which sends drawing changes instead of a screen. RDP needs Windows Pro or higher and a forwarded port on `127.0.0.1`. If both fail, the next step is a decision about the Intel graphics, not more tuning.

## Windows

- Local account, no Microsoft account, no PIN. Device encryption must be off, because encrypted free space makes the disk file grow and binds it to the TPM.
- Fast Startup is off (`powercfg /h off`), otherwise a shutdown is a hibernation.
- Drivers and guest agent come from one stable virtio-win release, noted in `base.env`.
- `start --offline` starts with the network cable out. For online demos, updates are paused in the base, and the base gets an update when it is older than the maintainer wants. A base without current security updates stays behind NAT and is not used for private accounts.
- License: each runtime has the same virtual hardware as the base, and only one runs. Whether the chosen license covers this use is a question for the maintainer, not for the tool.

## Host

These changes belong to `laptop-custom-ubuntu-26`:

- a package list `60-virtualization.list`
- the system services of libvirt disabled, because the packages enable them and the session does not need them
- `qemu-system-x86` in the `--avoid` list of `earlyoom`
- `passt` with the AppArmor fix from `resolute-updates`

OBS comes from Flatpak like the other applications.

## Targets

These are goals, not measurements. M4 replaces them with numbers.

| What | Target |
|---|---|
| `reset` and new clone | under 2 s |
| `start` to a usable desktop | under 45 s |
| Recording, 10 minutes, 1080p30 | under 1 % lost frames, readable text |
| Lowest `MemAvailable` while recording | above 1.5 GiB, no process killed |
| Base after 20 cycles | same checksums |
| Free space before `start` | at least 40 GiB |

## Decisions

| ADR | Decision | State |
|---|---|---|
| 0001 | libvirt session, `passt`, no system service | needs approval, changes the brief |
| 0002 | store on `@home`, read-only generations, snapshot instead of `cp` | needs approval, changes the brief |
| 0003 | disk, NVRAM, TPM state and identity are one set. Transient domain only | needs approval |
| 0004 | no nested virtualization in the guest | open, depends on the demos |
| 0005 | virtio display with SPICE, RDP as the second choice | provisional, M4 decides |
| 0006 | one Bash script and an XML template | needs approval |
| 0007 | edition, license, updates and age of the base | open |
| 0008 | host changes live in the host repository | needs approval |

Fixed by the brief and not reopened: KVM, QEMU and libvirt, manual installation, sparse RAW disk, OVMF with Secure Boot, `swtpm`, OBS on the host, base work separate from demos.

## Questions that block

1. Does a demo need WSL 2, Docker Desktop or Hyper-V inside Windows?
2. Which edition and license does the base get? An evaluation edition runs out, so its base must be rebuilt.
3. Is the session mode with `passt` accepted instead of the libvirt NAT network?
