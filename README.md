# Linux on the ThinkPad X12 Detachable Gen 1

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Setup notes, scripts, hooks and driver patches to get the Lenovo ThinkPad X12
Detachable Gen 1 fully working on Linux (tested on CachyOS with GNOME on Wayland).

Tested on: two X12 Detachable Gen 1, machine types 20UV (i5-1140G7) and 20UW
(i7-1160G7), BIOS R1GET68W, CachyOS + GNOME 51 (Wayland), kernels linux-cachyos 7.2
and linux-cachyos-lts 6.18.
Most of it is distribution-agnostic (systemd, PAM, udev, PipeWire, thinkfan).

## If you cannot turn Secure Boot off (locked BIOS)

Many of these machines ship with the BIOS Secure Boot controls greyed out: you
cannot enter Setup Mode, clear the keys, or disable Secure Boot without the
supervisor password, and on a second-hand or company unit you usually do not
have it. **You do not need it.** This guide is built to run with Secure Boot
left fully enabled and enforcing:

- The boot chain is `shim` (Microsoft-signed, trusted by the firmware db) then a
  signed Unified Kernel Image then systemd-boot. Your own key is enrolled in MOK
  through shim, so nothing in the BIOS has to change. See
  [docs/01-secure-boot.md](docs/01-secure-boot.md).
- Kernel command line and UKIs are signed automatically on every kernel update.
- Even the F11 recovery path (a CachyOS live image on the internal disk) boots
  under enforced Secure Boot with no supervisor password. See
  [docs/11-f11-recovery-live.md](docs/11-f11-recovery-live.md).

So if your only blocker is "I can't disable Secure Boot", start at section 1 and
ignore every instruction elsewhere on the internet that tells you to turn it off.

If you *can* disable Secure Boot (you have the supervisor password, or a model
that lets you), everything here still works: either keep the signed shim + UKI
chain as described, or skip the signing parts and boot however you like. The rest
of the guide (cameras, audio, fan, modem, keyboard, recovery) is independent of
Secure Boot.

Do not try to guess the supervisor password: too many attempts can lock the
machine permanently.

## What works

| Area | Status | Notes |
| --- | --- | --- |
| Secure Boot with locked BIOS | works | own keys in the firmware db, signed UKI + systemd-boot; shim only for F11 |
| Keyboard backlight (Fn+Space) | works | 3 steps with a matching on-screen display (Folio), kept across sleep |
| FnLock and Fn/Ctrl swap | works | set in the Folio firmware, reapplied on connect and after hibernation |
| Fingerprint | works | including the GNOME auth dialog and after resume |
| Face unlock (IR camera) | works | Visage on the built-in IR camera with GPU inference, about 0.35 s per unlock |
| Front webcam | works | full frame rate kept in dim light, smooth from the first open |
| Rear camera (OV8856) | works | patched drivers + libcamera gain model + PipeWire, also after hibernation |
| GPU (HuC, VA-API) | works | hardware video decode in mpv and Firefox |
| Fan | works | quieter curve with thinkfan |
| LTE modem + GPS (Fibocom L850-GL) | works | with FCC unlock; a stuck modem is reset by the patched driver |
| Speakers | works | factory Dolby tuning reproduced in EasyEffects |
| F11 recovery (live image) | works | CachyOS live on the internal disk, no USB |
| Suspend (s2idle) | works | 99% of the time in deep sleep, about 0.2 W |
| Hibernation | works | swap file; suspend-then-hibernate after 2 h asleep on battery |
| Idle power | 2.1 to 2.3 W | screen on at 36 % brightness, PCI runtime PM and lazy RCU; the processor itself 0.3 W |
| Boot | 21.6 s to the login screen | hidden boot menu, boot splash without its end animation |
| Sensors | works | accelerometer, gyroscope, rotation, lid, Folio, WWAN proximity sensor (readable; nothing on Linux uses it); the X12 has no lap or ambient light sensor |
| Touch feedback | sound only | click and long-press sounds; the X12 has no vibration motor |
| On-screen keyboard | works | word suggestions, Android and laptop layouts, offline dictation on the GPU |

