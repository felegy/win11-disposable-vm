# M3: Base

Goal: the first sealed base with Windows 11, and a guide that makes it repeatable by hand.

Needs: M2 done, ADR-0007 accepted. You write the guide `docs/base-install.md`. The maintainer does the installation and tells you what the screen shows.

## The guide

Write numbered steps with one action each, and what to see after it:

1. Get the Windows ISO from Microsoft and the stable virtio-win ISO. Note version, address and checksum in the guide.
2. `win11 base install`. Load the storage driver in the Windows setup. Check the driver path on the ISO.
3. Local account, without a PIN. Give the way that works for the chosen edition and build, and check it again, because Microsoft changes it. Set `PreventDeviceEncryption` before the first sign-in.
4. Drivers and guest agent, and the updates of Windows. Restart until none is left.
5. Fast Startup off, window effects reduced, notifications and suggestions off, updates paused as ADR-0007 says, 1920 × 1080, power plan without sleep. Keep the list short. Each entry has a reason. No "debloat" script from the internet.
6. Windows Terminal: font, size and colors that can be read in a video. If the maintainer wants a settings file, it lives in `guest/` in the repository.
7. The check before sealing, all in one PowerShell block: Secure Boot on, TPM ready, VBS not running, `manage-bde -status C:` shows no encryption, no pending restart, activation state, free space, `Optimize-Volume -DriveLetter C -ReTrim`.
8. Shut down, `win11 base seal`, first `start`, and the same check again in the runtime.

## Done

- A runtime starts from the sealed base to the desktop without a question, a recovery screen or a new activation.
- After changes in the runtime and a `reset`, they are gone.
- TRIM works: a large file deleted in the guest makes the disk file smaller.
- The guide contains what really happened, also the detours.
