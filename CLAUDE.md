# Disposable Windows 11 demo VM

A small tool for one notebook. It starts a clean Windows 11 VM for a recorded demo and throws the VM away afterwards. The maintainer installs Windows by hand, once. After that, every demo starts from a copy of that base.

Read [the design](docs/design.md) first, then the brief of the milestone in [`.github/prompts/`](.github/prompts). The checked facts are in [verified facts](docs/verified-facts.md). Use them instead of your memory. The original brief is `WIN11-DISPOSABLE-DEMO-PLANNING.prompt.md`. An accepted ADR in `docs/ADR/` wins over the design, and the design wins over the original brief.

The project has two goals, in this order: Windows feels fast, and every demo starts from a known clean state. If a change serves neither, leave it out.

## Never

- Do not write code for a milestone whose decisions are not accepted. M0 collects them.
- Do not build an unattended Windows installation or a Packer pipeline. This decision is closed.
- Do not touch a real base or a real runtime in `~/.local/share/win11`. Tests use a store in a temporary directory and a guest without Windows (`vm-state` skill).
- Do not run `win11`, `virsh` or `btrfs` against the real store, and do not use `sudo`. Give the maintainer the exact command and the output to expect. Commands that only read are fine.
- Do not change the host from here. Packages, services and files in `/etc` belong to the repository `laptop-custom-ubuntu-26`. Prepare the change as text for that repository.
- Do not connect to `qemu:///system`.
- Do not put a product key, a password, an ISO, a disk image, NVRAM or TPM state into the repository. It is public.
- Do not weaken a guard, a test or an acceptance criterion to get to green. Say what fails, and stop.
- Do not push, open a pull request or accept an ADR, unless the user asked for it.

## Always

- Work on one milestone at a time. Show the plan first and wait for the go-ahead.
- Treat disk, NVRAM, TPM state and VM identity as one set. Copy, seal and discard them together.
- Fail closed. If the state on the disk is not one that the design names, refuse, say what you found, and change nothing.
- Change one performance setting at a time, and keep it only if a measurement shows a gain (`measure` skill).
- Name what you did not verify. Do not write down a number that nobody measured.
- A new decision becomes an ADR before it becomes code (`adr` skill).
- Commit as `felegy <felegy@gmail.com>`, with a message such as `~ FIX Refuse a start without a base`. Read the `git` skill before the first commit of a session.

## Code

- The tool is one Bash script, `bin/win11`, with one domain template and one configuration file. Before you add a second script or a dependency, ask.
- Start scripts with `set -euo pipefail`. Quote every variable. `shellcheck -S style` must be silent.
- Every path that gets deleted is built in one function, which refuses anything that rule 1 for deletion in the `vm-state` skill does not name.
- Messages say what happened, what stayed unchanged, and what the user can do next.
- Write code and documents in English, with short sentences. For documents, use the `simple-english` skill if it is available. Talk to the user in the language of the user.

## Skills

| Skill | For |
|---|---|
| `milestone` | working through a brief. Started by the user, for example `/milestone M0` |
| `vm-state` | code that creates, seals, copies or deletes disk, NVRAM and TPM state |
| `domain-xml` | the libvirt domain: devices, firmware, CPU, display, network |
| `measure` | every claim about speed, memory or smooth video |
| `run-checks` | before a commit |
| `adr` | writing or changing a decision |
| `git` | commits, branches, push and pull requests |
