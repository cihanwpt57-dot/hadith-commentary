# Processing Log: al-Arbaʿīn an-Nawawiyya (English commentary)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: 28 videos of the UmranTV playlist (yt-dlp, mp3, about 34 h); video 029 is private, one more is hidden.
- Machines: the local GTX 1070 Ti (int8_float32) for 1-18, Kaggle (2 x Tesla T4, float16) for 19-28, because the local GPU was needed for the next series.
- Whisper: faster-whisper large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords, language auto (English lessons with Arabic quotations; with a fixed "en" read Arabic passages were dropped in a test of 2026-11-06).
- Topics and file names (2026-11-29): scripts/lesson_topics.py (DeepSeek on OpenRouter), English file names from the suggested topic, applied with rename_lessons.py; old names in renames.json.

## Timeline
- 2026-11-28 23:33 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 18-18.
- 2026-11-28 23:46 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords, language auto), run nawawi-masood-19-28: lessons 19-28 imported; 1-18 on the local GTX 1070 Ti (int8_float32).
- 2026-11-29 00:00 (local): topics and file names from lesson_topics.py, all 28 lessons renamed.

## Problems and Findings

- Final validate: 28 OK, 0 flagged.
- validate.py first flagged lessons where the .md had about 2 % fewer words than the raw data. False alarm: Whisper splits English spellings of Arabic names ("al-Nawawi", "Al-Shafi'i") into several word tokens. validate.py compares with the segment texts since 2026-11-28.
- 027: the first run had the segment "Fatiha." 6 times; a second run on the local GTX 1070 Ti (int8_float32, 2026-11-29) was merged with merge_whisper.py and consolidated; the merged text was read in samples (no doubled passages, more Arabic quotations in Arabic script).
- Not checked by listening.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4** (float16): 4 lessons, 2026-11-28 to 2026-11-28, mean runtime 7.5 min
- Whisper on **local** (int8_float32): 24 lessons, 2026-11-28 to 2026-12-04, mean runtime 4.6 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 28 transcripts in the text folder, 45 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (merged)`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Whisper (merged)\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 17 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (repaired)`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Whisper (repaired)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 95 min |  | 2026-12-04 06:19, without VAD | 0.7 min | 13150 | 138 | 0.92 | OK |  |  |
| 2 | 62 min |  | 2026-12-04 06:19, without VAD | 0.3 min | 8778 | 141 | 0.92 | OK |  |  |
| 3 | 78 min |  | 2026-11-28 20:57, without VAD | 10.0 min | 10995 | 141 | 0.93 | OK |  |  |
| 4 | 48 min |  | 2026-12-04 06:21, without VAD | 1.6 min | 6463 | 136 | 0.88 | OK |  |  |
| 5 | 87 min |  | 2026-12-04 06:22, without VAD | 0.4 min | 12636 | 145 | 0.93 | OK |  |  |
| 6 | 91 min |  | 2026-11-28 21:27, without VAD | 11.3 min | 12132 | 133 | 0.93 | OK |  |  |
| 7 | 62 min |  | 2026-12-04 06:24, without VAD | 2.6 min | 8654 | 140 | 0.87 | OK |  |  |
| 8 | 93 min |  | 2026-11-28 21:48, without VAD | 12.3 min | 13434 | 145 | 0.94 | OK |  |  |
| 9 | 45 min |  | 2026-12-04 06:27, without VAD | 2.5 min | 6240 | 140 | 0.87 | OK |  |  |
| 10 | 83 min |  | 2026-11-28 22:07, without VAD | 10.9 min | 12206 | 148 | 0.93 | OK |  |  |
| 11 | 62 min |  | 2026-11-28 22:15, without VAD | 8.0 min | 9330 | 151 | 0.94 | OK |  |  |
| 12 | 31 min |  | 2026-11-28 22:19, without VAD | 3.9 min | 4525 | 148 | 0.94 | OK |  |  |
| 13 | 76 min |  | 2026-11-28 22:29, without VAD | 10.0 min | 11421 | 149 | 0.94 | OK |  |  |
| 14 | 86 min |  | 2026-12-04 06:30, without VAD | 3.0 min | 12991 | 151 | 0.94 | OK |  |  |
| 15 | 56 min |  | 2026-12-04 06:38, without VAD | 7.7 min | 8108 | 146 | 0.91 | OK |  |  |
| 16 | 88 min |  | 2026-12-04 06:42, without VAD | 4.7 min | 12959 | 148 | 0.91 | OK |  |  |
| 17 | 73 min |  | 2026-12-04 06:43, without VAD | 0.8 min | 10719 | 147 | 0.93 | OK |  |  |
| 18 | 84 min |  | 2026-12-04 06:44, without VAD | 0.9 min | 11209 | 133 | 0.93 | OK |  |  |
| 19 | 86 min |  | 2026-11-28 22:13, without VAD, kaggle-t4 | 7.7 min | 11399 | 133 | 0.94 | OK |  |  |
| 20 | 82 min |  | 2026-12-04 06:47, without VAD | 1.4 min | 10678 | 130 | 0.93 | OK |  |  |
| 21 | 64 min |  | 2026-12-04 06:48, without VAD | 1.3 min | 9016 | 141 | 0.93 | OK |  |  |
| 22 | 67 min |  | 2026-11-28 22:19, without VAD, kaggle-t4 | 6.3 min | 9752 | 146 | 0.93 | OK |  |  |
| 23 | 80 min |  | 2026-12-04 06:48, without VAD | 0.3 min | 10566 | 132 | 0.93 | OK |  |  |
| 24 | 91 min |  | 2026-11-28 22:28, without VAD, kaggle-t4 | 8.2 min | 12831 | 142 | 0.94 | OK |  |  |
| 25 | 83 min |  | 2026-12-04 06:52, without VAD | 3.1 min | 11379 | 137 | 0.87 | OK |  |  |
| 26 | 66 min |  | 2026-12-04 06:52, without VAD | 0.5 min | 8987 | 137 | 0.94 | OK |  |  |
| 27 | 92 min |  | not recorded | not recorded | 13236 | 144 | 0.93 | OK |  |  |
| 28 | 90 min |  | 2026-11-28 22:41, without VAD, kaggle-t4 | 7.7 min | 12085 | 134 | 0.93 | OK |  |  |
<!-- TABLE END -->

## Language repair (2026-12-04)

Whisper with language auto had written some English passages as an Arabic or Urdu translation. `repair_language.py` (large-v3, local, int8_float32) transcribed them again as English; `review_language.py` then put back the passages where the teacher really read Arabic (the English run had translated or transliterated the reading). Result: 120 passages (76 min) replaced in 16 lessons (1, 2, 4, 5, 7, 9, 14, 15, 16, 17, 18, 20, 21, 23, 25, 26); every passage with its old and new text is in `Whisper\Raw Data\<lesson>.repair.json` (OneDrive). Not listened to.