For the short list of things that do not work and what to avoid, see
[docs/08-what-does-not-work.md](docs/08-what-does-not-work.md).

## Layout

```
docs/      the guide, one file per section (start with 00-overview.md)
bin/       helpers that install to /usr/local/bin
etc/       pacman hooks and other /etc drop-ins
patches/   libcamera, PipeWire, lpac and ModemManager patches
kernel-fixes/  kernel driver fixes (ov8856, ipu6, hid-lenovo, iosm): package kernel-fixes-x12, repo [x12]
arch-x12/      Arch packages rebuilt with X12 patches for repo [x12]: libcamera (rear camera), PipeWire (camera plugins)
visage-x12/    Visage 0.5.1 face unlock with tablet orientation and rejected faces (package visage-x12)
usr/       files for /usr (boot splash theme without the end animation)
lib/       systemd sleep hooks that install to /usr/lib/systemd/system-sleep
home/      per-user files that install to ~/ (incl. the Hibernate, Touch Haptics and OSK Tweaks GNOME extensions)
install/   one-shot installers (driver fixes repo, F11 live image, speakers, color profile)
presets/   EasyEffects speaker presets (EQ + dynamics; generate the FIR locally)
color/     mirrored display ICC profile (source and credit in color/README.md)
```

## The guide

- [00 Overview](docs/00-overview.md)
- [01 Secure Boot with shim + systemd-boot (locked BIOS)](docs/01-secure-boot.md)
- [02 Keyboard: backlight OSD, FnLock, Fn/Ctrl swap](docs/02-keyboard.md)
- [03 Fingerprint and face unlock](docs/03-auth-fingerprint-face.md)
- [04 Cameras: front webcam and rear camera](docs/04-cameras.md)
- [05 GPU: HuC, PSR2 and hardware video](docs/05-gpu-video.md)
- [06 Quieter fan curve with thinkfan](docs/06-fan-thinkfan.md)
- [07 LTE modem (Fibocom L850-GL) and GPS](docs/07-lte-modem-gps.md)
- [08 What does not work (and what to avoid)](docs/08-what-does-not-work.md)
- [09 Optional extras](docs/09-extras.md)
- [10 Speaker correction (Dolby tuning via EasyEffects)](docs/10-speakers-dolby.md)
- [11 F11 recovery: a CachyOS live image on the internal disk](docs/11-f11-recovery-live.md)
- [12 Sleep, hibernation and battery](docs/12-sleep-hibernate.md)
- [13 Kernel driver fixes (kernel-fixes-x12)](docs/13-driver-fixes.md)
- [14 Sensors: accelerometer, P-sensor, lap, lid and Folio](docs/14-sensors.md)
- [15 Touch feedback (fake haptics)](docs/15-touch-haptics.md)
- [16 On-screen keyboard: suggestions, layouts, dictation](docs/16-on-screen-keyboard.md)

## A note on the audio and color assets

The EasyEffects **speaker presets** in `presets/` are the EQ, leveler and
dynamics tuning (plus the custom Bright profile). The convolver **FIR** they use
is Dolby's proprietary speaker correction, so it is not shipped;
`install/install-dolby-speakers.sh` and section 10 show how to generate it from
the Dolby driver on your own machine.

The **display ICC profile** in `color/` is mirrored from NotebookCheck's X12
review (their measurement, profiled with X-Rite i1Profiler) so it does not get
lost to link rot. See `color/README.md` for the source link and credit.

## Safety

These steps touch the boot chain, firmware-visible keyboard settings, kernel
modules and partitions. Read each section before running it, keep a backup, and
take a snapshot first (`bin/create_snapshot`). Use at your own risk.

## License

MIT for the scripts and documentation (see [LICENSE](LICENSE)). The files under
`patches/`, `kernel-fixes/` and `visage-x12/` are diffs against upstream projects and remain under those projects'
licenses when applied.
