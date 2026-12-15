# Processing Log: Sharḥ al-Muwaṭṭaʾ, Kitāb al-Jāmiʿ

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: 33 videos of the playlist (yt-dlp, mp3), the teacher's own series on Kitāb al-Jāmiʿ with its own numbering.
- Whisper: faster-whisper large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords, language ar.
- Machine: Kaggle (2 x Tesla T4, float16) for all 33 lessons; lesson 3 had a second run with int8_float16, merged with merge_whisper.py and made the transcript with consolidate_whisper.py.
- Topics and file names (2026-11-29): scripts/lesson_topics.py (DeepSeek on OpenRouter), applied with rename_lessons.py; old names in renames.json.

## Timeline
- 2026-11-29 00:55 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run jami-1-33-a: lessons 1-33 imported.
- 2026-11-29 01:05 (local): int8_float16 second run of lesson 3 (Kaggle, jami-2nd-i8), merged and consolidated; topics and file names, all 33 lessons renamed.
- 2026-11-29 04:07 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-33.
- 2026-12-13 00:38 (local): Whisper locally (GTX 1070 Ti, int8_float32, large-v3, no VAD), new lessons 34-36 of the ongoing series: all imported.

## Problems and Findings

- validate.py flagged 3 (a 1-word loop 10x at 30.3 min). The second run had no loop; after the merge: 33 OK, 0 flagged.
- Not checked by listening.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4** (float16): 32 lessons, 2026-11-28 to 2026-11-28, mean runtime 6.2 min
- Whisper on **kaggle-t4** (int8_float16): 1 lessons, 2026-11-29 to 2026-11-29, mean runtime 9.3 min
- Whisper on **local** (int8_float32): 3 lessons, 2026-12-12 to 2026-12-12, mean runtime 8.0 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 36 transcripts in the text folder, 36 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (merged)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (merged)\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 38 min |  | 2026-11-28 22:06, without VAD, kaggle-t4 | 6.8 min | 3750 | 99 | 0.95 | OK |  |  |
| 2 | 34 min |  | 2026-11-28 22:05, without VAD, kaggle-t4 | 6.0 min | 3591 | 105 | 0.95 | OK |  |  |
| 3 | 43 min |  | not recorded | not recorded | 4776 | 111 | 0.94 | OK |  |  |
| 4 | 32 min |  | 2026-11-28 22:10, without VAD, kaggle-t4 | 5.0 min | 3133 | 98 | 0.94 | OK |  |  |
| 5 | 39 min |  | 2026-11-28 22:23, without VAD, kaggle-t4 | 6.9 min | 4038 | 103 | 0.94 | OK |  |  |
| 6 | 44 min |  | 2026-11-28 22:17, without VAD, kaggle-t4 | 6.7 min | 4528 | 102 | 0.94 | OK |  |  |
| 7 | 45 min |  | 2026-11-28 22:30, without VAD, kaggle-t4 | 6.8 min | 4757 | 105 | 0.94 | OK |  |  |
| 8 | 41 min |  | 2026-11-28 22:24, without VAD, kaggle-t4 | 7.2 min | 4449 | 107 | 0.94 | OK |  |  |
| 9 | 43 min |  | 2026-11-28 22:36, without VAD, kaggle-t4 | 6.2 min | 4231 | 99 | 0.93 | OK |  |  |
| 10 | 37 min |  | 2026-11-28 22:30, without VAD, kaggle-t4 | 6.1 min | 4021 | 108 | 0.93 | OK |  |  |
| 11 | 43 min |  | 2026-11-28 22:43, without VAD, kaggle-t4 | 6.3 min | 4192 | 97 | 0.93 | OK |  |  |
| 12 | 41 min |  | 2026-11-28 22:35, without VAD, kaggle-t4 | 5.0 min | 3916 | 95 | 0.96 | OK |  |  |
| 13 | 38 min |  | 2026-11-28 22:49, without VAD, kaggle-t4 | 6.9 min | 4081 | 107 | 0.94 | OK |  |  |
| 14 | 34 min |  | 2026-11-28 22:40, without VAD, kaggle-t4 | 5.2 min | 3723 | 111 | 0.94 | OK |  |  |
| 15 | 35 min |  | 2026-11-28 22:57, without VAD, kaggle-t4 | 7.3 min | 3838 | 111 | 0.95 | OK |  |  |
| 16 | 35 min |  | 2026-11-28 22:46, without VAD, kaggle-t4 | 5.9 min | 3705 | 106 | 0.95 | OK |  |  |
| 17 | 39 min |  | 2026-11-28 23:06, without VAD, kaggle-t4 | 8.8 min | 4232 | 109 | 0.95 | OK |  |  |
| 18 | 38 min |  | 2026-11-28 22:52, without VAD, kaggle-t4 | 5.8 min | 3790 | 100 | 0.95 | OK |  |  |
| 19 | 41 min |  | 2026-11-28 23:12, without VAD, kaggle-t4 | 6.1 min | 4212 | 102 | 0.94 | OK |  |  |
| 20 | 41 min |  | 2026-11-28 23:00, without VAD, kaggle-t4 | 7.5 min | 4371 | 108 | 0.95 | OK |  |  |
| 21 | 42 min |  | 2026-11-28 23:18, without VAD, kaggle-t4 | 6.8 min | 4310 | 102 | 0.94 | OK |  |  |
| 22 | 28 min |  | 2026-11-28 23:05, without VAD, kaggle-t4 | 5.3 min | 2989 | 107 | 0.95 | OK |  |  |
| 23 | 39 min |  | 2026-11-28 23:25, without VAD, kaggle-t4 | 6.6 min | 3966 | 102 | 0.94 | OK |  |  |
| 24 | 44 min |  | 2026-11-28 23:11, without VAD, kaggle-t4 | 6.0 min | 4647 | 106 | 0.95 | OK |  |  |
| 25 | 39 min |  | 2026-11-28 23:32, without VAD, kaggle-t4 | 6.6 min | 4163 | 106 | 0.94 | OK |  |  |
| 26 | 46 min |  | 2026-11-28 23:18, without VAD, kaggle-t4 | 6.8 min | 4917 | 107 | 0.94 | OK |  |  |
| 27 | 40 min |  | 2026-11-28 23:39, without VAD, kaggle-t4 | 7.4 min | 4151 | 103 | 0.94 | OK |  |  |
| 28 | 36 min |  | 2026-11-28 23:23, without VAD, kaggle-t4 | 5.0 min | 3671 | 102 | 0.93 | OK |  |  |
| 29 | 33 min |  | 2026-11-28 23:44, without VAD, kaggle-t4 | 5.3 min | 3519 | 108 | 0.94 | OK |  |  |
| 30 | 36 min |  | 2026-11-28 23:27, without VAD, kaggle-t4 | 4.2 min | 3475 | 96 | 0.94 | OK |  |  |
| 31 | 32 min |  | 2026-11-28 23:49, without VAD, kaggle-t4 | 5.0 min | 3408 | 107 | 0.95 | OK |  |  |
| 32 | 35 min |  | 2026-11-28 23:33, without VAD, kaggle-t4 | 6.4 min | 3881 | 111 | 0.93 | OK |  |  |
| 33 | 27 min |  | 2026-11-28 23:53, without VAD, kaggle-t4 | 4.0 min | 2701 | 98 | 0.94 | OK |  |  |
| 34 | 35 min |  | 2026-12-12 22:47, without VAD | 5.9 min | 3413 | 98 | 0.95 | OK |  |  |
| 35 | 42 min |  | 2026-12-12 22:56, without VAD | 8.5 min | 4374 | 105 | 0.93 | OK |  |  |
| 36 | 41 min |  | 2026-12-12 23:05, without VAD | 9.5 min | 3674 | 89 | 0.93 | OK |  |  |
<!-- TABLE END -->
