---
name: measure
description: Measure the speed of the Windows guest, the memory of the host or the smoothness of a recording, and decide about a tuning change. Use before keeping any performance setting, when comparing display or disk options, and when somebody says that Windows feels slow or a video stutters.
---

# Measure

The maintainer runs the measurements on the notebook. You prepare the commands, read the numbers and write them down.

## Conditions

Write them next to each result: date, commit, base generation, versions of kernel, QEMU, libvirt and virtio-win, power supply, power profile, screen resolution and scale. The notebook has a 15 W class CPU that slows down when it is warm. So connect the power supply, use the same power profile, close other programs, and let the machine rest for some minutes before a series.

## How

1. Say what should get better, and by how much it must improve to be worth a line of configuration. Below 5 % it is not worth it.
2. Start each run from a fresh runtime (`win11 reset`). Wait until Windows is idle, because the first minutes after a start belong to background work.
3. Measure A five times, then B five times, then A twice again. If the last A differs from the first A, the machine changed, and the series is void.
4. Use the median, and show the lowest and highest value.
5. Change one thing per series.
6. Write the result into `docs/measurements.md`, also when it shows no gain. That keeps the next person from trying it again.

## What

| Question | Measurement |
|---|---|
| Does the VM start fast enough? | seconds from `win11 start` to the first answer of the guest agent, and to a desktop that can be used, with a stopwatch |
| Is the desktop responsive? | seconds until Windows Terminal and the browser are open, first and second start |
| Is the disk fast enough? | DiskSpd in the guest: 4 KiB random read and write at queue depth 1 and 32, and a 1 MiB sequential read |
| Does the host have headroom? | lowest `MemAvailable`, swap in use and `/proc/pressure/{cpu,memory}` during a recording |
| Is the video smooth? | the statistics window of OBS: frames missed by rendering, frames skipped by encoding, dropped frames |
| Does the disk grow? | `btrfs filesystem du` on `run/disk.raw`, exclusive bytes after a demo |

## The recording test

Ten minutes, 1080p, 30 frames per second, hardware encoding. Do the same things each time: scroll a long output in Windows Terminal, type, open and move windows, scroll a web page, and play a short video for ten seconds. OBS captures the window of the viewer, not the whole screen.

Then watch the file on a Windows machine at full size. The numbers can be green while small text is blurred, and the audience reads small text.

## Order of candidates

First the things that cost nothing: `vmx` hidden, window effects and transparency off in the guest, background apps off. Then the number of vCPUs, 1080p without scaling, and the display path. Then the disk: `cache`, `io`, and a `+C` store, which gives up checksums and compression. CPU pinning and huge pages come last, and only with a reason, because OBS and the VM share four cores and 15 GiB.
