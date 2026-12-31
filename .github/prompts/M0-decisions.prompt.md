# M0: Decisions

Goal: every decision that the first code depends on is written down and accepted. There is no code in this milestone.

Read `docs/design.md`, `docs/verified-facts.md` and the original brief `WIN11-DISPOSABLE-DEMO-PLANNING.prompt.md`. The design already answers the brief, so do not write it again. Your job is to challenge it, close the gaps and record the result.

## Work

1. Look for contradictions between the brief, the design, the facts and the current content of `laptop-custom-ubuntu-26`. Check again the facts that age: package versions, the `passt` fix, virtio-win, memory integrity, Windows versions. Report only what changed.
2. Name the strongest argument against each of the four differences from the brief. If one of them convinces you, propose the way back.
3. Ask the three blocking questions of the design, one at a time, each with a recommendation and what the answer changes.
4. Ask the maintainer to run these commands on the notebook, which only read, and compare the output with the design:

   ```bash
   uname -r; swapon --show; free -h; df -h /home
   findmnt -no SOURCE,OPTIONS /home
   getfacl /dev/kvm; cat /sys/module/kvm_intel/parameters/nested
   lspci -nnk -s 02.0; apt-cache policy passt
   ```

5. Decide whether `reset` and `destroy` stay two commands.
6. Write ADR-0001 to ADR-0008 as Proposed (`adr` skill), with `docs/ADR/README.md` as the index. Go through them with the maintainer. Change the status only after a clear yes to that ADR.

## Done

- ADR-0001 to 0004 and 0006 to 0008 are Accepted. ADR-0005 can stay Proposed until M4.
- The design has no open question that M1 or M2 needs.
- `docs/verified-facts.md` contains the output of the notebook, without serial numbers or names.
