# INCANTO64

## Advanced SID Morphing Tracker for Commodore 64

**MORPH THE SOUND.** Developed by **OMBRA64**.

INCANTO64 combines classic three-voice SID synthesis with a threshold-based A/B musical morphing engine, sequencing, instrument design, automation and synthesized speech.

**Version 4.0 — Public Alpha 1 — R165**

## Musical morphing

Each row can contain two alternative notes (NOTE A and NOTE B) and an individual threshold. Below the threshold the player selects A, and at or above it selects B. Manual and arrangement-driven morphing can change notes, rhythms and note endings. Song orders can use the local B column or another pattern as a target and specify the morph range and duration.

## Features

| Editor | Features |
|---|---|
| F1 Pattern | Three voice lanes, combined overview, variable length, NOTE A/B, instrument IDs, row thresholds, FX/PAR, OFF/CUT, A/B cloning, transposition, insert/delete, copy/cut/paste, undo/redo, INIT |
| F2 Song | Reusable patterns, adjustable order list, target patterns, bar duration, FROM/TO morph values, playback from cursor, clipboard, complete song saving |
| F3 Piano Roll | Pitch/time grid, individual/all-voice display, octave selection, note editing, shared pattern data, morph and pattern length controls, INIT |
| F4 Instrument | SID and VOX instruments, waveform/pulse, gate, ADSR, pitch, audition, patch naming/text, named slot list, 256 addressable IDs (00–FF), slot import/export and INIT |
| F5 Modulator / Macro | Modulation, waveform/pitch/pulse macro steps, instrument audition, patch and bank management |
| F6 Automation | Pattern and instrument parameter events per row, copy/cut/paste, undo/redo |
| F7 SID Filter | LP/HP/BP filter modes, cutoff control, voice routing and dry bypass, volume |
| F8 Input | C64 keyboard, external input and MIDI configuration, selectable profiles/channel, controller learn and mapping, panic, saved configuration |

Live input and recording in F1–F3 use available unmuted voices first. When all are busy, a live note borrows the selected voice until release. Voice muting and octave control are available.

VOX instruments synthesize words and syllables using the SID. Edit text, audition, assign voices to patterns and combine speech with conventional SID sounds.

## Sound library

360 instruments in 15 banks of 24 patches, with English bank filenames and English names for all 360 factory instruments. VOX speech patches use English text.

| File | Category |
|---|---|
| LEADS.BNK | Leads |
| BASS.BNK | Bass |
| DRUMS.BNK | Drums and percussion |
| KEYS.BNK | Keyboards |
| WINDS.BNK | Wind sounds |
| STRINGS.BNK | Bowed strings |
| BRASS.BNK | Brass |
| PADS.BNK | Slow pads |
| BELLS.BNK | Glass and bell sounds |
| WOOD.BNK | Wooden attacks |
| PLUCKS.BNK | Plucked strings |
| ARPS.BNK | Arpeggios |
| FX.BNK | Short sound effects |
| SWEEPS.BNK | Sweeps |
| VOX.BNK | Synthesized speech |

Choose a destination slot in F4 or F5, then import a bank or a single instrument. Combine banks and individual instruments; existing slots are protected by a replacement confirmation. Memory is shared with musical data: four complete banks fit in an otherwise empty project, not all 360 sounds simultaneously.

## Project files and help

- **.SNG** — arrangement, patterns and instruments.
- **.INS** — individual patch.
- **.BNK** — instrument bank.
- **.CFG** — input configuration.
- Integrated paginated file browser and overwrite confirmation.
- 21 on-disk help pages, a standalone GUIDE reader and contextual help.
- A 22-bar editable morphing demonstration, a 12-page English PDF user guide, quick start, keyboard reference and sound library reference.

## Download

Visit the [official Releases](https://github.com/OMBRA64/INCANTO64-release/releases) section.

Mount a writable copy of INCANTO64.d64 as drive 8. At BASIC, enter:

```
LOAD"INCANTO64",8,1
RUN
```

At the title, SPACE opens an empty editor, M plays the demo, and G opens help. Keep the disk in drive 8. Stop playback before using SHIFT+H for help.

## Status

Public Alpha. Physical C64, disk drive and external MIDI device testing are still outstanding. Keep backups. Report issues with the revision, machine or emulator, video standard, SID model if known, and steps to reproduce.

## Copyright

Copyright © 2026 OMBRA64. All rights reserved.

INCANTO64 is proprietary, closed-source software. This repository is dedicated to official binary releases and user documentation. Distribution and use are subject to the terms approved by OMBRA64 for the relevant release.

## Pricing and future editions

The Public Alpha is intended to be made available free of charge under its release-specific distribution terms. OMBRA64 reserves the right to offer future paid editions, commercial licenses, premium features and optional paid content. Free availability of this Alpha does not guarantee that future versions will be free of charge. The applicable terms and pricing will be stated for each release.
