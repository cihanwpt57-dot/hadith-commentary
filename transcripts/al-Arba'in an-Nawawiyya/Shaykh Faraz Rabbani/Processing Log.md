# Processing Log: al-Arbaʿīn an-Nawawiyya (English commentary)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: 67 mp3 files of the SeekersGuidance course "Nawawi's 40 Hadith Explained" (about 71 h), moved on 2026-11-29 from `#SEEKERSGUIDANCE` and numbered 001-067 in the order of their course file names.
- Whisper: faster-whisper large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords, language auto, leading silence skipped.
- Machines: the local GTX 1070 Ti (int8_float32) for 1-44, Kaggle (2 x Tesla T4, float16) for 45-67 in three blocks from the end, until the weekly Kaggle quota ran out (2026-11-29 10:48).
- Topics and file names (2026-11-29): scripts/lesson_topics.py (DeepSeek on OpenRouter), English file names with the hadith number from the course file name, applied with rename_lessons.py; old names in renames.json.

## Timeline
- 2026-11-29 09:45 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run faraz-63-67-a: lessons 63-67 imported.
- 2026-11-29 10:09 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run faraz-56-62-b: lessons 56-62 imported.
- 2026-11-29 10:46 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run faraz-45-55-c: lessons 45-55 imported.
- 2026-11-29 15:22 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-67.
- 2026-11-29 15:20 (local): topics and file names, all 67 lessons renamed.

## Problems and Findings

