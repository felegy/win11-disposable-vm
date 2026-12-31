# M2: Lifecycle

Goal: `bin/win11` manages base and runtime safely, proved with a guest without Windows.

Needs: M1 done, ADR-0001 to 0004 and ADR-0006 accepted. Read the skills `vm-state` and `domain-xml` first.

## Work

Work in this order, with a commit and a stop for review after each step:

1. `tests/run.sh` with its own store in a temporary directory on Btrfs, and the first failing tests. A test must never see the real store: the script refuses to run if the store is below `~/.local/share/win11`.
2. The store: paths, lock, reading the state, `status` and `doctor`.
3. `base install`, `seal`, `discard`, `list`, `remove` and `update`. `install` creates UUID and MAC address, writes `base.env` and starts the VM with the two ISO files.
4. `start`, `view`, `stop`, `reset`, `destroy`.
5. `vm/domain.xml.in` from the sketch. Delete the sketch, and point the skills to the template.

Check free memory and free space before `start`. Print what is there and what is needed.

## Tests that must exist

- The checksums of the base are the same after 20 cycles of start, power off and reset.
- `start` on a stopped runtime goes on with it. A second `start` on a running one changes nothing.
- `reset` with a running VM refuses with exit code 3. Without a terminal and without `--yes` it refuses too.
- A kill between two steps of `start`, `seal` and `reset` leaves a state that `status` names and that a command can repair.
- A missing `nvram.fd` or `tpm/`, a link instead of `run`, and a store outside of Btrfs are refused.
- A clone is a real clone: `btrfs filesystem du` shows shared bytes.

## Done

- `run-checks` is green on the notebook with KVM, and nothing was skipped.
- A reviewer with a fresh context found no way to change or lose a base with a normal command.
- `reset` followed by a new clone takes less than 2 seconds.
