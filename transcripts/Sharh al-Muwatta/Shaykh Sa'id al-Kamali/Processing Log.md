# Processing Log: Sharḥ al-Muwaṭṭaʾ (Imām Mālik)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: 372 lessons, about 264 h of audio (yt-dlp, mp3; 195-372 from the teacher's own channel, 1-194 from other uploaders, see overview.json notes and lesson_to_video.json in OneDrive).
- Whisper: faster-whisper large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords, language ar.
- Machines: Kaggle (2 x Tesla T4, float16) for 1-114, 122-130, 151-264, 271-280; the local GTX 1070 Ti (int8_float32) for 115-121, 131-150, 265-270, 281-372. runs.jsonl records the machine of every lesson. The local GPU took lessons from the end of Kaggle blocks while Kaggle kernels hung in QUEUED for up to 4 h (2026-11-28); where both machines ran a lesson, the transcript that arrived first was kept and the other import was skipped.
- Second runs: the 10 lessons flagged by validate.py ran again on Kaggle with the other compute type (int8_float16 for Kaggle first runs, float16 for local first runs), were merged word by word with merge_whisper.py and made the lesson's transcript with consolidate_whisper.py (Whisper/Raw Data/versions.json, *.merge.json).
- Topics and file names (2026-11-28): scripts/lesson_topics.py (DeepSeek on OpenRouter), applied with rename_lessons.py; old names in renames.json.

## Timeline
- 2026-11-28 05:03 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muw-151-188-b: lessons 151-188 imported.
- 2026-11-28 05:19 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muw-1-38-a: lessons 1-38 imported.
- 2026-11-28 07:25 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 301-372.
- 2026-11-28 07:30 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muw-39-76-a: lessons 39-76 imported.
- 2026-11-28 07:43 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muw-189-226-b: lessons 189-226 imported.
- 2026-11-28 09:53 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muw-227-264-b: lessons 227-264 imported.
- 2026-11-28 10:31 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 281-300.
- 2026-11-28 11:46 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muw-77-114-a: lessons 77-114 imported.
- 2026-11-28 13:25 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 131-150.
- 2026-11-28 15:07 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muw-265-300-b: lessons 265-300 imported.
- 2026-11-28 16:57 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muw-115-150-a: lessons 115-150 imported.
- 2026-11-28 21:45 (local): float16 second runs of 265, 351 on Kaggle (muw-2nd-f16), merged and consolidated.
- 2026-11-28 22:45 (local): int8_float16 second runs of 123, 153, 160, 195, 201, 209, 254, 260 on Kaggle (muw-2nd-i8b), merged and consolidated.
- 2026-11-28 23:00 (local): topics and file names from lesson_topics.py, all 372 lessons renamed.

## Problems and Findings

