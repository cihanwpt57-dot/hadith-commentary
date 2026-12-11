# Processing Log: al-Arbaʿīn an-Nawawiyya (English commentary)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: 42 videos of the YouTube playlist (yt-dlp, mp3, about 37 h); the playlist starts with hadith 2, see overview.json notes.
- Machine: the local GTX 1070 Ti (int8_float32) for all 42 lessons.
- Whisper: faster-whisper large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords, language auto (English lessons with Arabic quotations; with a fixed "en" read Arabic passages were dropped in a test of 2026-11-06).
- Topics and file names (2026-11-29): scripts/lesson_topics.py (DeepSeek on OpenRouter), English file names from the suggested topic, applied with rename_lessons.py; old names in renames.json.

## Timeline
- 2026-11-28 20:25 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-42.
- 2026-11-29 00:00 (local): topics and file names from lesson_topics.py, all 42 lessons renamed.

## Problems and Findings

- Final validate: 42 OK, 0 flagged.
- validate.py first flagged lessons where the .md had about 2 % fewer words than the raw data. False alarm: Whisper splits English spellings of Arabic names ("al-Nawawi", "Al-Shafi'i") into several word tokens. validate.py compares with the segment texts since 2026-11-28.
- 037 (Hadith 38): language auto wrote Arabic translations of English speech in several places (12 words without duration at 53.7 min). A float16 second run did the same at other places, and its merge kept English and Arabic for the same passages (+10 % words); both are kept in OneDrive under Transcripts\Whisper (not used). A third run with language fixed to "en" (local, 2026-11-29, WHISPER_LANGUAGE=en, OneDrive Transcripts\Whisper (en)) kept the Arabic quotations in Arabic script and wrote the explanation in English. The transcript is now the first run with 25 passages replaced by the en run: every Arabic-dominant segment whose time in the en run is English (at least 5 Latin words, little Arabic), 114 segments (837 words) out, 98 segments (1,104 words) in; list in OneDrive Transcripts\Whisper\Raw Data\<stem>.repair.json, the first raw data in Whisper (original). Qur'an and hadith quotations stayed (checked); four short translated passages remain (about 25.1, 45.8, 55.6, 57.3 min). validate: OK.
- Not checked by listening.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 42 lessons, 2026-11-28 to 2026-12-04, mean runtime 2.0 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 42 transcripts in the text folder, 77 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (en)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (en)\Raw Data`)
- `Whisper (not used)`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Whisper (not used)\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 37 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (repaired)`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Whisper (repaired)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 45 min |  | 2026-12-04 05:38, without VAD | 2.3 min | 5950 | 131 | 0.90 | OK |  |  |
| 2 | 34 min |  | 2026-12-04 05:39, without VAD | 0.9 min | 4508 | 134 | 0.91 | OK |  |  |
| 3 | 36 min |  | 2026-12-04 05:40, without VAD | 1.8 min | 4446 | 122 | 0.91 | OK |  |  |
| 4 | 38 min |  | 2026-12-04 05:43, without VAD | 2.2 min | 4993 | 131 | 0.91 | OK |  |  |
| 5 | 41 min |  | 2026-11-28 15:52, without VAD | 4.3 min | 5041 | 123 | 0.91 | OK |  |  |
| 6 | 31 min |  | 2026-12-04 05:43, without VAD | 0.5 min | 3924 | 126 | 0.90 | OK |  |  |
| 7 | 45 min |  | 2026-12-04 05:45, without VAD | 1.5 min | 5685 | 127 | 0.90 | OK |  |  |
| 8 | 51 min |  | 2026-12-04 05:47, without VAD | 2.2 min | 6645 | 130 | 0.90 | OK |  |  |
| 9 | 42 min |  | 2026-12-04 05:47, without VAD | 0.5 min | 5314 | 128 | 0.91 | OK |  |  |
| 10 | 55 min |  | 2026-11-28 16:24, without VAD | 6.0 min | 6662 | 120 | 0.90 | OK |  |  |
| 11 | 56 min |  | 2026-12-04 05:49, without VAD | 1.7 min | 7278 | 130 | 0.91 | OK |  |  |
| 12 | 60 min |  | 2026-12-04 05:52, without VAD | 3.1 min | 7052 | 118 | 0.86 | OK |  |  |
| 13 | 55 min |  | 2026-12-04 05:53, without VAD | 1.2 min | 6463 | 117 | 0.89 | OK |  |  |
| 14 | 35 min |  | 2026-12-04 05:55, without VAD | 1.2 min | 4265 | 122 | 0.89 | OK |  |  |
| 15 | 68 min |  | 2026-11-28 17:03, without VAD | 8.0 min | 8114 | 120 | 0.88 | OK |  |  |
| 16 | 55 min |  | 2026-12-04 05:55, without VAD | 0.4 min | 6594 | 121 | 0.88 | OK |  |  |
| 17 | 57 min |  | 2026-12-04 05:56, without VAD | 1.0 min | 7133 | 124 | 0.89 | OK |  |  |
| 18 | 42 min |  | 2026-12-04 05:57, without VAD | 0.9 min | 4616 | 110 | 0.87 | OK |  |  |
| 19 | 24 min |  | 2026-11-28 17:25, without VAD | 3.0 min | 2180 | 91 | 0.77 | OK |  |  |
| 20 | 45 min |  | 2026-12-04 05:59, without VAD | 1.4 min | 4974 | 111 | 0.88 | OK |  |  |
| 21 | 37 min |  | 2026-12-04 05:59, without VAD | 0.6 min | 4391 | 119 | 0.89 | OK |  |  |
| 22 | 67 min |  | 2026-11-28 17:44, without VAD | 8.2 min | 8289 | 124 | 0.90 | OK |  |  |
| 23 | 51 min |  | 2026-11-28 17:50, without VAD | 6.2 min | 6258 | 122 | 0.88 | OK |  |  |
| 24 | 59 min |  | 2026-12-04 06:01, without VAD | 0.5 min | 7400 | 126 | 0.89 | OK |  |  |
| 25 | 59 min |  | 2026-12-04 06:01, without VAD | 0.6 min | 7444 | 127 | 0.91 | OK |  |  |
| 26 | 62 min |  | 2026-12-04 06:02, without VAD | 0.8 min | 7556 | 122 | 0.92 | OK |  |  |
| 27 | 43 min |  | 2026-12-04 06:02, without VAD | 0.3 min | 5534 | 128 | 0.92 | OK |  |  |
| 28 | 80 min |  | 2026-12-04 06:04, without VAD | 1.4 min | 10523 | 131 | 0.92 | OK |  |  |
| 29 | 69 min |  | 2026-12-04 06:04, without VAD | 0.6 min | 8461 | 122 | 0.90 | OK |  |  |
| 30 | 62 min |  | 2026-12-04 06:05, without VAD | 1.0 min | 7275 | 118 | 0.93 | OK |  |  |
| 31 | 63 min |  | 2026-12-04 06:06, without VAD | 0.7 min | 7794 | 123 | 0.92 | OK |  |  |
| 32 | 48 min |  | 2026-12-04 06:07, without VAD | 0.9 min | 5831 | 120 | 0.87 | OK |  |  |
| 33 | 61 min |  | 2026-12-04 06:09, without VAD | 2.3 min | 7398 | 121 | 0.86 | OK |  |  |
| 34 | 50 min |  | 2026-11-28 19:16, without VAD | 6.1 min | 6699 | 133 | 0.91 | OK |  |  |
| 35 | 43 min |  | 2026-12-04 06:11, without VAD | 1.1 min | 5423 | 126 | 0.91 | OK |  |  |
| 36 | 61 min |  | 2026-12-04 06:12, without VAD | 1.3 min | 7776 | 128 | 0.92 | OK |  |  |
| 37 | 61 min |  | 2026-12-04 06:12, without VAD | 0.5 min | 7327 | 119 | 0.91 | OK |  |  |
| 38 | 56 min |  | 2026-12-04 06:13, without VAD | 0.7 min | 6592 | 118 | 0.93 | OK |  |  |
| 39 | 74 min |  | 2026-12-04 06:15, without VAD | 1.4 min | 9381 | 126 | 0.94 | OK |  |  |
| 40 | 63 min |  | 2026-12-04 06:15, without VAD | 0.7 min | 7610 | 121 | 0.92 | OK |  |  |
| 41 | 64 min |  | 2026-12-04 06:17, without VAD | 1.7 min | 8228 | 128 | 0.93 | OK |  |  |
| 42 | 77 min |  | 2026-12-04 06:18, without VAD | 1.1 min | 9056 | 118 | 0.93 | OK |  |  |
<!-- TABLE END -->

## Language repair (2026-12-04)

Whisper with language auto had written some English passages as an Arabic or Urdu translation. `repair_language.py` (large-v3, local, int8_float32) transcribed them again as English; `review_language.py` then put back the passages where the teacher really read Arabic (the English run had translated or transliterated the reading). Result: 161 passages (85 min) replaced in 35 lessons (1, 2, 3, 4, 6, 7, 8, 9, 11, 12, 13, 14, 16, 17, 18, 20, 21, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 35, 36, 37, 38, 39, 40, 41, 42); every passage with its old and new text is in `Whisper\Raw Data\<lesson>.repair.json` (OneDrive). Not listened to.
