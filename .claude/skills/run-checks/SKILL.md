---
name: run-checks
description: Check the scripts, the domain template and the documents of this repository. Use before every commit, and after a change to bin/, vm/, tests/, eng/ or a sketch of the domain XML.
---

# Run the checks

From the root of the repository:

```bash
shellcheck -S style eng/git-hooks/*                  # from M2 on also bin/win11 and tests/*.sh
jq empty .claude/settings.json
f=$(mktemp); sed -e 's#@STORE@#/tmp/store#g' -e 's#@UUID@#6f1c2a34-0000-4000-8000-000000000001#' -e 's#@MAC@#52:54:00:12:34:56#' \
  .claude/skills/domain-xml/sketch.xml > "$f" && virt-xml-validate "$f" domain   # from M2 on: vm/domain.xml.in
tests/run.sh                                         # exists from M2 on
```

If `virt-xml-validate` is not installed but Docker is available, validate the same copy in a throwaway container. Run this in the same shell, because it reads `$f`:

```bash
docker run --rm -i ubuntu:26.04 sh -ec 'cat > /tmp/domain.xml
  { apt-get update && apt-get install -y --no-install-recommends libvirt-clients; } > /tmp/apt.log 2>&1 || { cat /tmp/apt.log; exit 1; }
  dpkg-query -W libvirt-clients; virt-xml-validate /tmp/domain.xml domain' < "$f"
```

The container needs the internet, mounts nothing from the host and starts no libvirt service. It prints the version of `libvirt-clients`. Put that version into the report.

| Changed | Run |
|---|---|
| Only Markdown | Links and anchors of the changed pages |
| Shell scripts | `shellcheck` and `tests/run.sh` |
| Domain template or sketch | `virt-xml-validate` on the version with filled placeholders, then `tests/run.sh` |

- The schema wants a real UUID, MAC address and path, so the command validates a copy with example values.
- The validation is only as good as the installed libvirt. The target is the version in Ubuntu 26.04 (`docs/verified-facts.md`).
- `tests/run.sh` creates its own store on a Btrfs file system and starts a guest without Windows. If it reports that it skipped a part, repeat that in your answer.
- A missing tool is not a pass. Name it. The container above counts as `virt-xml-validate`. `shellcheck` and `jq` come from Homebrew on the notebook, `virt-xml-validate` comes with `libvirt-clients`.

Report what ran, what failed and what was skipped.
