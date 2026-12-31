---
name: vm-state
description: Rules and tested behavior for the state of the VM, that is the base generations, the runtime copy, disk, NVRAM and TPM state on Btrfs. Use before writing or reviewing anything that creates, seals, clones, resets, deletes or repairs them, and when a base or runtime looks damaged.
---

# State of the VM

The layout and the state machine are in `docs/design.md#state`. The behavior below was tested with libvirt 12.0.0 as a normal user (`docs/verified-facts.md`).

## One set

A usable VM is `disk.raw`, `nvram.fd` and `tpm/` from the same moment, plus the same UUID, MAC address and disk serial. Windows binds secrets to the TPM and its activation to the identity. A new TPM below an old disk is a different computer.

- Take the set only while no `qemu` and no `swtpm` process uses it. "Shut off" in Windows is not enough, because Fast Startup leaves a hibernated kernel on the disk. The base has it switched off.
- Clone the set with one Btrfs snapshot. Three copies can stop after the second one.
- Only one runtime exists. Two running copies would share one TPM identity and one MAC address.

## Traps in libvirt

| Action | What happens |
|---|---|
| `virsh undefine <vm> --nvram` | It also deletes the TPM state, even in a directory of our own (`<source type='dir'>`). `--keep-tpm` prevents it |
| A transient domain without `persistent_state='yes'` | libvirt deletes the TPM state when the VM powers off |
| A transient domain with it | nothing is deleted, and no definition stays behind. This is what we use |
| `virsh undefine` on a base in a read-only subvolume | reports success, but the files stay |
| Start with a path in a read-only subvolume | fails before the guest runs |

So the tool uses `virsh create` only. It never calls `define` or `undefine`.

## Traps on Btrfs

- A snapshot of the parent does not contain a nested subvolume, only an empty directory.
- `cp --reflink=always` from a normal file into a `chattr +C` directory fails with "Invalid argument". Between two `+C` files it works.
- A copy of a read-only file is read-only. A writable snapshot keeps the modes, so the files in a base stay `0600`, and only the subvolume is read-only.
- The owner can create a snapshot and set `ro` without root, but `btrfs subvolume delete` usually needs root. Without root, remove the content and then use `rmdir` on the empty subvolume.
- Without `--reflink=always` or a snapshot, a copy can silently become a full copy of many gigabytes.

## Rules for deletion

1. One function builds the path. It resolves links, and it accepts only `run`, `build`, `run.deleting` and `build.deleting` directly below the store. For `base remove` alone, it also accepts `bases/<name>`, but never the generation that `current` points to.
2. Before it deletes, it makes sure that the VM is off, that no process has the disk open, and that the subvolume is not read-only. Only `base remove` may delete a read-only subvolume, because every generation is one.
3. A command that destroys work asks, or needs `--yes`. Without a terminal and without `--yes`, it refuses.
4. No normal command deletes a base. Removing an old generation is its own command, needs the name of the generation, and refuses the current one.
5. Rename first, then delete: `run` becomes `run.deleting`, and `build` becomes `build.deleting`. An interrupted deletion is then visible. `win11 reset` finishes it, and `start` refuses until then.
6. One lock (`flock`) covers each command that changes state.

## Tests

Use a guest without Windows: a sparse disk with some random data, OVMF, `swtpm`, no network. The firmware changes NVRAM and TPM state at the first start, and that is enough to see whether the base stays the same. Without `/dev/kvm`, use `type='qemu'`, `<cpu mode='maximum'/>` and no `<hyperv>` block.

Each change to state code needs a test for: the checksums of the base before and after, a second `start`, `reset` while the VM runs, a kill between two steps, a missing file in the set, and a path or link that leaves the store.
