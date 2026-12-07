# Golana on the SMK-37 (beta)

Golana also builds for the M-VAVE SMK-37, a 37-key controller with the same AC791N chip as the FM-1. The FM-1 build
is unchanged; everything for the SMK-37 is behind `BOARD_SMK37`.

## Supported models

- **SMK-37 Pro**: the default build (package identity `SMK-37 Pro_900`).
- **SMK-37 Elite**: `MODEL=elite` or `SMK_MODEL=elite` (identity `SMK-37 Elite_900`).
- **MKE-P37**: `MODEL=mke` or `SMK_MODEL=mke` (identity `MKE-P37_900`).

All of them are the same hardware. Each build carries its model's name, so the stock updater still takes that
unit's stock package later: install the package for your model. The installers take a package only for exactly
the connected model (an Elite package is refused on a Pro, an FM-1 package on any SMK, an SMK package on an FM-1);
the unit's own stock package is the same model, so the way back to stock is always open.

## Controls

The FM-1's manual still applies; the SMK-37's controls map onto the FM-1's like this.

| SMK-37 | Golana |
| --- | --- |
| Keys F3..G5 (the middle 27) | the FM-1's 27 keys, with velocity and the unit's factory velocity curve (`trimdat`) |
| Keys C3..E3 and G#5..C6 (the outer 10) | more notes across the full 37-key range (with velocity); on `REC · PATTERN` they also enter step notes |
| 16 pads | on play screens: the 16 white keys F3..G5, with velocity, low notes on the bottom row; on `REC · PATTERN`, `REC · SETUP` and `SEQ · STEPS`: steps 1–8 on the top row and 9–16 on the bottom row (select/toggle step or set pattern length). Lit in the active section's palette colour |
| K1 | MASTER (volume) |
| K2 / K3 / K4 | SELECT (page) / ALGORITHM (cutoff from any page) / PRESETS (program) |
| K5..K8 | KNOB 1..4 (shown as `K5`..`K8` on the cards and on `WRITE PROGRAM`) |
| FX, SCALE, CHORD, NOTE REPEAT, PARA, GLOBE | FX, SCL (FILTER), ENV, LFO (LFO / PATCH), EDIT (OSC / MIXER / SUB), GLO (AMP / VOICE / GLOBAL / SETUP) |
| PATCH / BT | HOME (`PERFORM`) / SAVE (`WRITE PROGRAM`) |
| ARP / SEQ | ARP (on/off) / SEQ (arpeggiator pages) |
| SEQ PLAY / SEQ REC | PLAY (sequencer) / REC (sequencer pages) |
| OCTAVE- / OCTAVE+ | OCT- / OCT+ |
| KNOB BANK | toggles `GLO · SETUP` (or cancels `WRITE PROGRAM`); lit while on `GLO · SETUP` |
| < / > | previous / next page; on `WRITE PROGRAM`, moves the letter cursor left / right |
| FADER BANK | cycles what the faders set: **A LEVEL** (amp level), **B MACROS** (`PERFORM`: cutoff, resonance, EG int, LFO 1 rate), **C REV** send, **D DLY** send (lit off bank A) |
| Faders 1..4 | the four controls in the current bank; a fader takes over only once it moves |
| Pitch wheel | pitch bend (2 semitones); also sent as MIDI |
| Mod wheel | vibrato on LFO 2 (or via any `PATCH 1–4` slot with `LFO2` as source) and MIDI CC1; also sent as MIDI |
| OCTAVE- held alone at power-on | **GOLANA USB RESCUE** (USB-only recovery updater, answers as the stock model) |
| OCTAVE- + OCTAVE+ held at power-on | HARDWARE CALIBRATION: teach the buttons and knobs again |

The SMK-37's TRS jack is a MIDI output and this build does not use it; there is no TRS MIDI IN. MIDI works over USB.

## Build

See [BUILDING.md](BUILDING.md) for the toolchain.

```sh
BOARD=smk37 ./build.sh                     # build/golana-smk37.fwsc (SMK-37 Pro)
BOARD=smk37 MODEL=elite ./build.sh         # build/golana-smk37-elite.fwsc
BOARD=smk37 MODEL=mke ./build.sh           # build/golana-smk37-mke.fwsc
./build.sh smk37 all                       # builds all three SMK-37 packages
./build.sh                                 # the FM-1 build again before tests/run_tests.sh (the tests use its files)
```

## Install

Connect the keyboard by USB and run, with the package for your model:

```sh
python3 tools/fm1_install.py build/golana-smk37.fwsc
```

`fm1_install.py` needs `mido` and `python-rtmidi` (`pip3 install mido python-rtmidi`). It checks that the package
is for the connected model.

## Going back to the stock firmware

Install the manufacturer's firmware package for your model with the manufacturer's updater. It works directly, because
the installed package keeps the keyboard's model name. `tools/fm1_install.py` can also install the stock SMK-37 Pro
V016 package.

## Safety

- Back up first: take a full 1 MiB flash backup (`smk37-backup.bin`) and have the stock package for your model and the
  manufacturer's updater ready before you install.
- Keep the USB cable connected until the install has finished and the keyboard has restarted.
- The first start clears the stock firmware's settings, and any other firmware's data, in the shared data area (`GOLANA`
  owner tag at `0xAF000`).
- The stock firmware's key, knob and fader mapping (in `USRFLASH`, `0xC2000–0xEAFFF`) is untouched.
- The firmware never writes the keyboard's calibration (`0xC0000–0xC1FFF`), stock resources (`0xF4000–0xFDFFF`),
  bootloader/header (`0x00000–0x03FFF`) or key areas (`0xFF000–0xFFFFF`); the flash map refuses them at compile time
  and again in the RAM flash driver.
- Installing other firmware is at your own risk.
