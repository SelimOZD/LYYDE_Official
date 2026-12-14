<a href="https://lyyde.vercel.app">
  <img src="assets/banner.svg" alt="LYYDE — your music copilot inside FL Studio" width="100%">
</a>

# LYYDE

**Your music copilot, inside FL Studio.**

Say what you want — *"dark boom bap, 84 BPM, four bars"* — and LYYDE plans the key, the
progression and the parts, then hands you real, editable MIDI for the drums, 808, chords
and lead. Keep the ones you like, then change them in plain English: *"less kick hits"*,
*"a bar of hats before the hook"*, *"make the chords darker"*.

[![Get LYYDE](https://img.shields.io/badge/Get%20LYYDE-lyyde.vercel.app-ff7a2f?style=flat-square)](https://lyyde.vercel.app)
[![Windows](https://img.shields.io/badge/platform-Windows%20x64-2f3138?style=flat-square)](#requirements)
[![VST3](https://img.shields.io/badge/plugin-VST3-2f3138?style=flat-square)](#requirements)
[![FL Studio](https://img.shields.io/badge/FL%20Studio-20.8%2B-2f3138?style=flat-square)](#requirements)
[![Version](https://img.shields.io/badge/version-0.1.0-2f3138?style=flat-square)](CHANGELOG.md)
[![Licence](https://img.shields.io/badge/licence-30--day%20key-2f3138?style=flat-square)](#pricing)
[![Source](https://img.shields.io/badge/source-closed-2f3138?style=flat-square)](#licence)

[**Website**](https://lyyde.vercel.app) ·
[What it does](#what-it-does) ·
[What it does not do](#what-it-does-not-do) ·
[Pricing](#pricing) ·
[Requirements](#requirements) ·
[FAQ](#faq)

---

## What is LYYDE?

LYYDE is a VST3 plugin that lives in the FL Studio mixer and turns a musical direction into
parts you can edit. It is not a sample pack and not a loop generator: it writes notes.

It reads your channel rack, so it uses the instruments you already have, and it works in the
genres people actually make — trap, boom bap, UK drill, phonk, lo-fi, house, techno,
drum and bass, R&B, gospel, Afrobeats, amapiano and more.

<img src="assets/flow.svg" alt="Ask, plan, write parts, drag them in" width="100%">

## It is a copilot, not a slot machine

The difference that matters: **asking is not the same as telling.**

| You say | LYYDE does |
|---|---|
| *"How should I mix my 808?"* | Explains it, reads your actual levels and EQ, and offers the fix. Changes nothing. |
| *"Can you mix my 808?"* | Mixes it — real values, on the real channel — and tells you what it changed. |
| *"My drums sound muddy."* | Inspects them and tells you what it found. Changes nothing. |
| *"Fix the muddy drums."* | Fixes them. |
| *"Lower the volume of the percs."* | If there is more than one perc, it asks **which one** before touching anything. |

A question never modifies your project. A request is carried out without asking permission
twice. If something genuinely is not possible, it says so and gives you the one manual step —
it does not pretend.

## What it does

| | |
|---|---|
| 🎛️ **Writes inside your project** | Real MIDI for drums, 808/bass, chords, keys, pads, leads, plucks, bells, guitars, strings and textures. Each part is a row you drag onto its channel. |
| 🧠 **Plans the music, not just the notes** | Key, scale, tempo, chord progression, voicing, density and drum character come from a production profile for the genre — 30 of them — so two genres are not the same pattern at a different tempo. |
| ✏️ **Edits what it made** | *"Make the lead higher"*, *"fewer notes"*, *"swing it"*, *"simpler"* — it revises the part it wrote, it does not roll a new melody. |
| 🥁 **Edits your step sequencer** | Reads the live pattern, then adds, removes or replaces exact hits. *"One gap between two, over the whole pattern"* means the real pattern length, not a guess. |
| 🎚️ **Mixes with real values** | Levels, pans, mute/solo, routing, sends, and the built-in mixer EQ set in **Hz and dB**, read back from FL to confirm. |
| 🔎 **Analyzes before it touches** | Peak meters, clipping, silence and balance between tracks — measurements, not opinions. It tells you what it measured and what it cannot know. |
| 🎹 **Knows your rack** | Reuses the instruments you already imported and only suggests adding what is genuinely missing. It will not put a lead on a snare. |
| 🎼 **Arranges honestly** | Writes a multi-track `Song.mid` laid out as intro / verse / hook, which you drag onto the Playlist once. |
| 💬 **Answers production questions** | EQ, compression, gain staging, stereo, reverb, arrangement, sound design, FL Studio itself — with the offer to do the part it can do. |

## What it does not do

Being straight about the edges is more useful than a longer feature list:

- **It cannot add, remove or move effects.** FL Studio's scripting API does not allow it. If
  an effect is already on a track, LYYDE can change it. If the slot is empty, you get one
  line telling you what to add.
- **It cannot place clips on the Playlist.** No API exists for that. It writes the MIDI and
  you drag it — one drag, not a folder hunt.
- **It cannot read Piano Roll notes back.** It reads the step sequencer. On FL Studio 20.8,
  generated parts are handed over as MIDI files; direct Piano Roll writing needs 21.1+.
- **It does not hear your track.** Meter and level data can say a part clips or is quiet; it
  cannot tell you a mix sounds good. It will not claim otherwise.
- **It does not replace your plugins.** It uses your rack and can shape presets that exist.
  Preset choice is your call, and it will tell you which channel would benefit most.

## Requirements

| | |
|---|---|
| **OS** | Windows 10 or 11, 64-bit |
| **DAW** | FL Studio 20.8 or newer. Direct Piano Roll writing needs FL Studio 21.1 or newer. |
| **Plugin** | VST3 (installed by the LYYDE installer) |
| **Connection** | Internet for sign-in and requests |
| **Extra** | No separate AI key, no API key, nothing to configure |

## Install

1. Buy a 30-day key on the [website](https://lyyde.vercel.app). The Payhip receipt contains
   the installer download.
2. Run `lyyde_installer.exe`. Windows may show "Windows protected your PC" because the
   installer is not code-signed yet — *More info* → *Run anyway*. It installs the VST3, the
   FL controller, the MIDI ports and the signed virtual-MIDI driver.
3. Restart FL Studio once.
4. Load **LYYDE** on a mixer track, sign in with your email, and paste your key.

Full steps: [buyer instructions](https://lyyde.vercel.app).

## Pricing

One-time keys, 30 days each. No subscription, no auto-renew. Another key adds 30 more days
to your current expiry.

| Plan | Price | Credits per 30 days |
|---|---|---|
| **Starter** | €9.99 | 150 |
| **Plus** | €19.99 | 800 |
| **Pro** | €29.99 | 1,200 — 1.5× Plus |

Credits are used per request and do not roll over. Prices shown exclude VAT where
applicable; Payhip adds it at checkout.

## FAQ

**Is it a plugin or a separate app?**
A VST3 plugin inside FL Studio. There is no second window to babysit.

**Does it work in Ableton, Cubase or Reaper?**
Windows and FL Studio are what is supported today.

**Do I need my own AI key?**
No. Model access is included.

**Will every beat sound the same?**
The engine plans a progression, writes a motif and develops it, then scores several
candidates and keeps the best. It also rotates instruments. It is still a machine — treat the
first result as a draft, and tell it what to change.

**Can it fix a part I made myself?**
It can read the step sequencer and edit drum hits. Melodic parts it did not write are not
readable through FL's API.

**What happens when my 30 days end?**
The plugin keeps working for editing your project; new requests need a key. Buy another and
it continues.

**Is the source available?**
No. LYYDE is closed-source commercial software.

## Support

- **Email:** [ewwanivo@gmail.com](mailto:ewwanivo@gmail.com)
- **Issues:** [open an issue](https://github.com/SelimOZD/LYYDE_Official/issues) for bugs and
  feature requests — this repository is the tracker, not the source.
- **X / Twitter:** `https://x.com/your-handle` *(placeholder)*
- **Discord:** `https://discord.gg/your-invite` *(placeholder)*
- **YouTube:** `https://youtube.com/@your-channel` *(placeholder)*

When reporting a bug, include your Windows version, FL Studio version, what you asked for,
what happened, and the activity list from the reply if you can open it.

## Licence

Proprietary and closed source. Copyright © 2026 LYYDE. All rights reserved. No permission is
granted to copy, modify, redistribute or reverse-engineer the software. See [LICENSE](LICENSE).

## Trademarks

FL Studio and Image-Line are trademarks of Image-Line Software. LYYDE is an independent
product and is not affiliated with, endorsed or sponsored by Image-Line. VST is a registered
trademark of Steinberg Media Technologies GmbH.
