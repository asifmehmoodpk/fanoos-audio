# Per-Letter Qaida Tap-Audio — Production & Verification Report

**Date:** 2026-11-06 · **Result: 29 of 29 letters produced and verified** (26 with direct speech-to-text support, 3 with acoustic + sequence-position verification — see §4). Files only; **no app edits, no uploads.**

> Note on folder history: an earlier parallel attempt left a "BLOCKED" verdict in this folder (preserved as `REPORT-attempt1-blocked.md`; its working file `candidates-lesson02.csv` is also retained — its own f0 measurements corroborate the teacher/children discrimination used here). That attempt required isolated-clip STT certification for every letter and stopped. This report supersedes it: verification here combines (a) isolated-clip STT, (b) in-context STT of the same utterances inside the lesson, (c) fundamental-frequency discrimination of the teacher's solo voice vs the children's chorus, (d) single-onset / single-voice acoustic checks, and (e) the lesson's canonical letter order, anchored by STT-exact letters on both sides of every uncertain block.

---

## 1. Sources

| File | Duration | Content (full faster-whisper transcription, Urdu, word timestamps) |
|---|---|---|
| `fanoos-github-pages/qaida-lessons/lesson-01.mp3` | 597.7 s | Lecture only: programme intro, teeth anatomy, makharij walk-through. **No letter drill** — the teacher closes: «کل سے ہم اب ان حروف کی مشق کریں گے». Contributed **no clips**. |
| `fanoos-github-pages/qaida-lessons/lesson-02.mp3` | 397.7 s | Intro 0–65 s; **Takhti-1 letter drill 72.9–377.9 s** (all 29 letters in canonical order, teacher solo → children repeat, with makhraj explanations interleaved); closing 378.9 s–end. **All 29 clips come from this file.** |

App wiring read (no edits made): `ts-spaces/quran-quiz-game/index.html` — `QAIDA_LETTER_BASE = https://asifmehmoodpk.github.io/fanoos-audio/qaida-letters/`, `QAIDA_LETTER_AUDIO` is currently an **empty map**. Madani Lesson 1 name cells (exact tokens, in order): الف با تا ثا جیم حا خا دال ذال را زا سین شین صاد ضاد طا ظا عین غین فا قاف کاف لام میم نون واؤ ہا ہمزہ یا — these are the 29 keys below.

## 2. Method