- validate.py: 67 OK, 0 flagged, 0 missing; no second runs needed.
- Not checked by listening.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4** (float16): 14 lessons, 2026-11-29 to 2026-11-29, mean runtime 3.8 min
- Whisper on **local** (int8_float32): 53 lessons, 2026-11-29 to 2026-12-04, mean runtime 4.1 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 67 transcripts in the text folder, 94 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 27 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (repaired)`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Whisper (repaired)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 17 min |  | 2026-11-29 08:33, without VAD | 2.0 min | 2396 | 145 | 0.93 | OK |  |  |
| 2 | 42 min |  | 2026-11-29 08:38, without VAD | 5.3 min | 5713 | 137 | 0.92 | OK |  |  |
| 3 | 109 min |  | 2026-11-29 08:50, without VAD | 11.9 min | 12816 | 117 | 0.93 | OK |  |  |
| 4 | 75 min |  | 2026-12-04 06:55, without VAD | 0.4 min | 9045 | 121 | 0.93 | OK |  |  |
| 5 | 16 min |  | 2026-12-04 06:56, without VAD | 0.1 min | 2000 | 121 | 0.93 | OK |  |  |
| 6 | 61 min |  | 2026-11-29 09:07, without VAD | 7.2 min | 8091 | 133 | 0.92 | OK |  |  |
| 7 | 118 min |  | 2026-11-29 09:21, without VAD | 13.4 min | 15126 | 129 | 0.92 | OK |  |  |
| 8 | 83 min |  | 2026-12-04 06:56, without VAD | 0.7 min | 10275 | 123 | 0.93 | OK |  |  |
| 9 | 68 min |  | 2026-11-29 09:38, without VAD | 8.1 min | 9205 | 134 | 0.93 | OK |  |  |
| 10 | 118 min |  | 2026-12-04 06:57, without VAD | 0.6 min | 14710 | 125 | 0.93 | OK |  |  |
| 11 | 133 min |  | 2026-12-04 06:58, without VAD | 1.3 min | 16570 | 124 | 0.93 | OK |  |  |
| 12 | 49 min |  | 2026-11-29 10:13, without VAD | 6.0 min | 6393 | 132 | 0.92 | OK |  |  |
| 13 | 68 min |  | 2026-11-29 10:25, without VAD | 11.1 min | 11100 | 163 | 0.95 | OK |  |  |
| 14 | 79 min |  | 2026-11-29 10:36, without VAD | 11.2 min | 12508 | 158 | 0.95 | OK |  |  |
| 15 | 102 min |  | 2026-12-04 06:59, without VAD | 1.1 min | 12273 | 120 | 0.94 | OK |  |  |
| 16 | 69 min |  | 2026-12-04 07:00, without VAD | 0.2 min | 7812 | 113 | 0.94 | OK |  |  |
| 17 | 66 min |  | 2026-11-29 11:04, without VAD | 8.2 min | 9420 | 143 | 0.93 | OK |  |  |
| 18 | 33 min |  | 2026-11-29 11:08, without VAD | 3.9 min | 3967 | 120 | 0.94 | OK |  |  |
| 19 | 91 min |  | 2026-12-04 07:00, without VAD | 0.3 min | 11278 | 124 | 0.94 | OK |  |  |
| 20 | 26 min |  | 2026-11-29 11:23, without VAD | 3.3 min | 3451 | 132 | 0.93 | OK |  |  |
| 21 | 65 min |  | 2026-11-29 11:31, without VAD | 7.7 min | 7780 | 120 | 0.94 | OK |  |  |
| 22 | 68 min |  | 2026-11-29 11:38, without VAD | 7.9 min | 9277 | 137 | 0.93 | OK |  |  |
| 23 | 104 min |  | 2026-11-29 11:50, without VAD | 11.6 min | 12012 | 115 | 0.93 | OK |  |  |
| 24 | 46 min |  | 2026-11-29 11:56, without VAD | 5.6 min | 6387 | 140 | 0.94 | OK |  |  |
| 25 | 60 min |  | 2026-11-29 12:03, without VAD | 7.6 min | 7342 | 123 | 0.93 | OK |  |  |
| 26 | 70 min |  | 2026-11-29 12:12, without VAD | 8.6 min | 8758 | 124 | 0.93 | OK |  |  |
| 27 | 106 min |  | 2026-12-04 07:01, without VAD | 0.4 min | 12430 | 118 | 0.94 | OK |  |  |
| 28 | 138 min |  | 2026-12-04 07:02, without VAD | 0.8 min | 18120 | 132 | 0.93 | OK |  |  |
| 29 | 25 min |  | 2026-11-29 12:44, without VAD | 2.8 min | 3122 | 126 | 0.93 | OK |  |  |
| 30 | 113 min |  | 2026-11-29 12:57, without VAD | 13.4 min | 14870 | 131 | 0.94 | OK |  |  |
| 31 | 106 min |  | 2026-12-04 07:03, without VAD | 0.9 min | 13397 | 127 | 0.94 | OK |  |  |
| 32 | 93 min |  | 2026-12-04 07:03, without VAD | 0.3 min | 11504 | 124 | 0.94 | OK |  |  |
| 33 | 54 min |  | 2026-12-04 07:04, without VAD | 0.2 min | 6543 | 122 | 0.94 | OK |  |  |
| 34 | 91 min |  | 2026-12-04 07:04, without VAD | 0.5 min | 11037 | 122 | 0.93 | OK |  |  |
| 35 | 39 min |  | 2026-11-29 14:12, without VAD | 4.6 min | 4831 | 125 | 0.93 | OK |  |  |
| 36 | 29 min |  | 2026-11-29 14:15, without VAD | 3.1 min | 3408 | 119 | 0.95 | OK |  |  |
| 37 | 42 min |  | 2026-11-29 14:20, without VAD | 4.7 min | 4801 | 113 | 0.94 | OK |  |  |
| 38 | 23 min |  | 2026-12-04 07:05, without VAD | 1.0 min | 2387 | 102 | 0.92 | OK |  |  |
| 39 | 76 min |  | 2026-12-04 07:11, without VAD | 5.5 min | 8009 | 106 | 0.91 | OK |  |  |
| 40 | 46 min |  | 2026-12-04 07:13, without VAD | 1.8 min | 5767 | 126 | 0.93 | OK |  |  |
| 41 | 81 min |  | 2026-11-29 15:12, without VAD | 12.9 min | 9633 | 118 | 0.94 | OK |  |  |
| 42 | 22 min |  | 2026-11-29 15:14, without VAD | 2.3 min | 2522 | 113 | 0.94 | OK |  |  |
| 43 | 49 min |  | 2026-11-29 15:20, without VAD | 5.5 min | 6342 | 129 | 0.94 | OK |  |  |
| 44 | 20 min |  | 2026-12-04 07:13, without VAD | 0.1 min | 2215 | 108 | 0.93 | OK |  |  |
| 45 | 81 min |  | 2026-12-04 07:13, without VAD | 0.3 min | 9473 | 118 | 0.93 | OK |  |  |
| 46 | 39 min |  | 2026-11-29 09:15, without VAD, kaggle-t4 | 3.8 min | 5306 | 137 | 0.93 | OK |  |  |
| 47 | 35 min |  | 2026-11-29 09:21, without VAD, kaggle-t4 | 2.6 min | 3731 | 105 | 0.94 | OK |  |  |
| 48 | 49 min |  | 2026-11-29 09:19, without VAD, kaggle-t4 | 4.0 min | 5723 | 118 | 0.93 | OK |  |  |
| 49 | 34 min |  | 2026-11-29 09:23, without VAD, kaggle-t4 | 2.6 min | 3829 | 113 | 0.93 | OK |  |  |
| 50 | 107 min |  | 2026-12-04 07:14, without VAD | 0.3 min | 13579 | 127 | 0.94 | OK |  |  |
| 51 | 14 min |  | 2026-11-29 09:24, without VAD, kaggle-t4 | 1.1 min | 1574 | 115 | 0.94 | OK |  |  |
| 52 | 109 min |  | 2026-12-04 07:21, without VAD | 7.0 min | 11391 | 105 | 0.91 | OK |  |  |
| 53 | 21 min |  | 2026-12-04 07:21, without VAD | 0.1 min | 2333 | 110 | 0.94 | OK |  |  |
| 54 | 93 min |  | 2026-12-04 07:23, without VAD | 2.4 min | 11196 | 120 | 0.93 | OK |  |  |
| 55 | 39 min |  | 2026-11-29 09:29, without VAD, kaggle-t4 | 3.0 min | 4976 | 128 | 0.95 | OK |  |  |
| 56 | 89 min |  | 2026-11-29 08:54, without VAD, kaggle-t4 | 6.8 min | 11096 | 125 | 0.94 | OK |  |  |
| 57 | 11 min |  | 2026-11-29 08:49, without VAD, kaggle-t4 | 1.0 min | 1306 | 124 | 0.96 | OK |  |  |
| 58 | 82 min |  | 2026-11-29 09:01, without VAD, kaggle-t4 | 6.3 min | 9643 | 118 | 0.95 | OK |  |  |
| 59 | 14 min |  | 2026-12-04 07:23, without VAD | 0.1 min | 1509 | 104 | 0.94 | OK |  |  |
| 60 | 38 min |  | 2026-11-29 09:04, without VAD, kaggle-t4 | 3.0 min | 4477 | 117 | 0.93 | OK |  |  |
| 61 | 68 min |  | 2026-11-29 08:55, without VAD, kaggle-t4 | 5.8 min | 9406 | 139 | 0.94 | OK |  |  |
| 62 | 65 min |  | 2026-11-29 09:09, without VAD, kaggle-t4 | 5.2 min | 7921 | 122 | 0.94 | OK |  |  |
| 63 | 50 min |  | 2026-11-29 08:36, without VAD, kaggle-t4 | 4.6 min | 6406 | 129 | 0.93 | OK |  |  |
| 64 | 75 min |  | 2026-12-04 07:24, without VAD | 0.6 min | 9336 | 124 | 0.94 | OK |  |  |
| 65 | 46 min |  | 2026-12-04 07:25, without VAD | 0.5 min | 5582 | 122 | 0.94 | OK |  |  |
| 66 | 59 min |  | 2026-12-04 07:26, without VAD | 0.7 min | 6988 | 118 | 0.95 | OK |  |  |
| 67 | 45 min |  | 2026-11-29 08:44, without VAD, kaggle-t4 | 4.0 min | 5943 | 132 | 0.95 | OK |  |  |
<!-- TABLE END -->

## Language repair (2026-12-04)

Whisper with language auto had written some English passages as an Arabic or Urdu translation. `repair_language.py` (large-v3, local, int8_float32) transcribed them again as English; `review_language.py` then put back the passages where the teacher really read Arabic (the English run had translated or transliterated the reading). Result: 105 passages (53 min) replaced in 27 lessons (4, 5, 8, 10, 11, 15, 16, 19, 27, 28, 31, 32, 33, 34, 38, 39, 40, 44, 45, 50, 52, 53, 54, 59, 64, 65, 66); every passage with its old and new text is in `Whisper\Raw Data\<lesson>.repair.json` (OneDrive). Not listened to.
