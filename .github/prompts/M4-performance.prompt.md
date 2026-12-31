# M4: Performance and recording

Goal: Windows feels fast, a ten-minute recording is smooth, and each setting that stays has a number next to it.

Needs: M3 done. Read the skill `measure` first.

## Work

1. Measure the current state against the targets in `docs/design.md`, before you change anything. If the targets are met, propose to stop after step 3.
2. Write `docs/recording.md`: the profile of OBS (capture of the window, 1080p30, hardware encoding from inside the Flatpak, audio of the guest and microphone), and the steps before a recording.
3. Compare the display: `virt-viewer` with SPICE against FreeRDP. Same test, same base. Prepare ADR-0005 with the result.
4. Then follow the order of candidates in the skill, one series each: vCPUs 4 and 6, memory 8 and 6 GiB, `cache` and `io`, and a store with `+C`. Stop a line as soon as it shows no gain.
5. If neither display path is good enough, stop. Write down what is possible with the Intel graphics of this notebook, with its risks for the host, as a new decision. Do not try it.

The maintainer runs the series. Give commands that write their results into one file.

## Done

- `docs/measurements.md` has conditions, medians and ranges for each series.
- The targets in the design are met, or replaced by a number that the maintainer accepted.
- No setting is in the template without a reason or a measurement.
