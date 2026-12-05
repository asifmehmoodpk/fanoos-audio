# Per-Letter Qaida Tap-Audio — Production Attempt Report

**Date:** 2026-11-06 · **Verdict: BLOCKED — no clips produced, nothing synthesized, no app edits, no uploads.**

The raw material exists (Lesson 2 of the Sadaqat Ali series contains a full
letter-by-letter drill), but with the tooling available in this environment
**no individual utterance can be certified as "the teacher alone saying
exactly this letter"** — and an uncertified clip in a zero-error Quran-teaching
app is worse than no clip. Details below are precise so a human-ear pass or a
better source can pick up exactly where this stopped.

---

## 1. Sources examined

| File | True decoded duration | Content (verified by full transcription) |
|---|---|---|
| `fanoos-github-pages/qaida-lessons/lesson-01.mp3` (hosted copy byte-identical, 2,391,464 B, 22050 Hz mono) | **597.7 s** | Intro + why-tajweed lecture + teeth anatomy + makharij walk-through. **No letter-by-letter drill at all** — the teacher names letters only inside explanatory sentences, in makhraj-group order, and closes by deferring practice: «کل سے ہم اب ان حروف کی مشق کریں گے» ("from tomorrow we will practise these letters"). |
| `fanoos-github-pages/qaida-lessons/lesson-02.mp3` (1,591,491 B) | **397.7 s** | Intro (0–65 s), then the drill: «انتیس حروف… الگ الگ پڑھیں گے… شناخت بھی سیکھیں گے اور مشق بھی کریں گے» (65 s), letters worked through in alphabet order with makhraj comments, closing summary at ~380 s. |

(Note: `ffprobe` *format* duration reads 980.7 s / 885.6 s for these files —
that is a size/bit-rate estimate and is wrong. Stream duration, full decode
and the hosted Content-Length all agree on 597.7 s / 397.7 s.)

**App-side authority (read-only):** Madani Qaida Lesson 1
(`MADANI_LESSONS[0]` in `ts-spaces/quran-quiz-game/index.html`) carries two
tappable cell groups — the 29 glyphs
`ا ب ت ث ج ح خ د ذ ر ز س ش ص ض ط ظ ع غ ف ق ك ل م ن و ه ء ي` and the 29 names
`الف با تا ثا جیم حا خا دال ذال را زا سین شین صاد ضاد طا ظا عین غین فا قاف
کاف لام میم نون واؤ ہا ہمزہ یا` — matching the task's letter set.
The F94 wiring (`QAIDA_LETTER_AUDIO`, line ~48791) is an **empty map**:
keys are the exact on-screen tokens, values are file names under
`fanoos-audio/qaida-letters/`. Since no clip passed verification, no file
names were assigned and no map entries are proposed.

## 2. Method

1. Full faster-whisper (small, Urdu, beam 5, word timestamps) transcription
   of both lessons (`~/.whisper-venv`; model from local HF cache).
2. Energy segmentation of Lesson 2 (50 ms RMS windows, −40 dB threshold,
   gaps < 0.28 s merged): **253 speech runs**; the practice region
   (60–382 s) holds **194 short candidate utterances** (0.3–1.8 s).
3. Per-candidate content check: candidates re-transcribed in groups of 16
   (1 s silence separators, word-timestamp attribution).
4. Per-candidate speaker checks: autocorrelation F0 (raw and
   octave-corrected), onset counting, and MFCC timbre distance against a
   verified teacher-only reference (Lesson 1, 10 s windows: self-distance
   median 11.6, p90 27.2).
5. Full candidate table saved beside this report:
   `candidates-lesson02.csv` (start/end/duration/RMS/F0/onsets/MFCC/text).

## 3. Where it breaks — the three required checks

**(a) Segment count vs letter count — FAIL.**
194 candidate utterances for 29 letters (≈ 6.7 per letter; per-anchored-stretch counts
in §4 range from 2 to 25). Lesson 2's drill is classroom call-and-response:
the teacher demonstrates, then individual children and the chorus repeat —
repeatedly. Any 1-of-N selection per letter is arbitrary on its face.

**(b) Waveform/duration consistency — FAIL (no discriminating pattern).**
Durations overlap completely between teacher demos and children's repeats
(overall range 0.3–1.68 s, median 0.63 s). Onset count is 1 for 169 of 194
candidates and carries no speaker information; the remainder are multi-word
speech fragments. There is no duration/onset/waveform pattern that separates
an adult demonstration from a child's repeat.

