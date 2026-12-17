# libfprint-crfpmoc-fixes

Four fixes that get the Chromebook fingerprint reader working on regular Linux
with current firmware and kernels. They apply on top of the community **crfpmoc**
driver (Chromium OS EC fingerprint, match-on-chip) from
[Xelef2000/libfprint, branch `feature/crfpmoc`](https://gitlab.freedesktop.org/Xelef2000/libfprint/-/tree/feature/crfpmoc),
which is not merged into upstream libfprint yet.

Without them, on my machine the reader either fails to open, never starts
enrolling, crashes fprintd on the first touch, or forgets every fingerprint
after a reboot. With them, enrolling, unlocking and reboots all work.

> **Credit where it's due:** I found and fixed these on my own machine, but other
> people found the same bugs first and have posted fixes for them in the
> [crfpmoc merge request, libfprint!512](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/512).
> That thread also has a larger nine-commit series that fixes more than this repo
> does. This repo is a tested Arch package for one more board (DRAGONAIR) while
> the driver is in review; my test report is in the thread too.

## Tested on

| | |
|---|---|
| Laptop | HP Chromebook x360 14c (board DRAGONAIR, i3-10110U) |
| Firmware | MrChromebox UEFI full ROM 2609.3 |
| Fingerprint chip | FPC1025 sensor, FPMCU `bloonchipper` (RO 2.0.4277, RW 2.0.30778) |
| OS | Arch Linux, kernel 7.3.9, KDE Plasma, fprintd 1.94.5, GLib 2.90 |
| Driver base | `feature/crfpmoc` at `5644259` |

Other Chromebooks with a fingerprint reader will likely hit fixes 2 to 4, since
those are not specific to this chip. Fix 1 only matters on firmware that has
dropped the old `FP_INFO` version.

## The four bugs

**1. The reader fails to open: `Failed to get max templates and templates size: command failed: INVALID_VERSION`**
The driver asks the chip for its info with `EC_CMD_FP_INFO` version 1. This
firmware only implements versions 2 and 3 (version mask `0xc`). The fix keeps
asking for v1 first, so older firmware behaves exactly as before, and falls back
to v2 when v1 is rejected, converting the answer to the layout the driver
expects. The v2 reply lists one image descriptor per capture mode (six here, 180
bytes), so it is read into a 256-byte buffer.

**2. Enrolling fails at once: `ioctl failed: Message too long`**
`EC_CMD_FP_MODE` always answers with the current mode (4 bytes), but four calls
sent it saying they expected no reply. Recent kernels reject a reply larger than
the space set aside for it. The fix gives those four calls room for the reply,
like the other `FP_MODE` calls already did.

**3. Touching the sensor does nothing (fprintd crashes)**
The function that handles "the chip has an event" was registered with the wrong
shape. GLib calls it with the stream first and the driver's data second; the
driver only took one argument, so it received the stream and treated it as its
state machine. fprintd crashed with SIGSEGV on the first finger event, and the
settings window never noticed. The fix uses the right signature (and frees a
leaked reference on the same line).

**4. Fingerprints stop working after a reboot: `command failed: UNAVAILABLE`**
Saved fingerprints are encrypted. The chip decrypts them with its own built-in
secret plus a seed and a context the driver gives it. The branch generated new
random values every time the reader opened, so nothing saved could be read back
after fprintd restarted (it exits when idle) or the machine rebooted. The fix
generates them once and keeps them in `/var/lib/fprint/.crfpmoc-keys` (root
only, mode 0600). That folder is the only place fprintd's systemd unit is
allowed to write.

Each fix is its own patch with a full explanation, in the order above. Each one
builds with no warnings, and the driver's own test passes after every patch.

## Install (Arch Linux)

```sh
git clone https://github.com/KozyBlake/libfprint-crfpmoc-fixes
cd libfprint-crfpmoc-fixes
makepkg -si
sudo pacman -S --needed fprintd
```

This replaces `libfprint` or `libfprint-crfpmoc-git` if you have them.

Then:

1. If you had fingerprints enrolled with an earlier build, delete them:
   `sudo fprintd-delete $USER`
2. **Reboot.** The chip accepts a seed only once per power-on, so the saved one
   takes effect after the next boot.
3. Enroll your fingerprint (in KDE: System Settings > Users > Configure
   Fingerprints).
4. Reboot once more and unlock with your finger to confirm it stuck.

The chip holds 5 fingerprints at most.

On other distros, apply the four patches in order to the branch at
`56442591a5c302a906289f30988fb50fc3d82ed6` and build libfprint as usual.

## Security notes

- Saved fingerprints can only be decrypted
  by this physical chip, because its own secret never leaves it.
- The seed and context file is weaker than ChromeOS, which derives the seed from
  the TPM. Reading it needs root access, and it is useless without the same
  physical Chromebook.
- If you delete `/var/lib/fprint/.crfpmoc-keys`, enroll your fingers again after
  the next reboot.

## Status

The crfpmoc driver is still in review upstream, and fixes for these bugs are
being collected in [libfprint!512](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/512).
Once they land there, use the AUR package or upstream libfprint instead of this
repo.

## How this was made

I tracked these down with help from an AI assistant (Claude), testing every
step on the hardware above. Each patch is small, explained in its commit
message, and checked against the GLib and ChromeOS EC documentation.

## License

The patches modify libfprint and are under the same license,
LGPL-2.1-or-later.
