# M5: First demo

Goal: the maintainer records a real demo for the teams, and the tool stays out of the way.

Needs: M4 done. Ask first what the demo shows, how long the video is, and what the audience must be able to do afterwards. The audience is mostly .NET developers on Windows.

## Work

1. Write the demo as a short script: what the viewer sees, the commands in order, and the points where something can go wrong. Test each command in a fresh runtime.
2. Decide how the files of the demo get into the clean Windows: `git clone` in the video, a download, or a small read-only ISO made on the host. Take the way that the audience would use at home. Build something only if the first two do not work.
3. Rehearse twice from `win11 start`, with OBS. After each run, `win11 reset`. Note what the second run still needed by hand.
4. After the recording, go through one update of the base: `base update`, Windows updates, check, seal, first start, way back to the old generation. Correct the guide.
5. Collect what annoyed the maintainer. Propose at most three changes, each with its cost.

## Done

- The recording exists, and somebody watched it on a Windows machine.
- Two rehearsals in a row showed the same start state.
- An update of the base and the way back were done once for real.
- The README describes the daily use in less than one page.