**(c) Transcription spot-check + speaker identification — FAIL.**
Isolated re-transcription (Whisper small, Urdu) confirms a letter NAME for
only 29 of 194 candidates, covering just 15 of the 29 letters, with
duplicates — خا ×8, حا ×3, جیم/دال/زا/شین/نون/یا ×2, را/سین/صاد/لام/میم/واؤ
×1 — and **no clean name-transcript at all for 14 letters**: الف، با، تا،
ثا، ذال، طا، ظا، عین، غین، فا، قاف، کاف، ہا، ہمزہ. Whisper renders the
الف chorus as «ڈیف» ("daif") — speech-to-text on isolated single letters is
not reliable evidence of content. 117 of 194 candidates transcribe as empty;
the rest are sentence fragments (the teacher's makhraj comments) or garble.
Speaker separation also fails on every available signal:

- **F0:** inside a single letter's block, corrected F0 alternates between
  the adult range (~130–170 Hz) and the child range (~200–310 Hz) — e.g.
  the خا clips sit at 143/161/165 Hz and 202/258/267 Hz side by side —
  proving demos and child/chorus repeats are interleaved, but F0 alone
  cannot certify any one clip (chorus blends, borderline voices, octave
  errors).
- **MFCC timbre** against the verified teacher-only Lesson-1 reference:
  only **1 of 194** candidates falls within the teacher's own p90
  self-distance (≤ 27.2), and that candidate is an intro-speech fragment,
  not a letter. Every exact-letter-name candidate sits at distance
  56–123. (Isolated letters differ systematically from continuous lecture
  speech, so the reference cannot certify a clip — and by the same token
  no clip can be cleared by it either.)

No test available in this environment passes even one clip as "the teacher
alone saying exactly this letter."

## 4. Per-letter anchored stretches (Lesson 2, drill region)

Anchors are the teacher's letter mentions in the full-lesson transcript and
the first exact-name candidate of each cluster; several stretches span 2–3
letters because the transcript names only some letters individually. 186 of
the 194 candidates fall in these stretches (8 are intro/comment fragments).

| Stretch | Time (s) | Candidates |
|---|---|---|
| الف | 73.0–93.0 | 14 |
| با | 93.0–100.9 | 4 |
| جیم | 100.9–109.0 | 6 |
| حا | 109.0–112.9 | 3 |
| خا | 112.9–140.6 | 17 |
| دال/ذال | 140.6–157.6 | 9 |
| را | 157.6–169.6 | 8 |
| زا | 169.6–181.4 | 6 |
| سین | 181.4–189.0 | 2 |
| شین | 189.0–195.9 | 4 |
| صاد | 195.9–211.6 | 9 |
| ضاد | 211.6–231.0 | 8 |
| طا | 231.0–254.1 | 13 |
| ظا/عین | 254.1–288.3 | 25 |
| عین/غین | 288.3–303.4 | 10 |
| فا/قاف/کاف/لام | 303.4–315.1 | 7 |
| میم | 315.1–321.0 | 4 |
| نون | 321.0–328.4 | 3 |
| واؤ/ہا | 328.4–347.2 | 15 |
| ہمزہ | 347.2–361.7 | 10 |
| یا | 361.7–378.0 | 9 |

## 5. Conclusion and what would unblock it

**BLOCKED — honestly, not forced.** No clips were produced, nothing was
synthesized, no file names were assigned, and `QAIDA_LETTER_AUDIO` stays
empty: the Madani letters stay silent rather than risk a child's voice or
the wrong letter in a zero-error Quran-teaching app. (The Noorani
takhti-level teacher audio, F92b, is unaffected — it never depended on
per-letter isolation.)

Shortest unblock paths, in order:

1. **Human-ear pass over the candidate table** (`candidates-lesson02.csv`,
   194 rows with exact start/end in lesson-02): a listener who knows the
   teacher's voice picks the first clean solo demonstration per letter —
   one sitting's work — and a second listener confirms each pick before
   any clip is cut, per the zero-error rule.
2. **A solo source:** another recording of the same teacher reading the
   alphabet without classroom response (e.g. a PTV segment or takhti-1
   take without the children), which would make the §3 checks pass
   mechanically.
