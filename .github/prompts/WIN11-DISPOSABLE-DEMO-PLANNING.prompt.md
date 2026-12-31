# Planning Prompt: Disposable Windows 11 Demo VM on Custom Ubuntu

You are Claude Opus acting as a senior Linux virtualization architect and pragmatic systems engineer. Collaborate with me on **architecture and detailed design only**. Do not implement, install packages, change host settings, or generate a full working repository until I explicitly approve the design.

## 1. My context and objective

I am a DevOps engineer with a software development background, currently leading a 20+ person development and platform department with three teams: Platform, Core, and Frontend. Most of the .NET developers I present to use Windows. My personal notebook runs a highly customized, minimal Ubuntu 26.04 environment maintained with a reproducibility-first approach:

https://github.com/felegy/laptop-custom-ubuntu-26

I need to occasionally demonstrate tasks in Windows 11 and record videos for my teams. Typical demos start from an almost pristine Windows installation, with Windows Terminal and minimal preferences configured. I usually use a browser rather than installing VS Code when possible. This is **not** a daily Windows workstation or a general-purpose VM lab.

My two highest-priority requirements, in order:
1. **Performance:** make Windows as responsive as practical on this notebook. I am willing to configure low-level details manually if that improves the result meaningfully.
2. **Disposability and reproducibility:** each demo starts from a known clean state; changes can be discarded quickly; configuration is declarative, version-controlled, and easy to reconstruct.

Prefer a small, understandable system with minimal host intrusion. Do not add complexity merely for theoretical extensibility.

## 2. Explicit decisions already made

Treat these as agreed starting points. Challenge one only if there is a concrete technical reason, and explain the trade-off before proposing a change.

- **Virtualization:** Linux KVM/QEMU with libvirt for VM lifecycle management.
- **Guest:** Windows 11, installed **manually once**. **No unattended Windows installation and no Packer image-build pipeline.** Do not reopen this decision without a strong reason.
- **Base state:** one manually prepared, clean Windows 11 installation with VirtIO drivers as appropriate, QEMU guest agent if beneficial, Windows Terminal, and minimal configuration. Avoid unnecessary applications and services.
- **Disposable runtime:** preserve an immutable base disk and create a fresh runtime disk per demo. Initial preferred approach: **sparse RAW disk on Btrfs, cloned using reflink** (`cp --reflink=always`). No QCOW2 backing chain by default. Validate this design and benchmark against alternatives if justified.
- **Storage behavior:** keep Btrfs CoW enabled for reflink semantics. Do not casually apply `chattr +C` to the image directory. Investigate fragmentation, compression, sparse allocation, snapshot interaction, and crash safety.
- **Firmware/security:** OVMF UEFI with Windows 11-compatible Secure Boot configuration and emulated TPM 2.0 (`swtpm`). The runtime's UEFI NVRAM and TPM state must be disposable **and consistent with the base disk**. Never assume cloning only the disk is sufficient.
- **Networking:** isolated/default libvirt NAT unless a demo has a documented need for something else. Avoid bridged networking by default.
- **Video capture:** OBS Studio on the Linux host, capturing the VM display; no Windows-side recording requirement.
- **Control surface:** a small declarative configuration plus CLI for `start`, `stop`, `reset`, and `destroy`. Base creation/finalization is a separate, deliberate workflow. Do not modify the base implicitly.
- **Workflow:** design and review first, implementation only after approval.

## 3. Actual notebook constraints

- CPU: Intel Core i7-8665U @ 1.90 GHz, 4 physical cores / 8 logical CPUs; VT-x available.
- RAM: approximately 16 GB marketed / 15 GiB reported by Linux.
- Storage: approximately 477 GB NVMe; LUKS mapper `/dev/mapper/cryptroot`; Btrfs root subvolume `@`.
- Btrfs mount options observed: `rw,noatime,compress=zstd:1,ssd,discard=async,space_cache=v2,...`.
- Storage usage observed: 473.92 GiB device size; 250.78 GiB used; about 222.43 GiB estimated free; 218.91 GiB unallocated; metadata DUP. The high utilization of allocated data/metadata chunks does **not** itself imply a full filesystem. Do not recommend a balance without evidence.
- zram swap: approximately 15 GiB.
- A heavy development session with two active devcontainers and multiple Claude agents showed only about 5.2 GiB `MemAvailable`; **this is not the intended VM workload**.
- A near-idle GNOME screenshot showed about 13.8 GB free, 658 MB used and negligible swap. During demos I will run a minimal desktop plus the Windows VM and OBS, not heavy devcontainers.
- **Initial VM sizing to validate:** 4 vCPU, 8 GiB RAM, 80 GiB sparse RAW disk. Use `host-passthrough` CPU if compatible; evaluate actual performance and leave headroom for the host/OBS. Do not treat these values as proven optimal.
- The exact host GPU and Windows virtual display-driver behavior have **not yet been verified**. Do not assume Windows VirtIO GPU acceleration works as expected. Investigate supported display/video combinations and prioritize smooth 1080p desktop recording without GPU passthrough unless tests prove it necessary.

## 4. Proposed lifecycle and invariants

Design the system around two separate phases:

### A. One-time manual base preparation
1. Prepare a KVM/libvirt VM with Windows 11-compatible UEFI, Secure Boot and TPM configuration.
2. Manually install Windows 11 and necessary guest drivers.
3. Install Windows Terminal and apply minimal preferences.
4. Shut down cleanly; finalize a **coherent base checkpoint** comprising disk, firmware NVRAM, TPM state, and any other relevant persistent VM state.
5. Make base artifacts effectively immutable and protect them from accidental writes.

### B. Repeatable demo execution
1. Verify prerequisites and that the base is valid.
2. Clone the base disk with Btrfs reflink; instantiate consistent per-demo NVRAM/TPM state and VM configuration.
3. Start the Windows guest and open a usable graphical console.
4. Record the demo from the Linux host with OBS.
5. Shut down gracefully; only after confirming the VM is stopped, discard its runtime artifacts.
6. Recreate a clean runtime rapidly for the next demo without reinstalling Windows.

Suggested commands and semantics (names are provisional):
- `win11 start`: create a fresh runtime if absent, then start; never silently overwrite an existing active runtime.
- `win11 stop`: graceful shutdown with timeout and clear error handling; no forced destruction by default.
- `win11 reset`: destructive reset of **runtime only**, with explicit confirmation or deliberate flag; refuse while the VM is running unless a safe shutdown procedure succeeds.
- `win11 destroy`: remove runtime VM definition/state/disk only; never delete the base.
- `win11 status`: report VM, resource and base/runtime status.
- Base capture/update should require a distinct, explicit operation with a rollback/backup strategy.

Propose a clean directory layout, configuration schema, libvirt domain-definition strategy, and ownership/permissions model. Decide whether a system libvirt connection (`qemu:///system`) or user session is better for this use case, with concrete reasons.

## 5. Questions that require careful design, not assumptions

1. **TPM and OVMF cloning:** Determine the safe and supported procedure for capturing/restoring `swtpm` state and OVMF variable storage managed by libvirt. Address ownership, libvirt paths, Windows TPM-bound secrets, Secure Boot keys, VM identity, and BitLocker/device encryption. Do not assume simply copying arbitrary live directories is safe. If necessary, propose an alternative to copying TPM state that still meets the clean-start requirement.
2. **RAW + Btrfs reflink:** Verify sparse file behavior, CoW and compression trade-offs, impact of host snapshots, write amplification, fragmentation, reflink semantics and base integrity. Compare briefly with QCOW2 overlays and Btrfs snapshots, then recommend one approach for this actual machine.
3. **Windows 11 graphics:** Investigate current Windows guest driver support and realistic display options (e.g., standard VGA/QXL/virtio display where supported, SPICE/VNC/other viewers). Distinguish virtual display responsiveness from real 3D acceleration. Define a practical 1080p OBS test.
4. **Performance:** Consider CPU topology, host-passthrough, VirtIO storage/network, disk I/O modes, cache settings, memory backing and scheduling. Avoid cargo-cult tuning; specify how to measure each material change. Consider 8 GiB guest RAM plus OBS on a 15 GiB host.
5. **Host integration and minimalism:** Required Ubuntu packages/services, libvirt daemon/socket activation, NAT, polkit/groups, and how to keep host changes declarative and auditable in my custom Ubuntu repository. Avoid unneeded permanent services and kernel modules.
6. **Security and reliability:** VM isolation, least privilege, ISO provenance, Windows licensing/activation, Windows Update and drift of the base, offline vs online demo networking, safe shutdown, power-loss recovery, and protections against deleting or modifying the base.
7. **Operational ergonomics:** Minimal command interface, idempotence, explicit destructive actions, diagnostics, logging, base versioning, and recovery from interrupted creation/deletion.
8. **Capacity:** 80 GiB virtual disk vs physical consumption, free-space safety margin, Btrfs metadata headroom, and realistic storage growth across demos.

## 6. How I want you to collaborate

Do **not** jump to installation commands or a finished implementation. Start with an architecture review and identify any contradictions or risky assumptions in the agreed design. Distinguish:
- **Chosen decisions** that should remain fixed;
- **Provisional defaults** that require validation;
- **Open technical decisions** that must be resolved before implementation.

For each consequential choice, provide a recommendation, alternatives, rationale, operational impact and a simple validation test. Use authoritative, up-to-date technical documentation when verifying version-specific libvirt/QEMU/OVMF/swtpm/Windows behavior; cite sources and flag uncertainty instead of inventing details.

Deliver your planning output in this order:
1. Concise executive recommendation and top 5 technical risks.
2. Proposed architecture and VM lifecycle, including disk/NVRAM/TPM state boundaries.
3. Decision matrix: fixed / provisional / open.
4. Detailed trade-off analysis of storage, firmware/TPM, display, and libvirt connection mode.
5. Proposed repository structure and CLI contract (design only).
6. Performance and acceptance-test plan with measurable success criteria.
7. Numbered draft ADR list, including the decisions that need explicit approval.
8. A short list of **only genuinely blocking questions** for me.

Stop after the design proposal and wait for my feedback. Do not generate implementation scripts, install packages, alter the host, or assume access to my notebook.
