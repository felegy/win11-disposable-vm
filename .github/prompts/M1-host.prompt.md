# M1: Host

Goal: the notebook can run a VM in the session of the user, and each change to the host is in `laptop-custom-ubuntu-26`.

Needs: ADR-0001 and ADR-0008 accepted.

## Work

1. Prepare a patch for `laptop-custom-ubuntu-26`. Read its `AGENT_PROMPT.md`, `yip/20-packages.yaml` and `scripts/verify-rootfs.sh` first, and follow their style:
   - `packages/60-virtualization.list` with the package set from the verified facts, and the entry in the loop that installs the lists
   - the system units of libvirt disabled. Find out which unit names the packages enable, and make sure that a package update does not enable them again
   - `qemu-system-x86` in the `--avoid` list of `earlyoom`
   - checks for all of this in `verify-rootfs.sh`
   - `com.obsproject.Studio` in `flatpaks.list`, if the maintainer wants it in the image
2. Write the same change as a short list of commands for the running notebook. `passt` must come from `resolute-updates`, so show how to see the installed version. The maintainer runs the commands.
3. Prove the session with a guest without Windows: the sketch of the domain with KVM, `host-passthrough`, the Hyper-V flags and `passt`, in a temporary directory on `@home`. The maintainer runs the commands, and you read the output.
4. Move each point from "Not verified" that is now clear.

Do not change `/etc` yourself, and do not open a pull request without a request.

## Done

- The guest without Windows starts with KVM and shows the firmware in `virt-viewer`.
- `passt` runs, and the kernel log shows no AppArmor denial for it.
- After a restart of the notebook, no process and no listening socket of the libvirt system service exists.
- The command name of the running QEMU process matches the entry for `earlyoom`: `ps -o comm= -C qemu-system-x86`.
