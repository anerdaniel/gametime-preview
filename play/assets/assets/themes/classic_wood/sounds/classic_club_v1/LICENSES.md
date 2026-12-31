# Sound - licences

## Audio content
- **All 56 sounds (stage 1: 12 approved, stage 2: 44 new) are original procedural syntheses** created for this project by `src/dsp.py`, `src/sfx.py`, `src/music.py` (stage 1) and `src/sfx2.py`, `src/music2.py` (stage 2), and owned by the project. This covers everything in `samples/` and `final/`. The methods are modal synthesis, filtered noise, additive piano and pad tones, a Karplus-Strong bass, and a synthetic room impulse response.
- **No recordings or third-party samples are used** (except the 19 ElevenLabs-generated sounds, the lounge-jazz lobby music and the three CC0 Freesound recordings listed at the end of this file): no other Kenney, no Freesound, no CC-BY, no CC-BY-NC, no GPL material. No attribution is required.
- **The music is original composition:** `music_menu_loop` is an original lounge-jazz loop written for this game (see the end of this file); `music_victory_sting` (Dmaj9 – G/A – Dmaj9 cadence) is original too. Chord progressions are not copyrightable.
- **CC0 recordings:** three recordings are listed at the end of this file.

## Build tools (used at build time only; nothing is linked into or shipped with the app)
| Tool | Version | Licence | Use |
|---|---|---|---|
| Python | 3.13 | PSF | scripting |
| NumPy | 2.5.5 | BSD-3-Clause | synthesis maths |
| SciPy | 1.18.1 | BSD-3-Clause | filters, convolution, resampling, WAV I/O |
| pyloudnorm | 0.2.0 | MIT | BS.1770 K-weighting / integrated loudness |
| matplotlib | 3.11.2 | PSF-based (matplotlib licence, permissive) | QA plots only |
| FFmpeg | 7.1.5 (Debian build, configured `--enable-gpl` because it includes libx264) | LGPL/GPL | encoding to OGG Vorbis (libvorbis, BSD), AAC (FFmpeg native, LGPL), H.264 (libx264, GPL) for the preview video; subtitle burn-in (libass ISC, fribidi LGPL) |

- **FFmpeg licensing:** FFmpeg is only a converter here. Its GPL/LGPL terms cover the program, not the media files it outputs, and no FFmpeg code is distributed. The OGG/M4A outputs carry no codec licence obligations for the app.
- **Preview subtitle font:** IBM Plex Sans Hebrew (SIL OFL 1.1), from the system font directory. It is used only in `samples/samples_preview.mp4` and `final/full_preview.mp4`.

## ElevenLabs sound effects (25.12.2026)
These 19 events replace the earlier files (procedural syntheses, and the Kenney CC0 card sounds, none of which ship any more) and add `durak_transfer`, `durak_undo` and `durak_safe`. They were generated from text prompts with **ElevenLabs Sound Effects v3** (`eleven_text_to_sound_v3`) on the owner's paid ElevenLabs subscription, whose terms allow commercial use of the output. ElevenCreative flow: `VmMp8akMMlwGSXSg4FtQ`.

Pipeline (FFmpeg + NumPy): 40 Hz high-pass, leading-silence trim, length cap with fade-out, peak-normalise to -3 dBFS, OGG Vorbis q6 + AAC-LC 128 kb/s (faststart).

| Event | Length |
|---|---|
| `durak_card_deal` | 0.274 s |
| `durak_card_select` | 0.151 s |
| `durak_card_play` | 0.26 s |
| `durak_card_beat` | 0.26 s |
| `durak_take` | 0.499 s |
| `durak_bito` | 0.39 s |
| `durak_trump_reveal` | 0.429 s |
| `durak_turn_cue` | 0.45 s |
| `durak_transfer` | 0.45 s |
| `durak_undo` | 0.202 s |
| `durak_safe` | 0.581 s |
| `ui_button_brass` | 0.17 s |
| `ui_dialog_open` | 0.32 s |
| `ui_dialog_close` | 0.26 s |
| `ui_toggle_on` | 0.2 s |
| `ui_toggle_off` | 0.2 s |
| `game_win` | 1.264 s |
| `music_victory_sting` | 1.607 s |
| `game_lose` | 1.152 s |

## Lounge-jazz lobby music (31.12.2026)
`music_menu_loop` (57.6 s seamless loop; "Lounge example 3") replaces the previous Mediterranean marimba lobby music, which itself replaced the earlier acoustic zen lobby music. It is an original composition created for GAME TIME, rendered with FluidSynth and the **MuseScore_General_Full.sf2** soundfont under the **MIT** licence, which allows commercial use. No third-party samples outside that soundfont are used; the reverb impulse response was generated algorithmically.

- `m4a/music_menu_loop.m4a` SHA-256: `ae69227a7ee8a7159863d6a73251b959e58d9fde328eff23f9cdbb5c2e287173`
- `ogg/music_menu_loop.ogg` SHA-256: `b1586ad04ade5ef751f11ef296b60efd8b2dae31a1d09612e003167a9900adeb`

## Zen in-game music (29.12.2026)
`music_ingame_loop` (41.74 s loop) reuses the previous acoustic zen lobby music, 2 dB quieter (-22 LUFS I).

## Backgammon and Nardy sound effects (29.12.2026)
These three shared sound effects replace earlier files. All sources are **CC0 1.0**; commercial use is allowed and no attribution is required.

| Event | Source |
|---|---|
| `bg_checker_place` | [Board Game Pieces.WAV](https://freesound.org/people/taure/sounds/555190/) by taure, Freesound 555190 |
| `bg_bear_off` | [Chess_foley.mp3](https://freesound.org/people/Amatsuuu/sounds/629181/) by Amatsuuu, Freesound 629181 |
| `bg_dice_roll` | [Dice Rolling on Table](https://freesound.org/people/Flem0527/sounds/629982/) by Flem0527, Freesound 629982 |