- validate.py flagged 10 of 372 lessons. After the second runs and merge: 369 OK, 3 flagged, 0 missing.
- 123, 201, 260, 265 were false alarms: the "6-word loop" was the phrase "رسول الله صلى الله عليه وسلم" (55-79 times per lesson). validate.py leaves that phrase out since 2026-11-28.
- 160, 195, 254 (short loops, a few Latin-script words) are clean after the merge.
- Still flagged, checked: 153 is digital silence (-91 dB) from about 14-20 min to the end in the only upload found (channel Khalid ash-Shamri); Whisper wrote "شكرا للمشاهدة" and "اشتركوا في القناة" into the silence. 209: "لا لا لا ..." at 26.4 min is really said. 351: poor audio in the explanations, both runs garbled there (29 words per minute); the hadith readings are fine.
- 351, third attempt (2026-11-29, Talip): Jais-ASR on modal.com (L4, jais_run.py, chunks of at most 30 s from the Whisper segments, 192 s, a few cents). Worse than Whisper in the explanations: repetition loops ("ومن أهل بيتى" about 20 times, "اللّهمّ آمين" 5 times), 11 of 90 chunks refused, 3 truncated. The audio level is normal (mean -21 to -26 dB), so the problem is something else in the sound (not listened to). Not used; the output is kept in OneDrive under Transcripts\Jais-ASR (not used). Whisper stays the transcript.
- Invented one-line fillers ("اشتركوا في القناة") remain at the start or end of some lessons, as in other series.
- Not checked by listening.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4** (float16): 241 lessons, 2026-11-28 to 2026-11-28, mean runtime 6.6 min
- Whisper on **kaggle-t4** (int8_float16): 8 lessons, 2026-11-28 to 2026-11-28, mean runtime 6.3 min
- Whisper on **local** (int8_float32): 123 lessons, 2026-11-27 to 2026-11-28, mean runtime 8.2 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Kitab al-Jami`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Kitab al-Jami\Raw Data`)
- `Whisper`: 372 transcripts in the text folder, 372 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (merged)`: 0 transcripts in the text folder, 10 raw data files in OneDrive (`Transcripts\Whisper (merged)\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 10 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 10 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 48 min |  | 2026-11-28 02:01, without VAD, kaggle-t4 | 7.8 min | 4662 | 97 | 0.97 | OK |  |  |
| 2 | 49 min |  | 2026-11-28 02:01, without VAD, kaggle-t4 | 7.2 min | 5111 | 104 | 0.97 | OK |  |  |
| 3 | 52 min |  | 2026-11-28 02:09, without VAD, kaggle-t4 | 7.7 min | 5293 | 101 | 0.97 | OK |  |  |
| 4 | 54 min |  | 2026-11-28 02:09, without VAD, kaggle-t4 | 8.7 min | 5426 | 101 | 0.96 | OK |  |  |
| 5 | 53 min |  | 2026-11-28 02:17, without VAD, kaggle-t4 | 8.2 min | 5381 | 102 | 0.97 | OK |  |  |
| 6 | 51 min |  | 2026-11-28 02:15, without VAD, kaggle-t4 | 6.2 min | 5355 | 105 | 0.97 | OK |  |  |
| 7 | 47 min |  | 2026-11-28 02:25, without VAD, kaggle-t4 | 7.8 min | 4955 | 107 | 0.97 | OK |  |  |
| 8 | 31 min |  | 2026-11-28 02:20, without VAD, kaggle-t4 | 5.0 min | 3102 | 99 | 0.97 | OK |  |  |
| 9 | 51 min |  | 2026-11-28 02:33, without VAD, kaggle-t4 | 8.4 min | 4877 | 96 | 0.97 | OK |  |  |
| 10 | 50 min |  | 2026-11-28 02:28, without VAD, kaggle-t4 | 7.6 min | 4992 | 100 | 0.96 | OK |  |  |
| 11 | 51 min |  | 2026-11-28 02:42, without VAD, kaggle-t4 | 8.3 min | 5246 | 102 | 0.96 | OK |  |  |
| 12 | 52 min |  | 2026-11-28 02:36, without VAD, kaggle-t4 | 7.6 min | 5598 | 107 | 0.97 | OK |  |  |
| 13 | 55 min |  | 2026-11-28 02:51, without VAD, kaggle-t4 | 9.3 min | 5713 | 105 | 0.97 | OK |  |  |
| 14 | 53 min |  | 2026-11-28 02:45, without VAD, kaggle-t4 | 9.6 min | 5657 | 106 | 0.97 | OK |  |  |
| 15 | 47 min |  | 2026-11-28 02:57, without VAD, kaggle-t4 | 6.4 min | 5036 | 106 | 0.97 | OK |  |  |
| 16 | 50 min |  | 2026-11-28 02:53, without VAD, kaggle-t4 | 7.4 min | 5345 | 107 | 0.97 | OK |  |  |
| 17 | 52 min |  | 2026-11-28 03:05, without VAD, kaggle-t4 | 7.2 min | 5585 | 107 | 0.96 | OK |  |  |
| 18 | 52 min |  | 2026-11-28 02:59, without VAD, kaggle-t4 | 6.7 min | 5312 | 101 | 0.96 | OK |  |  |
| 19 | 52 min |  | 2026-11-28 03:12, without VAD, kaggle-t4 | 7.8 min | 5397 | 103 | 0.95 | OK |  |  |
| 20 | 51 min |  | 2026-11-28 03:07, without VAD, kaggle-t4 | 7.6 min | 5191 | 101 | 0.96 | OK |  |  |
| 21 | 48 min |  | 2026-11-28 03:18, without VAD, kaggle-t4 | 6.1 min | 4681 | 98 | 0.97 | OK |  |  |
| 22 | 49 min |  | 2026-11-28 03:15, without VAD, kaggle-t4 | 8.5 min | 5317 | 110 | 0.96 | OK |  |  |
| 23 | 42 min |  | 2026-11-28 03:25, without VAD, kaggle-t4 | 6.6 min | 4387 | 105 | 0.96 | OK |  |  |
| 24 | 48 min |  | 2026-11-28 03:23, without VAD, kaggle-t4 | 7.6 min | 4974 | 104 | 0.97 | OK |  |  |
| 25 | 47 min |  | 2026-11-28 03:33, without VAD, kaggle-t4 | 7.8 min | 4997 | 106 | 0.96 | OK |  |  |
| 26 | 52 min |  | 2026-11-28 03:32, without VAD, kaggle-t4 | 8.8 min | 5601 | 107 | 0.96 | OK |  |  |
| 27 | 47 min |  | 2026-11-28 03:40, without VAD, kaggle-t4 | 7.1 min | 4792 | 101 | 0.97 | OK |  |  |
| 28 | 47 min |  | 2026-11-28 03:40, without VAD, kaggle-t4 | 8.0 min | 5120 | 108 | 0.96 | OK |  |  |
| 29 | 47 min |  | 2026-11-28 03:49, without VAD, kaggle-t4 | 8.5 min | 4945 | 105 | 0.96 | OK |  |  |
| 30 | 49 min |  | 2026-11-28 03:48, without VAD, kaggle-t4 | 7.7 min | 5079 | 104 | 0.96 | OK |  |  |
| 31 | 50 min |  | 2026-11-28 03:57, without VAD, kaggle-t4 | 8.9 min | 5228 | 105 | 0.95 | OK |  |  |
| 32 | 44 min |  | 2026-11-28 03:54, without VAD, kaggle-t4 | 6.5 min | 4516 | 103 | 0.96 | OK |  |  |
| 33 | 44 min |  | 2026-11-28 04:04, without VAD, kaggle-t4 | 7.0 min | 4401 | 101 | 0.95 | OK |  |  |
| 34 | 46 min |  | 2026-11-28 04:01, without VAD, kaggle-t4 | 6.9 min | 4601 | 100 | 0.95 | OK |  |  |
| 35 | 45 min |  | 2026-11-28 04:11, without VAD, kaggle-t4 | 7.0 min | 4727 | 104 | 0.97 | OK |  |  |
| 36 | 39 min |  | 2026-11-28 04:07, without VAD, kaggle-t4 | 6.5 min | 3881 | 99 | 0.95 | OK |  |  |
| 37 | 45 min |  | 2026-11-28 04:18, without VAD, kaggle-t4 | 6.2 min | 4622 | 103 | 0.96 | OK |  |  |
| 38 | 46 min |  | 2026-11-28 04:14, without VAD, kaggle-t4 | 6.7 min | 4590 | 101 | 0.96 | OK |  |  |
| 39 | 44 min |  | 2026-11-28 04:29, without VAD, kaggle-t4 | 5.7 min | 4303 | 98 | 0.95 | OK |  |  |
| 40 | 45 min |  | 2026-11-28 04:29, without VAD, kaggle-t4 | 6.5 min | 4095 | 91 | 0.95 | OK |  |  |
| 41 | 46 min |  | 2026-11-28 04:35, without VAD, kaggle-t4 | 6.2 min | 4448 | 97 | 0.96 | OK |  |  |
| 42 | 40 min |  | 2026-11-28 04:35, without VAD, kaggle-t4 | 5.3 min | 4125 | 103 | 0.96 | OK |  |  |
| 43 | 46 min |  | 2026-11-28 04:41, without VAD, kaggle-t4 | 6.2 min | 4640 | 101 | 0.96 | OK |  |  |
| 44 | 43 min |  | 2026-11-28 04:41, without VAD, kaggle-t4 | 6.1 min | 4166 | 97 | 0.95 | OK |  |  |
| 45 | 48 min |  | 2026-11-28 04:47, without VAD, kaggle-t4 | 5.9 min | 4668 | 98 | 0.96 | OK |  |  |
| 46 | 39 min |  | 2026-11-28 04:47, without VAD, kaggle-t4 | 6.2 min | 3913 | 101 | 0.97 | OK |  |  |
| 47 | 49 min |  | 2026-11-28 04:54, without VAD, kaggle-t4 | 6.8 min | 4921 | 101 | 0.96 | OK |  |  |
| 48 | 46 min |  | 2026-11-28 04:55, without VAD, kaggle-t4 | 7.5 min | 4681 | 101 | 0.95 | OK |  |  |
| 49 | 44 min |  | 2026-11-28 05:01, without VAD, kaggle-t4 | 7.2 min | 4378 | 100 | 0.96 | OK |  |  |
| 50 | 46 min |  | 2026-11-28 05:00, without VAD, kaggle-t4 | 5.6 min | 4482 | 97 | 0.95 | OK |  |  |
| 51 | 47 min |  | 2026-11-28 05:08, without VAD, kaggle-t4 | 6.8 min | 4541 | 96 | 0.96 | OK |  |  |
| 52 | 43 min |  | 2026-11-28 05:06, without VAD, kaggle-t4 | 6.0 min | 4177 | 98 | 0.96 | OK |  |  |
| 53 | 42 min |  | 2026-11-28 05:14, without VAD, kaggle-t4 | 6.0 min | 4133 | 98 | 0.96 | OK |  |  |
| 54 | 36 min |  | 2026-11-28 05:11, without VAD, kaggle-t4 | 5.0 min | 3565 | 98 | 0.96 | OK |  |  |
| 55 | 46 min |  | 2026-11-28 05:20, without VAD, kaggle-t4 | 6.1 min | 4503 | 99 | 0.94 | OK |  |  |
| 56 | 45 min |  | 2026-11-28 05:18, without VAD, kaggle-t4 | 6.4 min | 4308 | 97 | 0.95 | OK |  |  |
| 57 | 45 min |  | 2026-11-28 05:26, without VAD, kaggle-t4 | 6.1 min | 4396 | 99 | 0.96 | OK |  |  |
| 58 | 45 min |  | 2026-11-28 05:24, without VAD, kaggle-t4 | 6.8 min | 4388 | 97 | 0.96 | OK |  |  |
| 59 | 47 min |  | 2026-11-28 05:34, without VAD, kaggle-t4 | 8.3 min | 4429 | 95 | 0.95 | OK |  |  |
| 60 | 44 min |  | 2026-11-28 05:30, without VAD, kaggle-t4 | 5.8 min | 4358 | 99 | 0.95 | OK |  |  |
| 61 | 43 min |  | 2026-11-28 05:42, without VAD, kaggle-t4 | 7.6 min | 4322 | 101 | 0.95 | OK |  |  |
| 62 | 44 min |  | 2026-11-28 05:36, without VAD, kaggle-t4 | 6.2 min | 4433 | 101 | 0.96 | OK |  |  |
| 63 | 47 min |  | 2026-11-28 05:48, without VAD, kaggle-t4 | 6.6 min | 4819 | 103 | 0.96 | OK |  |  |
| 64 | 44 min |  | 2026-11-28 05:43, without VAD, kaggle-t4 | 7.0 min | 4494 | 103 | 0.96 | OK |  |  |
| 65 | 42 min |  | 2026-11-28 05:55, without VAD, kaggle-t4 | 7.0 min | 4279 | 102 | 0.94 | OK |  |  |
| 66 | 43 min |  | 2026-11-28 05:49, without VAD, kaggle-t4 | 5.9 min | 4093 | 96 | 0.95 | OK |  |  |
| 67 | 39 min |  | 2026-11-28 06:01, without VAD, kaggle-t4 | 5.3 min | 3931 | 100 | 0.96 | OK |  |  |
| 68 | 41 min |  | 2026-11-28 05:55, without VAD, kaggle-t4 | 6.1 min | 4198 | 101 | 0.95 | OK |  |  |
| 69 | 45 min |  | 2026-11-28 06:07, without VAD, kaggle-t4 | 6.8 min | 4814 | 107 | 0.94 | OK |  |  |
| 70 | 45 min |  | 2026-11-28 06:03, without VAD, kaggle-t4 | 7.5 min | 4528 | 100 | 0.95 | OK |  |  |
| 71 | 44 min |  | 2026-11-28 06:14, without VAD, kaggle-t4 | 6.4 min | 4117 | 95 | 0.96 | OK |  |  |
| 72 | 43 min |  | 2026-11-28 06:11, without VAD, kaggle-t4 | 8.5 min | 4427 | 102 | 0.97 | OK |  |  |
| 73 | 40 min |  | 2026-11-28 06:21, without VAD, kaggle-t4 | 7.2 min | 4099 | 102 | 0.95 | OK |  |  |
| 74 | 43 min |  | 2026-11-28 06:18, without VAD, kaggle-t4 | 6.5 min | 4503 | 105 | 0.95 | OK |  |  |
| 75 | 41 min |  | 2026-11-28 06:28, without VAD, kaggle-t4 | 6.7 min | 3975 | 98 | 0.93 | OK |  |  |
| 76 | 45 min |  | 2026-11-28 06:25, without VAD, kaggle-t4 | 7.4 min | 4404 | 97 | 0.96 | OK |  |  |
| 77 | 42 min |  | 2026-11-28 08:47, without VAD, kaggle-t4 | 6.7 min | 4376 | 104 | 0.96 | OK |  |  |
| 78 | 36 min |  | 2026-11-28 08:45, without VAD, kaggle-t4 | 4.9 min | 3442 | 95 | 0.96 | OK |  |  |
| 79 | 44 min |  | 2026-11-28 08:54, without VAD, kaggle-t4 | 6.8 min | 4314 | 97 | 0.96 | OK |  |  |
| 80 | 41 min |  | 2026-11-28 08:53, without VAD, kaggle-t4 | 7.8 min | 4366 | 106 | 0.96 | OK |  |  |
| 81 | 42 min |  | 2026-11-28 09:00, without VAD, kaggle-t4 | 5.6 min | 4208 | 101 | 0.96 | OK |  |  |
| 82 | 41 min |  | 2026-11-28 08:59, without VAD, kaggle-t4 | 5.8 min | 4066 | 99 | 0.95 | OK |  |  |
| 83 | 40 min |  | 2026-11-28 09:05, without VAD, kaggle-t4 | 5.1 min | 3918 | 98 | 0.96 | OK |  |  |
| 84 | 37 min |  | 2026-11-28 09:04, without VAD, kaggle-t4 | 4.9 min | 3658 | 99 | 0.94 | OK |  |  |
| 85 | 40 min |  | 2026-11-28 09:10, without VAD, kaggle-t4 | 5.7 min | 3995 | 100 | 0.95 | OK |  |  |
| 86 | 40 min |  | 2026-11-28 09:10, without VAD, kaggle-t4 | 6.2 min | 4098 | 103 | 0.95 | OK |  |  |
| 87 | 42 min |  | 2026-11-28 09:17, without VAD, kaggle-t4 | 6.4 min | 4366 | 105 | 0.96 | OK |  |  |
| 88 | 33 min |  | 2026-11-28 09:14, without VAD, kaggle-t4 | 3.9 min | 3194 | 97 | 0.97 | OK |  |  |
| 89 | 43 min |  | 2026-11-28 09:24, without VAD, kaggle-t4 | 7.0 min | 4600 | 106 | 0.95 | OK |  |  |
| 90 | 40 min |  | 2026-11-28 09:20, without VAD, kaggle-t4 | 6.4 min | 4052 | 100 | 0.96 | OK |  |  |
| 91 | 44 min |  | 2026-11-28 09:29, without VAD, kaggle-t4 | 5.6 min | 4214 | 96 | 0.96 | OK |  |  |
| 92 | 42 min |  | 2026-11-28 09:26, without VAD, kaggle-t4 | 6.0 min | 3997 | 96 | 0.96 | OK |  |  |
| 93 | 45 min |  | 2026-11-28 09:36, without VAD, kaggle-t4 | 6.4 min | 4568 | 101 | 0.96 | OK |  |  |
| 94 | 45 min |  | 2026-11-28 09:33, without VAD, kaggle-t4 | 6.9 min | 4748 | 106 | 0.96 | OK |  |  |
| 95 | 43 min |  | 2026-11-28 09:42, without VAD, kaggle-t4 | 6.4 min | 4292 | 101 | 0.96 | OK |  |  |
| 96 | 42 min |  | 2026-11-28 09:40, without VAD, kaggle-t4 | 6.5 min | 4190 | 101 | 0.95 | OK |  |  |
| 97 | 43 min |  | 2026-11-28 09:49, without VAD, kaggle-t4 | 6.9 min | 4480 | 105 | 0.96 | OK |  |  |
| 98 | 44 min |  | 2026-11-28 09:46, without VAD, kaggle-t4 | 6.1 min | 4273 | 96 | 0.96 | OK |  |  |
| 99 | 34 min |  | 2026-11-28 09:54, without VAD, kaggle-t4 | 4.5 min | 3374 | 101 | 0.96 | OK |  |  |
| 100 | 40 min |  | 2026-11-28 09:53, without VAD, kaggle-t4 | 7.2 min | 4386 | 111 | 0.96 | OK |  |  |
| 101 | 42 min |  | 2026-11-28 10:00, without VAD, kaggle-t4 | 6.3 min | 3915 | 93 | 0.95 | OK |  |  |
| 102 | 45 min |  | 2026-11-28 10:00, without VAD, kaggle-t4 | 6.5 min | 4441 | 98 | 0.96 | OK |  |  |
| 103 | 44 min |  | 2026-11-28 10:07, without VAD, kaggle-t4 | 7.3 min | 4559 | 103 | 0.96 | OK |  |  |
| 104 | 47 min |  | 2026-11-28 10:06, without VAD, kaggle-t4 | 6.4 min | 4244 | 91 | 0.95 | OK |  |  |
| 105 | 45 min |  | 2026-11-28 10:13, without VAD, kaggle-t4 | 6.1 min | 4326 | 95 | 0.96 | OK |  |  |
| 106 | 45 min |  | 2026-11-28 10:14, without VAD, kaggle-t4 | 7.9 min | 4433 | 99 | 0.95 | OK |  |  |
| 107 | 43 min |  | 2026-11-28 10:20, without VAD, kaggle-t4 | 6.7 min | 4555 | 106 | 0.95 | OK |  |  |
| 108 | 46 min |  | 2026-11-28 10:21, without VAD, kaggle-t4 | 7.1 min | 4337 | 95 | 0.96 | OK |  |  |
| 109 | 42 min |  | 2026-11-28 10:27, without VAD, kaggle-t4 | 6.9 min | 4419 | 104 | 0.96 | OK |  |  |
| 110 | 44 min |  | 2026-11-28 10:27, without VAD, kaggle-t4 | 6.1 min | 4542 | 103 | 0.96 | OK |  |  |
| 111 | 45 min |  | 2026-11-28 10:33, without VAD, kaggle-t4 | 6.6 min | 4568 | 101 | 0.96 | OK |  |  |
| 112 | 46 min |  | 2026-11-28 10:36, without VAD, kaggle-t4 | 8.8 min | 4606 | 101 | 0.96 | OK |  |  |
| 113 | 41 min |  | 2026-11-28 10:39, without VAD, kaggle-t4 | 5.7 min | 3930 | 96 | 0.97 | OK |  |  |
| 114 | 44 min |  | 2026-11-28 10:44, without VAD, kaggle-t4 | 7.9 min | 4428 | 100 | 0.96 | OK |  |  |
| 115 | 44 min |  | 2026-11-28 14:31, without VAD | 9.9 min | 4251 | 98 | 0.95 | OK |  |  |
| 116 | 41 min |  | 2026-11-28 14:39, without VAD | 8.0 min | 4299 | 105 | 0.96 | OK |  |  |
| 117 | 43 min |  | 2026-11-28 14:48, without VAD | 9.0 min | 4308 | 101 | 0.95 | OK |  |  |
| 118 | 39 min |  | 2026-11-28 14:56, without VAD | 7.5 min | 3746 | 95 | 0.97 | OK |  |  |
| 119 | 41 min |  | 2026-11-28 15:03, without VAD | 7.6 min | 4173 | 102 | 0.96 | OK |  |  |
| 120 | 43 min |  | 2026-11-28 15:12, without VAD | 8.2 min | 4385 | 102 | 0.96 | OK |  |  |
| 121 | 39 min |  | 2026-11-28 15:17, without VAD | 5.6 min | 3534 | 91 | 0.97 | OK |  |  |
| 122 | 41 min |  | 2026-11-28 14:51, without VAD, kaggle-t4 | 7.4 min | 4181 | 101 | 0.95 | OK |  |  |
| 123 | 42 min |  | not recorded | not recorded | 4541 | 109 | 0.97 | OK |  |  |
| 124 | 38 min |  | 2026-11-28 14:57, without VAD, kaggle-t4 | 5.7 min | 3753 | 99 | 0.97 | OK |  |  |
| 125 | 33 min |  | 2026-11-28 15:02, without VAD, kaggle-t4 | 5.4 min | 3233 | 97 | 0.96 | OK |  |  |
| 126 | 41 min |  | 2026-11-28 15:03, without VAD, kaggle-t4 | 6.3 min | 4101 | 101 | 0.96 | OK |  |  |
| 127 | 39 min |  | 2026-11-28 15:10, without VAD, kaggle-t4 | 7.8 min | 3938 | 100 | 0.96 | OK |  |  |
| 128 | 44 min |  | 2026-11-28 15:09, without VAD, kaggle-t4 | 5.3 min | 4278 | 97 | 0.96 | OK |  |  |
| 129 | 45 min |  | 2026-11-28 15:15, without VAD, kaggle-t4 | 5.3 min | 4328 | 97 | 0.95 | OK |  |  |
| 130 | 43 min |  | 2026-11-28 15:15, without VAD, kaggle-t4 | 6.4 min | 4388 | 102 | 0.96 | OK |  |  |
| 131 | 39 min |  | 2026-11-28 10:39, without VAD | 8.0 min | 4130 | 107 | 0.97 | OK |  |  |
| 132 | 42 min |  | 2026-11-28 10:47, without VAD | 7.6 min | 4333 | 103 | 0.97 | OK |  |  |
| 133 | 47 min |  | 2026-11-28 10:56, without VAD | 9.2 min | 5045 | 107 | 0.95 | OK |  |  |
| 134 | 41 min |  | 2026-11-28 11:05, without VAD | 8.5 min | 4387 | 107 | 0.96 | OK |  |  |
| 135 | 43 min |  | 2026-11-28 11:16, without VAD | 11.5 min | 4322 | 100 | 0.96 | OK |  |  |
| 136 | 38 min |  | 2026-11-28 11:26, without VAD | 10.1 min | 3937 | 104 | 0.95 | OK |  |  |
| 137 | 43 min |  | 2026-11-28 11:36, without VAD | 9.6 min | 4394 | 103 | 0.96 | OK |  |  |
| 138 | 40 min |  | 2026-11-28 11:44, without VAD | 7.9 min | 3996 | 101 | 0.94 | OK |  |  |
| 139 | 41 min |  | 2026-11-28 11:51, without VAD | 7.7 min | 4189 | 103 | 0.95 | OK |  |  |
| 140 | 39 min |  | 2026-11-28 12:00, without VAD | 8.9 min | 4102 | 104 | 0.95 | OK |  |  |
| 141 | 46 min |  | 2026-11-28 12:10, without VAD | 9.7 min | 4726 | 102 | 0.95 | OK |  |  |
| 142 | 37 min |  | 2026-11-28 12:17, without VAD | 6.5 min | 3802 | 102 | 0.95 | OK |  |  |
| 143 | 36 min |  | 2026-11-28 12:24, without VAD | 7.9 min | 3801 | 104 | 0.96 | OK |  |  |
| 144 | 41 min |  | 2026-11-28 12:33, without VAD | 8.5 min | 4227 | 102 | 0.95 | OK |  |  |
| 145 | 45 min |  | 2026-11-28 12:40, without VAD | 6.8 min | 4355 | 98 | 0.96 | OK |  |  |
| 146 | 43 min |  | 2026-11-28 12:46, without VAD | 6.6 min | 4309 | 100 | 0.94 | OK |  |  |
| 147 | 48 min |  | 2026-11-28 12:58, without VAD | 11.6 min | 4846 | 101 | 0.95 | OK |  |  |
| 148 | 41 min |  | 2026-11-28 13:06, without VAD | 8.3 min | 4113 | 101 | 0.94 | OK |  |  |
| 149 | 44 min |  | 2026-11-28 13:18, without VAD | 11.5 min | 4527 | 104 | 0.94 | OK |  |  |
| 150 | 41 min |  | 2026-11-28 13:25, without VAD | 7.3 min | 4258 | 103 | 0.94 | OK |  |  |
| 151 | 45 min |  | 2026-11-28 02:04, without VAD, kaggle-t4 | 5.8 min | 4436 | 99 | 0.94 | OK |  |  |
| 152 | 41 min |  | 2026-11-28 02:04, without VAD, kaggle-t4 | 6.2 min | 4048 | 99 | 0.94 | OK |  |  |
| 153 | 40 min |  | not recorded | not recorded | 1389 | 35 | 0.96 | FLAGGED: only 35 words per min; gap of 2.0 min; 3-word loop 34x at 39.9 min; loop: 6-word phrase 33x |  |  |
| 154 | 41 min |  | 2026-11-28 02:09, without VAD, kaggle-t4 | 5.4 min | 4058 | 98 | 0.93 | OK |  |  |
| 155 | 38 min |  | 2026-11-28 02:11, without VAD, kaggle-t4 | 5.0 min | 3502 | 93 | 0.95 | OK |  |  |
| 156 | 38 min |  | 2026-11-28 02:16, without VAD, kaggle-t4 | 6.5 min | 3774 | 98 | 0.95 | OK |  |  |
| 157 | 39 min |  | 2026-11-28 02:16, without VAD, kaggle-t4 | 5.1 min | 3777 | 98 | 0.95 | OK |  |  |
| 158 | 41 min |  | 2026-11-28 02:23, without VAD, kaggle-t4 | 7.0 min | 3999 | 98 | 0.95 | OK |  |  |
| 159 | 38 min |  | 2026-11-28 02:22, without VAD, kaggle-t4 | 6.0 min | 3849 | 102 | 0.95 | OK |  |  |
| 160 | 38 min |  | not recorded | not recorded | 3900 | 104 | 0.96 | OK |  |  |
| 161 | 35 min |  | 2026-11-28 02:28, without VAD, kaggle-t4 | 6.3 min | 3648 | 106 | 0.96 | OK |  |  |
| 162 | 36 min |  | 2026-11-28 02:34, without VAD, kaggle-t4 | 5.1 min | 3628 | 102 | 0.96 | OK |  |  |
| 163 | 43 min |  | 2026-11-28 02:34, without VAD, kaggle-t4 | 5.5 min | 4167 | 96 | 0.96 | OK |  |  |
| 164 | 40 min |  | 2026-11-28 02:41, without VAD, kaggle-t4 | 6.6 min | 4014 | 99 | 0.95 | OK |  |  |
| 165 | 36 min |  | 2026-11-28 02:39, without VAD, kaggle-t4 | 5.8 min | 3699 | 104 | 0.97 | OK |  |  |
| 166 | 42 min |  | 2026-11-28 02:49, without VAD, kaggle-t4 | 8.7 min | 4348 | 104 | 0.95 | OK |  |  |
| 167 | 40 min |  | 2026-11-28 02:47, without VAD, kaggle-t4 | 7.1 min | 4270 | 106 | 0.95 | OK |  |  |
| 168 | 39 min |  | 2026-11-28 02:56, without VAD, kaggle-t4 | 7.3 min | 3916 | 99 | 0.96 | OK |  |  |
| 169 | 40 min |  | 2026-11-28 02:52, without VAD, kaggle-t4 | 5.9 min | 4161 | 105 | 0.95 | OK |  |  |
| 170 | 37 min |  | 2026-11-28 03:03, without VAD, kaggle-t4 | 6.3 min | 3776 | 101 | 0.96 | OK |  |  |
| 171 | 41 min |  | 2026-11-28 02:58, without VAD, kaggle-t4 | 5.5 min | 4149 | 102 | 0.96 | OK |  |  |
| 172 | 41 min |  | 2026-11-28 03:11, without VAD, kaggle-t4 | 8.1 min | 3851 | 94 | 0.95 | OK |  |  |
| 173 | 48 min |  | 2026-11-28 03:06, without VAD, kaggle-t4 | 7.8 min | 4781 | 99 | 0.94 | OK |  |  |
| 174 | 45 min |  | 2026-11-28 03:18, without VAD, kaggle-t4 | 6.9 min | 4393 | 97 | 0.95 | OK |  |  |
| 175 | 40 min |  | 2026-11-28 03:13, without VAD, kaggle-t4 | 7.7 min | 4276 | 107 | 0.96 | OK |  |  |
| 176 | 42 min |  | 2026-11-28 03:26, without VAD, kaggle-t4 | 8.1 min | 4454 | 107 | 0.96 | OK |  |  |
| 177 | 36 min |  | 2026-11-28 03:20, without VAD, kaggle-t4 | 6.4 min | 3678 | 101 | 0.95 | OK |  |  |
| 178 | 43 min |  | 2026-11-28 03:32, without VAD, kaggle-t4 | 5.8 min | 4011 | 93 | 0.94 | OK |  |  |
| 179 | 41 min |  | 2026-11-28 03:25, without VAD, kaggle-t4 | 5.6 min | 4190 | 102 | 0.96 | OK |  |  |
| 180 | 38 min |  | 2026-11-28 03:37, without VAD, kaggle-t4 | 5.3 min | 3827 | 101 | 0.96 | OK |  |  |
| 181 | 32 min |  | 2026-11-28 03:32, without VAD, kaggle-t4 | 6.2 min | 3502 | 109 | 0.96 | OK |  |  |
| 182 | 45 min |  | 2026-11-28 03:43, without VAD, kaggle-t4 | 6.0 min | 4230 | 93 | 0.95 | OK |  |  |
| 183 | 41 min |  | 2026-11-28 03:39, without VAD, kaggle-t4 | 7.1 min | 4055 | 98 | 0.95 | OK |  |  |
| 184 | 44 min |  | 2026-11-28 03:50, without VAD, kaggle-t4 | 7.1 min | 4513 | 102 | 0.95 | OK |  |  |
| 185 | 40 min |  | 2026-11-28 03:46, without VAD, kaggle-t4 | 7.0 min | 4136 | 103 | 0.95 | OK |  |  |
| 186 | 40 min |  | 2026-11-28 03:55, without VAD, kaggle-t4 | 5.4 min | 3805 | 96 | 0.94 | OK |  |  |
| 187 | 39 min |  | 2026-11-28 03:50, without VAD, kaggle-t4 | 4.6 min | 3821 | 98 | 0.94 | OK |  |  |
| 188 | 38 min |  | 2026-11-28 04:01, without VAD, kaggle-t4 | 5.6 min | 3700 | 98 | 0.95 | OK |  |  |
| 189 | 38 min |  | 2026-11-28 04:46, without VAD, kaggle-t4 | 6.7 min | 3955 | 105 | 0.96 | OK |  |  |
| 190 | 41 min |  | 2026-11-28 04:45, without VAD, kaggle-t4 | 5.8 min | 4065 | 99 | 0.96 | OK |  |  |
| 191 | 43 min |  | 2026-11-28 04:52, without VAD, kaggle-t4 | 6.5 min | 4373 | 102 | 0.95 | OK |  |  |
| 192 | 40 min |  | 2026-11-28 04:51, without VAD, kaggle-t4 | 6.3 min | 3841 | 97 | 0.95 | OK |  |  |
| 193 | 42 min |  | 2026-11-28 04:58, without VAD, kaggle-t4 | 6.1 min | 4047 | 96 | 0.95 | OK |  |  |
| 194 | 44 min |  | 2026-11-28 04:59, without VAD, kaggle-t4 | 8.1 min | 4239 | 96 | 0.94 | OK |  |  |
| 195 | 57 min |  | not recorded | not recorded | 5419 | 95 | 0.95 | OK |  |  |
| 196 | 29 min |  | 2026-11-28 05:05, without VAD, kaggle-t4 | 5.6 min | 2820 | 97 | 0.96 | OK |  |  |
| 197 | 55 min |  | 2026-11-28 05:16, without VAD, kaggle-t4 | 7.9 min | 5098 | 93 | 0.95 | OK |  |  |
| 198 | 45 min |  | 2026-11-28 05:12, without VAD, kaggle-t4 | 7.5 min | 4474 | 100 | 0.95 | OK |  |  |
| 199 | 54 min |  | 2026-11-28 05:23, without VAD, kaggle-t4 | 7.3 min | 5088 | 94 | 0.96 | OK |  |  |
| 200 | 49 min |  | 2026-11-28 05:18, without VAD, kaggle-t4 | 5.6 min | 4038 | 83 | 0.95 | OK |  |  |
| 201 | 42 min |  | not recorded | not recorded | 4078 | 97 | 0.96 | OK |  |  |
| 202 | 41 min |  | 2026-11-28 05:24, without VAD, kaggle-t4 | 5.7 min | 3946 | 97 | 0.96 | OK |  |  |
| 203 | 48 min |  | 2026-11-28 05:36, without VAD, kaggle-t4 | 6.5 min | 4386 | 92 | 0.96 | OK |  |  |
| 204 | 38 min |  | 2026-11-28 05:29, without VAD, kaggle-t4 | 5.9 min | 3560 | 94 | 0.96 | OK |  |  |
| 205 | 50 min |  | 2026-11-28 05:43, without VAD, kaggle-t4 | 7.6 min | 4927 | 98 | 0.97 | OK |  |  |
| 206 | 58 min |  | 2026-11-28 05:38, without VAD, kaggle-t4 | 8.3 min | 5743 | 99 | 0.95 | OK |  |  |
| 207 | 44 min |  | 2026-11-28 05:51, without VAD, kaggle-t4 | 7.5 min | 4402 | 100 | 0.97 | OK |  |  |
| 208 | 39 min |  | 2026-11-28 05:44, without VAD, kaggle-t4 | 6.5 min | 3812 | 98 | 0.97 | OK |  |  |
| 209 | 47 min |  | not recorded | not recorded | 4745 | 101 | 0.96 | FLAGGED: 1-word loop 7x at 26.4 min |  |  |
| 210 | 55 min |  | 2026-11-28 05:51, without VAD, kaggle-t4 | 6.8 min | 4981 | 91 | 0.97 | OK |  |  |
| 211 | 52 min |  | 2026-11-28 06:05, without VAD, kaggle-t4 | 7.1 min | 4980 | 96 | 0.95 | OK |  |  |
| 212 | 42 min |  | 2026-11-28 05:57, without VAD, kaggle-t4 | 5.8 min | 3922 | 92 | 0.96 | OK |  |  |
| 213 | 46 min |  | 2026-11-28 06:12, without VAD, kaggle-t4 | 6.2 min | 4183 | 92 | 0.95 | OK |  |  |
| 214 | 50 min |  | 2026-11-28 06:05, without VAD, kaggle-t4 | 8.2 min | 4834 | 96 | 0.96 | OK |  |  |
| 215 | 39 min |  | 2026-11-28 06:17, without VAD, kaggle-t4 | 5.0 min | 3697 | 94 | 0.95 | OK |  |  |
| 216 | 41 min |  | 2026-11-28 06:10, without VAD, kaggle-t4 | 4.9 min | 3717 | 92 | 0.96 | OK |  |  |
| 217 | 45 min |  | 2026-11-28 06:22, without VAD, kaggle-t4 | 5.1 min | 4281 | 95 | 0.97 | OK |  |  |
| 218 | 38 min |  | 2026-11-28 06:16, without VAD, kaggle-t4 | 6.3 min | 3597 | 95 | 0.96 | OK |  |  |
| 219 | 32 min |  | 2026-11-28 06:26, without VAD, kaggle-t4 | 4.1 min | 2958 | 92 | 0.95 | OK |  |  |
| 220 | 48 min |  | 2026-11-28 06:25, without VAD, kaggle-t4 | 8.3 min | 4889 | 102 | 0.95 | OK |  |  |
| 221 | 34 min |  | 2026-11-28 06:31, without VAD, kaggle-t4 | 4.9 min | 3431 | 100 | 0.97 | OK |  |  |
| 222 | 34 min |  | 2026-11-28 06:29, without VAD, kaggle-t4 | 4.4 min | 3104 | 92 | 0.96 | OK |  |  |
| 223 | 42 min |  | 2026-11-28 06:38, without VAD, kaggle-t4 | 7.4 min | 4123 | 98 | 0.96 | OK |  |  |
| 224 | 30 min |  | 2026-11-28 06:34, without VAD, kaggle-t4 | 4.4 min | 2852 | 95 | 0.96 | OK |  |  |
| 225 | 30 min |  | 2026-11-28 06:42, without VAD, kaggle-t4 | 3.9 min | 2868 | 94 | 0.96 | OK |  |  |
| 226 | 43 min |  | 2026-11-28 06:40, without VAD, kaggle-t4 | 6.4 min | 3914 | 91 | 0.96 | OK |  |  |
| 227 | 44 min |  | 2026-11-28 06:57, without VAD, kaggle-t4 | 9.5 min | 4489 | 101 | 0.96 | OK |  |  |
| 228 | 43 min |  | 2026-11-28 06:54, without VAD, kaggle-t4 | 7.1 min | 4078 | 94 | 0.96 | OK |  |  |
| 229 | 42 min |  | 2026-11-28 07:03, without VAD, kaggle-t4 | 5.7 min | 3936 | 94 | 0.97 | OK |  |  |
| 230 | 34 min |  | 2026-11-28 06:59, without VAD, kaggle-t4 | 4.9 min | 3190 | 93 | 0.95 | OK |  |  |
| 231 | 54 min |  | 2026-11-28 07:11, without VAD, kaggle-t4 | 8.8 min | 5326 | 98 | 0.96 | OK |  |  |
| 232 | 37 min |  | 2026-11-28 07:05, without VAD, kaggle-t4 | 5.2 min | 3593 | 97 | 0.97 | OK |  |  |
| 233 | 40 min |  | 2026-11-28 07:18, without VAD, kaggle-t4 | 6.7 min | 3776 | 93 | 0.95 | OK |  |  |
| 234 | 36 min |  | 2026-11-28 07:11, without VAD, kaggle-t4 | 6.9 min | 3651 | 101 | 0.96 | OK |  |  |
| 235 | 40 min |  | 2026-11-28 07:24, without VAD, kaggle-t4 | 5.5 min | 3904 | 97 | 0.97 | OK |  |  |
| 236 | 39 min |  | 2026-11-28 07:17, without VAD, kaggle-t4 | 5.7 min | 3457 | 89 | 0.96 | OK |  |  |
| 237 | 43 min |  | 2026-11-28 07:31, without VAD, kaggle-t4 | 7.1 min | 4236 | 98 | 0.96 | OK |  |  |
| 238 | 48 min |  | 2026-11-28 07:24, without VAD, kaggle-t4 | 7.3 min | 4450 | 92 | 0.96 | OK |  |  |
| 239 | 44 min |  | 2026-11-28 07:37, without VAD, kaggle-t4 | 6.3 min | 4420 | 101 | 0.96 | OK |  |  |
| 240 | 37 min |  | 2026-11-28 07:30, without VAD, kaggle-t4 | 5.3 min | 3613 | 97 | 0.96 | OK |  |  |
| 241 | 39 min |  | 2026-11-28 07:45, without VAD, kaggle-t4 | 7.7 min | 3991 | 102 | 0.96 | OK |  |  |
| 242 | 58 min |  | 2026-11-28 07:39, without VAD, kaggle-t4 | 9.6 min | 6026 | 104 | 0.95 | OK |  |  |
| 243 | 25 min |  | 2026-11-28 07:48, without VAD, kaggle-t4 | 2.9 min | 2214 | 87 | 0.97 | OK |  |  |
| 244 | 37 min |  | 2026-11-28 07:46, without VAD, kaggle-t4 | 6.3 min | 3720 | 100 | 0.96 | OK |  |  |
| 245 | 33 min |  | 2026-11-28 07:52, without VAD, kaggle-t4 | 4.5 min | 3242 | 98 | 0.96 | OK |  |  |
| 246 | 41 min |  | 2026-11-28 07:51, without VAD, kaggle-t4 | 4.9 min | 3785 | 92 | 0.95 | OK |  |  |
| 247 | 39 min |  | 2026-11-28 07:58, without VAD, kaggle-t4 | 6.0 min | 3986 | 103 | 0.96 | OK |  |  |
| 248 | 42 min |  | 2026-11-28 07:57, without VAD, kaggle-t4 | 6.4 min | 4133 | 99 | 0.96 | OK |  |  |
| 249 | 28 min |  | 2026-11-28 08:02, without VAD, kaggle-t4 | 4.0 min | 2662 | 96 | 0.96 | OK |  |  |
| 250 | 34 min |  | 2026-11-28 08:03, without VAD, kaggle-t4 | 5.6 min | 3181 | 92 | 0.94 | OK |  |  |
| 251 | 41 min |  | 2026-11-28 08:07, without VAD, kaggle-t4 | 5.2 min | 3705 | 91 | 0.96 | OK |  |  |
| 252 | 40 min |  | 2026-11-28 08:10, without VAD, kaggle-t4 | 7.0 min | 4064 | 101 | 0.96 | OK |  |  |
| 253 | 38 min |  | 2026-11-28 08:13, without VAD, kaggle-t4 | 5.8 min | 3681 | 97 | 0.95 | OK |  |  |
| 254 | 40 min |  | not recorded | not recorded | 3951 | 98 | 0.96 | OK |  |  |
| 255 | 37 min |  | 2026-11-28 08:17, without VAD, kaggle-t4 | 4.1 min | 3432 | 94 | 0.96 | OK |  |  |
| 256 | 37 min |  | 2026-11-28 08:20, without VAD, kaggle-t4 | 5.0 min | 3721 | 101 | 0.96 | OK |  |  |
| 257 | 34 min |  | 2026-11-28 08:24, without VAD, kaggle-t4 | 6.2 min | 3695 | 107 | 0.97 | OK |  |  |
| 258 | 51 min |  | 2026-11-28 08:29, without VAD, kaggle-t4 | 8.6 min | 5159 | 100 | 0.96 | OK |  |  |
| 259 | 52 min |  | 2026-11-28 08:31, without VAD, kaggle-t4 | 7.7 min | 4984 | 96 | 0.95 | OK |  |  |
| 260 | 36 min |  | not recorded | not recorded | 3556 | 99 | 0.97 | OK |  |  |
| 261 | 52 min |  | 2026-11-28 08:39, without VAD, kaggle-t4 | 7.8 min | 5487 | 105 | 0.95 | OK |  |  |
| 262 | 49 min |  | 2026-11-28 08:42, without VAD, kaggle-t4 | 7.1 min | 5009 | 102 | 0.93 | OK |  |  |
| 263 | 46 min |  | 2026-11-28 08:46, without VAD, kaggle-t4 | 7.2 min | 4713 | 101 | 0.95 | OK |  |  |
| 264 | 48 min |  | 2026-11-28 08:50, without VAD, kaggle-t4 | 8.1 min | 4715 | 98 | 0.94 | OK |  |  |
| 265 | 45 min |  | not recorded | not recorded | 4672 | 103 | 0.94 | OK |  |  |
| 266 | 49 min |  | 2026-11-28 13:45, without VAD | 10.1 min | 4815 | 98 | 0.90 | OK |  |  |
| 267 | 40 min |  | 2026-11-28 13:55, without VAD | 10.0 min | 4038 | 101 | 0.95 | OK |  |  |
| 268 | 43 min |  | 2026-11-28 14:02, without VAD | 7.4 min | 4167 | 96 | 0.94 | OK |  |  |
| 269 | 40 min |  | 2026-11-28 14:09, without VAD | 7.0 min | 3922 | 98 | 0.94 | OK |  |  |
| 270 | 33 min |  | 2026-11-28 14:16, without VAD | 7.6 min | 3081 | 92 | 0.95 | OK |  |  |
| 271 | 53 min |  | 2026-11-28 13:21, without VAD, kaggle-t4 | 7.8 min | 4689 | 88 | 0.95 | OK |  |  |
| 272 | 39 min |  | 2026-11-28 13:19, without VAD, kaggle-t4 | 5.4 min | 3542 | 91 | 0.94 | OK |  |  |
| 273 | 44 min |  | 2026-11-28 13:28, without VAD, kaggle-t4 | 7.1 min | 4295 | 97 | 0.94 | OK |  |  |
| 274 | 40 min |  | 2026-11-28 13:26, without VAD, kaggle-t4 | 7.4 min | 4162 | 104 | 0.95 | OK |  |  |
| 275 | 37 min |  | 2026-11-28 13:34, without VAD, kaggle-t4 | 5.3 min | 3775 | 102 | 0.94 | OK |  |  |
| 276 | 43 min |  | 2026-11-28 13:33, without VAD, kaggle-t4 | 7.2 min | 4256 | 99 | 0.94 | OK |  |  |
| 277 | 47 min |  | 2026-11-28 13:42, without VAD, kaggle-t4 | 8.9 min | 4658 | 100 | 0.96 | OK |  |  |
| 278 | 43 min |  | 2026-11-28 13:40, without VAD, kaggle-t4 | 7.2 min | 3974 | 93 | 0.95 | OK |  |  |
| 279 | 42 min |  | 2026-11-28 13:47, without VAD, kaggle-t4 | 5.0 min | 3782 | 89 | 0.96 | OK |  |  |
| 280 | 31 min |  | 2026-11-28 13:46, without VAD, kaggle-t4 | 5.2 min | 2939 | 95 | 0.96 | OK |  |  |
| 281 | 35 min |  | 2026-11-28 07:32, without VAD | 5.6 min | 3159 | 91 | 0.94 | OK |  |  |
| 282 | 39 min |  | 2026-11-28 07:41, without VAD | 9.8 min | 3774 | 96 | 0.95 | OK |  |  |
| 283 | 39 min |  | 2026-11-28 07:47, without VAD | 6.0 min | 3609 | 92 | 0.95 | OK |  |  |
| 284 | 45 min |  | 2026-11-28 07:56, without VAD | 8.9 min | 4245 | 94 | 0.95 | OK |  |  |
| 285 | 39 min |  | 2026-11-28 08:03, without VAD | 7.0 min | 3798 | 98 | 0.94 | OK |  |  |
| 286 | 38 min |  | 2026-11-28 08:12, without VAD | 8.9 min | 3780 | 99 | 0.95 | OK |  |  |
| 287 | 45 min |  | 2026-11-28 08:22, without VAD | 9.8 min | 4523 | 101 | 0.95 | OK |  |  |
| 288 | 50 min |  | 2026-11-28 08:36, without VAD | 13.8 min | 5236 | 104 | 0.94 | OK |  |  |
| 289 | 51 min |  | 2026-11-28 08:47, without VAD | 11.4 min | 4978 | 98 | 0.92 | OK |  |  |
| 290 | 46 min |  | 2026-11-28 08:57, without VAD | 9.8 min | 4597 | 99 | 0.94 | OK |  |  |
| 291 | 55 min |  | 2026-11-28 09:07, without VAD | 10.1 min | 5230 | 95 | 0.93 | OK |  |  |
| 292 | 51 min |  | 2026-11-28 09:17, without VAD | 9.6 min | 4892 | 97 | 0.94 | OK |  |  |
| 293 | 51 min |  | 2026-11-28 09:25, without VAD | 7.9 min | 5025 | 99 | 0.94 | OK |  |  |
| 294 | 52 min |  | 2026-11-28 09:36, without VAD | 11.8 min | 5160 | 100 | 0.94 | OK |  |  |
| 295 | 61 min |  | 2026-11-28 09:47, without VAD | 10.9 min | 6042 | 99 | 0.93 | OK |  |  |
| 296 | 40 min |  | 2026-11-28 09:55, without VAD | 7.4 min | 3896 | 97 | 0.93 | OK |  |  |
| 297 | 47 min |  | 2026-11-28 10:03, without VAD | 8.6 min | 4574 | 97 | 0.92 | OK |  |  |
| 298 | 38 min |  | 2026-11-28 10:10, without VAD | 6.6 min | 3467 | 91 | 0.95 | OK |  |  |
| 299 | 42 min |  | 2026-11-28 10:18, without VAD | 8.1 min | 4114 | 98 | 0.95 | OK |  |  |
| 300 | 49 min |  | 2026-11-28 10:31, without VAD | 12.5 min | 4837 | 99 | 0.95 | OK |  |  |
| 301 | 40 min |  | 2026-11-27 21:36, without VAD | 7.1 min | 3854 | 96 | 0.94 | OK |  |  |
| 302 | 55 min |  | 2026-11-27 21:45, without VAD | 8.2 min | 5091 | 93 | 0.93 | OK |  |  |
| 303 | 52 min |  | 2026-11-27 22:13, without VAD | 11.0 min | 4941 | 94 | 0.93 | OK |  |  |
| 304 | 50 min |  | 2026-11-27 22:25, without VAD | 12.2 min | 4877 | 97 | 0.94 | OK |  |  |
| 305 | 55 min |  | 2026-11-27 22:36, without VAD | 11.6 min | 5315 | 96 | 0.89 | OK |  |  |
| 306 | 47 min |  | 2026-11-27 22:47, without VAD | 10.6 min | 4551 | 97 | 0.93 | OK |  |  |
| 307 | 39 min |  | 2026-11-27 22:55, without VAD | 8.1 min | 3747 | 95 | 0.94 | OK |  |  |
| 308 | 48 min |  | 2026-11-27 23:03, without VAD | 8.4 min | 4714 | 98 | 0.93 | OK |  |  |
| 309 | 48 min |  | 2026-11-27 23:12, without VAD | 8.7 min | 4772 | 100 | 0.93 | OK |  |  |
| 310 | 46 min |  | 2026-11-27 23:19, without VAD | 7.3 min | 4559 | 98 | 0.94 | OK |  |  |
| 311 | 36 min |  | 2026-11-27 23:29, without VAD | 9.8 min | 3689 | 104 | 0.94 | OK |  |  |
| 312 | 29 min |  | 2026-11-27 23:34, without VAD | 5.0 min | 2748 | 93 | 0.95 | OK |  |  |
| 313 | 45 min |  | 2026-11-27 23:41, without VAD | 7.2 min | 4242 | 95 | 0.95 | OK |  |  |
| 314 | 45 min |  | 2026-11-27 23:49, without VAD | 7.4 min | 4445 | 98 | 0.93 | OK |  |  |
| 315 | 39 min |  | 2026-11-27 23:57, without VAD | 7.9 min | 4104 | 104 | 0.93 | OK |  |  |
| 316 | 48 min |  | 2026-11-28 00:05, without VAD | 8.7 min | 4923 | 102 | 0.94 | OK |  |  |
| 317 | 43 min |  | 2026-11-28 00:13, without VAD | 7.1 min | 4246 | 98 | 0.93 | OK |  |  |
| 318 | 45 min |  | 2026-11-28 00:21, without VAD | 8.5 min | 4482 | 99 | 0.93 | OK |  |  |
| 319 | 46 min |  | 2026-11-28 00:29, without VAD | 8.1 min | 4372 | 95 | 0.94 | OK |  |  |
| 320 | 50 min |  | 2026-11-28 00:41, without VAD | 11.4 min | 4829 | 97 | 0.94 | OK |  |  |
| 321 | 52 min |  | 2026-11-28 00:49, without VAD | 8.1 min | 4816 | 93 | 0.93 | OK |  |  |
| 322 | 47 min |  | 2026-11-28 00:59, without VAD | 10.2 min | 4687 | 100 | 0.95 | OK |  |  |
| 323 | 41 min |  | 2026-11-28 01:05, without VAD | 6.1 min | 3926 | 96 | 0.94 | OK |  |  |
| 324 | 31 min |  | 2026-11-28 01:10, without VAD | 4.7 min | 2803 | 92 | 0.94 | OK |  |  |
| 325 | 33 min |  | 2026-11-28 01:16, without VAD | 6.4 min | 3255 | 97 | 0.94 | OK |  |  |
| 326 | 39 min |  | 2026-11-28 01:25, without VAD | 8.6 min | 3804 | 98 | 0.94 | OK |  |  |
| 327 | 39 min |  | 2026-11-28 01:34, without VAD | 8.9 min | 3997 | 104 | 0.94 | OK |  |  |
| 328 | 40 min |  | 2026-11-28 01:40, without VAD | 6.8 min | 3874 | 98 | 0.94 | OK |  |  |
| 329 | 39 min |  | 2026-11-28 01:48, without VAD | 7.4 min | 3921 | 100 | 0.95 | OK |  |  |
| 330 | 33 min |  | 2026-11-28 01:56, without VAD | 7.7 min | 3564 | 107 | 0.95 | OK |  |  |
| 331 | 32 min |  | 2026-11-28 02:00, without VAD | 4.7 min | 2930 | 90 | 0.95 | OK |  |  |
| 332 | 41 min |  | 2026-11-28 02:07, without VAD | 6.9 min | 3954 | 97 | 0.95 | OK |  |  |
| 333 | 35 min |  | 2026-11-28 02:14, without VAD | 6.6 min | 3402 | 97 | 0.94 | OK |  |  |
| 334 | 42 min |  | 2026-11-28 02:21, without VAD | 7.4 min | 4292 | 102 | 0.94 | OK |  |  |
| 335 | 43 min |  | 2026-11-28 02:30, without VAD | 8.8 min | 4375 | 102 | 0.95 | OK |  |  |
| 336 | 41 min |  | 2026-11-28 02:41, without VAD | 11.3 min | 4563 | 110 | 0.93 | OK |  |  |
| 337 | 47 min |  | 2026-11-28 02:50, without VAD | 8.4 min | 4701 | 100 | 0.93 | OK |  |  |
| 338 | 57 min |  | 2026-11-28 03:01, without VAD | 11.4 min | 5839 | 102 | 0.93 | OK |  |  |
| 339 | 35 min |  | 2026-11-28 03:10, without VAD | 8.4 min | 3483 | 100 | 0.94 | OK |  |  |
| 340 | 37 min |  | 2026-11-28 03:17, without VAD | 7.5 min | 3966 | 106 | 0.94 | OK |  |  |
| 341 | 39 min |  | 2026-11-28 03:25, without VAD | 7.7 min | 3811 | 98 | 0.93 | OK |  |  |
| 342 | 36 min |  | 2026-11-28 03:32, without VAD | 7.4 min | 3585 | 99 | 0.95 | OK |  |  |
| 343 | 43 min |  | 2026-11-28 03:39, without VAD | 7.1 min | 4062 | 95 | 0.92 | OK |  |  |
| 344 | 38 min |  | 2026-11-28 03:48, without VAD | 8.4 min | 3806 | 100 | 0.95 | OK |  |  |
| 345 | 39 min |  | 2026-11-28 03:56, without VAD | 8.5 min | 3853 | 98 | 0.92 | OK |  |  |
| 346 | 31 min |  | 2026-11-28 04:03, without VAD | 6.3 min | 2996 | 97 | 0.96 | OK |  |  |
| 347 | 39 min |  | 2026-11-28 04:11, without VAD | 8.5 min | 3972 | 102 | 0.95 | OK |  |  |
| 348 | 43 min |  | 2026-11-28 04:19, without VAD | 7.9 min | 4051 | 95 | 0.93 | OK |  |  |
| 349 | 40 min |  | 2026-11-28 04:25, without VAD | 6.2 min | 3681 | 92 | 0.94 | OK |  |  |
| 350 | 37 min |  | 2026-11-28 04:31, without VAD | 5.9 min | 3707 | 99 | 0.93 | OK |  |  |
| 351 | 39 min |  | not recorded | not recorded | 1144 | 29 | 0.57 | FLAGGED: only 29 words per min; gap of 5.8 min; 23 non-Arabic words, first at 21.8 min |  |  |
| 352 | 37 min |  | 2026-11-28 04:59, without VAD | 8.1 min | 3968 | 109 | 0.95 | OK |  |  |
| 353 | 36 min |  | 2026-11-28 05:06, without VAD | 6.7 min | 3560 | 100 | 0.94 | OK |  |  |
| 354 | 39 min |  | 2026-11-28 05:12, without VAD | 6.6 min | 3848 | 97 | 0.94 | OK |  |  |
| 355 | 40 min |  | 2026-11-28 05:20, without VAD | 7.2 min | 4114 | 102 | 0.93 | OK |  |  |
| 356 | 42 min |  | 2026-11-28 05:27, without VAD | 7.0 min | 4048 | 98 | 0.95 | OK |  |  |
| 357 | 40 min |  | 2026-11-28 05:34, without VAD | 7.2 min | 3883 | 97 | 0.95 | OK |  |  |
| 358 | 43 min |  | 2026-11-28 05:43, without VAD | 9.5 min | 4447 | 104 | 0.93 | OK |  |  |
| 359 | 39 min |  | 2026-11-28 05:51, without VAD | 8.1 min | 3884 | 99 | 0.94 | OK |  |  |
| 360 | 33 min |  | 2026-11-28 05:59, without VAD | 7.8 min | 3494 | 107 | 0.92 | OK |  |  |
| 361 | 34 min |  | 2026-11-28 06:04, without VAD | 5.1 min | 3266 | 97 | 0.94 | OK |  |  |
| 362 | 28 min |  | 2026-11-28 06:09, without VAD | 4.9 min | 2900 | 102 | 0.95 | OK |  |  |
| 363 | 39 min |  | 2026-11-28 06:17, without VAD | 7.4 min | 3813 | 99 | 0.94 | OK |  |  |
| 364 | 39 min |  | 2026-11-28 06:23, without VAD | 6.1 min | 3568 | 91 | 0.91 | OK |  |  |
| 365 | 40 min |  | 2026-11-28 06:30, without VAD | 7.1 min | 3665 | 93 | 0.93 | OK |  |  |
| 366 | 34 min |  | 2026-11-28 06:36, without VAD | 6.0 min | 3154 | 92 | 0.95 | OK |  |  |
| 367 | 32 min |  | 2026-11-28 06:44, without VAD | 8.2 min | 3199 | 101 | 0.94 | OK |  |  |
| 368 | 41 min |  | 2026-11-28 06:53, without VAD | 9.0 min | 4287 | 104 | 0.94 | OK |  |  |
| 369 | 41 min |  | 2026-11-28 07:00, without VAD | 6.8 min | 3776 | 93 | 0.94 | OK |  |  |
| 370 | 38 min |  | 2026-11-28 07:07, without VAD | 7.2 min | 3874 | 102 | 0.94 | OK |  |  |
| 371 | 43 min |  | 2026-11-28 07:16, without VAD | 8.6 min | 4401 | 102 | 0.94 | OK |  |  |
| 372 | 43 min |  | 2026-11-28 07:25, without VAD | 9.2 min | 4370 | 101 | 0.95 | OK |  |  |
<!-- TABLE END -->