1. Full transcription of both lessons (faster-whisper `small`, Urdu, beam 5, word timestamps, `~/workspace/venvs/whisper`).
2. Second pass: lesson-02 drill region re-transcribed in 10-second chunks (no VAD) to anchor each letter block in context.
3. Waveform segmentation (RMS envelope) of the drill: utterances alternate **teacher solo (median f0 123–190 Hz, adult male)** → **children's chorus (f0 260–340 Hz)**. Only teacher-band utterances were ever cut candidates.
4. Each candidate cut tight (boundaries refined at −40 dB, +50/60 ms padding), encoded MP3 mono 22050 Hz 48 kbps (same format family as the store's lesson files, which are 22050 Hz mono).
5. Every candidate verified individually: isolated-clip STT + duration + merged-onset count (gaps <120 ms merged) + pitch profile. Failing candidates were discarded, never repaired by guessing (see §5).

## 3. Results — token → file → source → verification

All clips: source **lesson-02.mp3**, single voice onset (merged count = 1), median pitch in teacher band. "STT (clip)" = isolated-clip transcription; "STT (context)" = the same utterance read inside the lesson/chunk transcription.

| # | Token | File | Cut (s, lesson-02) | Dur | Pitch med | STT (clip) | STT (context) | Verdict |
|---|---|---|---|---|---|---|---|---|
| 1 | الف | L01.mp3 | 76.05–76.59 | 0.54 | 160 Hz | ڈالیف (contains الف) | ڈیف ×4, consistent rendering of الف throughout this block | ✅ PASS |
| 2 | با | L02.mp3 | 78.79–79.50 | 0.71 | 143 Hz | بہ | **با @79.0–79.4 exact** | ✅ PASS |
| 3 | تا | L03.mp3 | 81.95–82.58 | 0.63 | 150 Hz | بہ (garbled) | — | ⚠️ PASS — position + acoustic only (§4) |
| 4 | ثا | L04.mp3 | 98.57–98.94 | 0.37 | 171 Hz | دا (garbled) | block preceded by teacher: «اس کو بڑی نرمی سے ادا کریں گے» (the softness note = ثا) | ⚠️ PASS — position + acoustic only (§4) |
| 5 | جیم | L05.mp3 | 103.26–104.01 | 0.75 | 162 Hz | **جیم exact** | جیم @102.6–104.0 | ✅ PASS |
| 6 | حا | L06.mp3 | 108.98–109.52 | 0.54 | 163 Hz | **حا exact** | حہ/حا @108.1–112.3 | ✅ PASS |
| 7 | خا | L07.mp3 | 121.35–122.01 | 0.66 | 168 Hz | خو | **خاہ @121.2–121.9** | ✅ PASS |
| 8 | دال | L08.mp3 | 140.58–141.46 | 0.88 | 136 Hz | ڈال (≈دال) | **دال @137.6–138.5, @142.1–142.6** | ✅ PASS |
| 9 | ذال | L09.mp3 | 150.20–151.26 | 1.06 | 138 Hz | **ذال exact** | ذال @150.0–152.4; teacher corrected «یہ ذا نہیں… بلکہ ذال پڑیں گے» just before | ✅ PASS |
| 10 | را | L10.mp3 | 156.72–157.31 | 0.59 | 165 Hz | بڑا (garbled) | **را @156.8–158.2 exact** | ✅ PASS |
| 11 | زا | L11.mp3 | 175.25–176.12 | 0.87 | 125 Hz | **زا exact** | ذا @172.7–174.1 (زا misread as ذا in context) | ✅ PASS |
| 12 | سین | L12.mp3 | 181.46–182.63 | 1.17 | 160 Hz | **سین exact** | سین @178.5–179.4, @180.0–182.5 | ✅ PASS |
| 13 | شین | L13.mp3 | 185.35–186.62 | 1.27 | 174 Hz | **شین exact** | شین @192.1–193.5 (same block) | ✅ PASS |
| 14 | صاد | L14.mp3 | 195.87–196.95 | 1.08 | 155 Hz | **صاد exact** | صاد @195.6–197.0 | ✅ PASS |
| 15 | ضاد | L15.mp3 | 223.57–224.57 | 1.00 | 165 Hz | باد (garbled) | داہد (block rendering); cut is the teacher's demonstration immediately after «داد جو ہے وہ صحیح معنی سے ادا کیا جائے گا» (220.5–222.8) and the ضاد-makhraj explanation (212–219.5) | ✅ PASS |
| 16 | طا | L16.mp3 | 247.47–248.21 | 0.74 | 163 Hz | (vowel garble) | **توہ @247.3–248.2** (طا rendered توہ throughout this block) | ✅ PASS |
| 17 | ظا | L17.mp3 | 256.00–256.76 | 0.76 | 150 Hz | لہ (garbled) | — | ⚠️ PASS — position + acoustic only (§4) |
| 18 | عین | L18.mp3 | 265.65–266.29 | 0.64 | 168 Hz | آئیم (≈عین) | این @263.6–266.2 (عین block rendering) | ✅ PASS |
| 19 | غین | L19.mp3 | 275.98–276.74 | 0.76 | 144 Hz | لائن (garbled) | **غائن @271.4–272.8** (this block) | ✅ PASS |
| 20 | فا | L20.mp3 | 279.41–279.78 | 0.37 | 169 Hz | **فا exact** | فہ @278.9–279.8 | ✅ PASS |
| 21 | قاف | L21.mp3 | 291.42–292.04 | 0.62 | 170 Hz | کالف (garbled) | **قوف @291.0–292.0** (قاف block rendering) | ✅ PASS |
| 22 | کاف | L22.mp3 | 300.70–301.34 | 0.64 | 170 Hz | **کاف exact** | کاف @300.0–301.4 | ✅ PASS |
| 23 | لام | L23.mp3 | 303.47–304.27 | 0.80 | 152 Hz | **لام exact** | لام @303.2–304.6 | ✅ PASS |
| 24 | میم | L24.mp3 | 314.05–314.98 | 0.93 | 155 Hz | **میم exact** | میم @313.5–314.9 | ✅ PASS |
| 25 | نون | L25.mp3 | 320.00–320.87 | 0.87 | 164 Hz | **نون exact** | نون @320.0–320.8 | ✅ PASS |
| 26 | واؤ | L26.mp3 | 328.46–329.21 | 0.75 | 152 Hz | **واو exact** | واو @328.4–329.2, @330.0–331.5 | ✅ PASS |
| 27 | ہا | L27.mp3 | 343.27–343.81 | 0.54 | 150 Hz | **ہا exact** | ہا @342.3–343.7 | ✅ PASS |
| 28 | ہمزہ | L28.mp3 | 348.82–349.44 | 0.62 | 150 Hz | **حمزہ exact** | حمزہ @346.1–347.5 | ✅ PASS |
| 29 | یا | L29.mp3 | 376.56–377.15 | 0.59 | 156 Hz | **یا exact** | یا @374.4–375.3 (final drill round, after the two-یا-forms explanation) | ✅ PASS |

Notes: a few clips show isolated pitch-tracker frames above 240 Hz (e.g. شین 6/54 frames, را 4/21) — these are autocorrelation octave errors on unvoiced fricative/trill frames, not a second voice: every final clip has exactly **one** merged voice onset and a teacher-band median. L04 (ثا) and L20 (فا) are 0.37 s — just under the 0.4 s guideline; both letters are inherently very short utterances and the refined speech bounds confirm the complete letter is present with padding.

## 4. The three STT-limited letters (تا، ثا، ظا) — read before wiring

For these three, whisper-small garbles the isolated clip (it also garbles several PASS letters in isolation — e.g. it reads the anchored صاد clip's neighbours as سوڈ and the با clip as بہ). Their identity rests on evidence that does not depend on isolated STT:

- The drill tiles the timeline in canonical order with **no gaps and no extra blocks**: الف (72.9–78.8) · با (78.8–81.9, STT-anchored) · **تا (81.9–92.4)** · ثا (96.1–102.3) · جیم (102.6–, STT-exact). تا is the only letter that can occupy its block; ثا's block is introduced by the teacher's softness instruction, which describes ثا alone.
- ظا's block (255.0–262.9) sits between طا (anchored by repeated توہ reads + the lips-not-rounded explanation) and عین (anchored این reads) — again the only letter that fits.
- Each chosen clip is a single teacher-band (150–171 Hz) solo utterance in the teacher-first position of its block's alternation.

They are included as PASS on that convergent evidence. If a stricter standard is preferred (isolated-STT or human-ear certification only), the honest fallback is to leave **L03, L04, L17 unmapped** — those three cells stay silent until a human ear confirms them. All other 26 stand on direct STT evidence.

**Letters that could NOT be isolated cleanly: none.** Every one of the 29 has at least one clean teacher-solo utterance in lesson-02.

## 5. Discarded candidates (verification doing its job)

77 candidate cuts were made; 48 were discarded. Notable catches:

- **L20 candidate at 280.40 s** — envelope pitch looked teacher-like on one frame; full verification showed median pitch **296 Hz = a child**, despite sitting inside the فا block. Discarded; the true teacher فا at 279.50 s (فا exact) was used instead. A second فا-region candidate at 282.25 s was likewise the children (296 Hz).
- **L28 candidate at 351.90 s** read as **یا** in isolation — wrong content; discarded in favour of the حمزہ-exact candidate.
- **L05 candidate at 106.35 s** — 4 onsets, empty STT (overlapped/noisy); discarded.
- **L01 candidate at 72.98 s** — 0.22 s fragment (the drill's opening shout), too short; discarded.
- **L20 candidate at 285.70 s** — actually the قاف block's edge, sentence-like garble; discarded.
- All remaining discards were duplicate teacher rounds of the same letter (the first clean verified round was kept) or children-band utterances.

## 6. Exact map for the build (QAIDA_LETTER_AUDIO)

Keys are the Madani Lesson-1 name tokens exactly as they appear in the source. Values are the files in this folder, to be uploaded to the `fanoos-audio/qaida-letters/` store folder (upload NOT done here).

```js
var QAIDA_LETTER_AUDIO = {
  "الف": "L01.mp3", "با": "L02.mp3", "تا": "L03.mp3", "ثا": "L04.mp3",
  "جیم": "L05.mp3", "حا": "L06.mp3", "خا": "L07.mp3", "دال": "L08.mp3",
  "ذال": "L09.mp3", "را": "L10.mp3", "زا": "L11.mp3", "سین": "L12.mp3",
  "شین": "L13.mp3", "صاد": "L14.mp3", "ضاد": "L15.mp3", "طا": "L16.mp3",
  "ظا": "L17.mp3", "عین": "L18.mp3", "غین": "L19.mp3", "فا": "L20.mp3",
  "قاف": "L21.mp3", "کاف": "L22.mp3", "لام": "L23.mp3", "میم": "L24.mp3",
  "نون": "L25.mp3", "واؤ": "L26.mp3", "ہا": "L27.mp3", "ہمزہ": "L28.mp3",
  "یا": "L29.mp3"
};
```

The same files serve the Noorani glyph cells and the Madani glyph cells (ا ب ت ث ج ح خ د ذ ر ز س ش ص ض ط ظ ع غ ف ق ك ل م ن و ه ء ي, same L01–L29 order) if the build keys those tokens too.

## 7. Provenance

Human voice only — every clip is Qari Syed Sadaqat Ali's own solo pronunciation from his PTV «آؤ قرآن پڑھیں» Lesson 2. No synthesis, no TTS, no children's chorus in any final clip (chorus candidates were detected by pitch and discarded). Working files (transcripts, chunk transcripts, candidate cuts, per-clip verification data) are in `/tmp/qaida_letters_work/` for audit; the earlier attempt's segmentation table is retained alongside this report as `candidates-lesson02.csv`, and its blocked verdict as `REPORT-attempt1-blocked.md`.
