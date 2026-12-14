# Changelog

Dates are release dates. LYYDE is closed source; this file records what changed for users.

## 0.1.0 — 2026-12-14

First public release.

**Music**
- Writes drums, 808/bass, chords, keys, pads, leads, plucks, bells, guitars, strings and
  textures as editable MIDI, one row per part.
- 30 genre production profiles: key, scale, tempo, progression, voicing, density, drum
  character and instrument bias per genre.
- Plans a motif and develops it across the phrase instead of picking a fresh note per beat.
- Several candidates are generated and scored, and the best one is kept; the alternatives are
  reported rather than hidden.
- Parts can be revised after the fact — higher/lower, simpler, quantised, swung, humanised —
  without writing a new melody.
- Arrangement: writes one multi-track `Song.mid` for intro / verse / hook.

**Inside FL Studio**
- Reads the live channel rack and reuses the instruments you already have.
- Reads the step sequencer, and adds, removes or replaces exact hits in the real pattern.
- Mixes with real values: level, pan, mute/solo, routing, sends, and the built-in mixer EQ in
  Hz and dB with read-back confirmation.
- Analysis from meter data: clipping, silence, balance, and what it cannot judge.
- Drag a part row straight onto its channel; no folder hunting.

**Behaviour**
- Answers questions without modifying the project, and carries out requests without asking
  permission twice.
- Asks *which one* when a target is ambiguous instead of guessing.
- Honest limits: it cannot insert effects or place Playlist clips through FL's API, and says
  so with the one manual step.

**Platform**
- Windows 10/11 x64, VST3, FL Studio 20.8 or newer (direct Piano Roll writing needs 21.1+).
- 30-day licence keys: Starter, Plus and Pro.
