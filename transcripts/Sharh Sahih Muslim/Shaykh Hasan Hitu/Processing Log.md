# Processing Log: Sharḥ Ṣaḥīḥ Muslim (an-Nawawī)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

## Timeline
- 2026-11-22 13:53 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muslim-1-40-a: lessons 1-40 imported.
- 2026-11-22 18:34 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muslim-41-80-a: lessons 41-80 imported.
- 2026-11-22 18:43 (local): Kaggle run muslim-81-120-a (lessons 81-120) failed or was stopped (exit 1). Whatever Kaggle delivered was imported; compare the Whisper folder with the lessons of this block. Chain stopped, no retry.
- 2026-11-22 21:14 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muslim-81-120-b: lessons 81-120 imported. The chain's own validate/log/publish steps failed because the repo layout was being changed at that moment (library/ split into subject folders); they were run by hand afterwards. The series moved to library/hadith-commentary/ and in OneDrive to #Durūs\Hadith Commentary (Talip, 2026-11-22).
- 2026-11-23 00:03 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muslim-121-160-c: lessons 121-160 imported.
- 2026-11-23 03:01 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muslim-161-200-c: lessons 161-200 imported.
- 2026-11-23 04:05 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run muslim-201-215-c: lessons 201-215 imported.
- 2026-11-24 07:23 (local): Topics and file names: suggested from the Whisper transcripts with scripts/lesson_topics.py (DeepSeek on OpenRouter), read through by Claude, applied with rename_lessons.py.
- 2026-12-09 19:45 (local): Second runs (local, int8) of the flagged lessons 5, 54, 114, merged with the first runs (merge_whisper.py, consolidated); validate afterwards: 213 OK, 2 flagged, 0 missing
- 2026-12-09 21:14 (local): Lesson 114 still flagged after the second run: the recording itself is digital silence (-91 dB) from about 16:40 to the end (40:41); both runs filled it with invented closing lines (first run 'ترجمة نانسي قنقر', second 'شكرا للمشاهدة', 47 times). The lesson's speech ends at about 17 min; nothing was lost by shrinking (the first run on the original already had it). The lines stay in Whisper (skill rule) and must not be quoted as said.

## Problems and Findings

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4** (float16): 212 lessons, 2026-11-22 to 2026-11-23, mean runtime 7.6 min
- Whisper on **local** (int8): 3 lessons, 2026-12-09 to 2026-12-09, mean runtime 12.1 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 215 transcripts in the text folder, 218 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 3 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 3 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 38 min |  | 2026-11-22 10:30, without VAD, kaggle-t4 | 6.3 min | 4020 | 106 | 0.95 | OK |  |  |
| 2 | 54 min |  | 2026-11-22 10:31, without VAD, kaggle-t4 | 7.3 min | 5455 | 101 | 0.96 | OK |  |  |
| 3 | 47 min |  | 2026-11-22 10:41, without VAD, kaggle-t4 | 10.5 min | 5166 | 111 | 0.97 | OK |  |  |
| 4 | 60 min |  | 2026-11-22 10:40, without VAD, kaggle-t4 | 8.4 min | 5971 | 100 | 0.96 | OK |  |  |
| 5 | 50 min |  | not recorded | not recorded | 4234 | 85 | 0.59 | FLAGGED: gap of 4.9 min; 28 non-Arabic words, first at 13.1 min |  |  |
| 6 | 48 min |  | 2026-11-22 10:48, without VAD, kaggle-t4 | 7.9 min | 4561 | 95 | 0.67 | OK |  |  |
| 7 | 44 min |  | 2026-11-22 11:04, without VAD, kaggle-t4 | 6.7 min | 4688 | 107 | 0.95 | OK |  |  |
| 8 | 48 min |  | 2026-11-22 10:56, without VAD, kaggle-t4 | 8.2 min | 5186 | 108 | 0.94 | OK |  |  |
| 9 | 48 min |  | 2026-11-22 11:10, without VAD, kaggle-t4 | 6.0 min | 4853 | 102 | 0.94 | OK |  |  |
| 10 | 53 min |  | 2026-11-22 11:03, without VAD, kaggle-t4 | 6.7 min | 5245 | 100 | 0.97 | OK |  |  |
| 11 | 52 min |  | 2026-11-22 11:17, without VAD, kaggle-t4 | 7.3 min | 5168 | 99 | 0.96 | OK |  |  |
| 12 | 48 min |  | 2026-11-22 11:10, without VAD, kaggle-t4 | 7.3 min | 5028 | 106 | 0.96 | OK |  |  |
| 13 | 53 min |  | 2026-11-22 11:26, without VAD, kaggle-t4 | 8.6 min | 5516 | 105 | 0.94 | OK |  |  |
| 14 | 52 min |  | 2026-11-22 11:17, without VAD, kaggle-t4 | 6.8 min | 5081 | 97 | 0.95 | OK |  |  |
| 15 | 44 min |  | 2026-11-22 11:31, without VAD, kaggle-t4 | 5.0 min | 3820 | 87 | 0.96 | OK |  |  |
| 16 | 53 min |  | 2026-11-22 11:25, without VAD, kaggle-t4 | 8.0 min | 5151 | 97 | 0.95 | OK |  |  |
| 17 | 43 min |  | 2026-11-22 11:37, without VAD, kaggle-t4 | 6.3 min | 4522 | 105 | 0.94 | OK |  |  |
| 18 | 45 min |  | 2026-11-22 11:31, without VAD, kaggle-t4 | 6.8 min | 4408 | 98 | 0.96 | OK |  |  |
| 19 | 24 min |  | 2026-11-22 11:41, without VAD, kaggle-t4 | 3.4 min | 2402 | 101 | 0.97 | OK |  |  |
| 20 | 42 min |  | 2026-11-22 11:36, without VAD, kaggle-t4 | 5.1 min | 4015 | 95 | 0.95 | OK |  |  |
| 21 | 37 min |  | 2026-11-22 11:46, without VAD, kaggle-t4 | 4.7 min | 3592 | 97 | 0.94 | OK |  |  |
| 22 | 40 min |  | 2026-11-22 11:42, without VAD, kaggle-t4 | 5.2 min | 3839 | 96 | 0.96 | OK |  |  |
| 23 | 52 min |  | 2026-11-22 11:52, without VAD, kaggle-t4 | 6.5 min | 5063 | 98 | 0.96 | OK |  |  |
| 24 | 36 min |  | 2026-11-22 11:46, without VAD, kaggle-t4 | 4.2 min | 3589 | 101 | 0.94 | OK |  |  |
| 25 | 34 min |  | 2026-11-22 11:56, without VAD, kaggle-t4 | 3.9 min | 3378 | 98 | 0.95 | OK |  |  |
| 26 | 39 min |  | 2026-11-22 11:50, without VAD, kaggle-t4 | 4.5 min | 3798 | 98 | 0.96 | OK |  |  |
| 27 | 42 min |  | 2026-11-22 12:03, without VAD, kaggle-t4 | 6.6 min | 4184 | 100 | 0.97 | OK |  |  |
| 28 | 44 min |  | 2026-11-22 11:56, without VAD, kaggle-t4 | 5.8 min | 4263 | 96 | 0.96 | OK |  |  |
| 29 | 47 min |  | 2026-11-22 12:09, without VAD, kaggle-t4 | 6.3 min | 4839 | 104 | 0.93 | OK |  |  |
| 30 | 40 min |  | 2026-11-22 12:02, without VAD, kaggle-t4 | 6.0 min | 4313 | 107 | 0.94 | OK |  |  |
| 31 | 51 min |  | 2026-11-22 12:17, without VAD, kaggle-t4 | 8.2 min | 4649 | 92 | 0.94 | OK |  |  |
| 32 | 41 min |  | 2026-11-22 12:08, without VAD, kaggle-t4 | 5.6 min | 4182 | 101 | 0.95 | OK |  |  |
| 33 | 50 min |  | 2026-11-22 12:26, without VAD, kaggle-t4 | 9.2 min | 5054 | 102 | 0.95 | OK |  |  |
| 34 | 53 min |  | 2026-11-22 12:17, without VAD, kaggle-t4 | 8.7 min | 5666 | 107 | 0.96 | OK |  |  |
| 35 | 51 min |  | 2026-11-22 12:36, without VAD, kaggle-t4 | 9.6 min | 6051 | 118 | 0.93 | OK |  |  |
| 36 | 53 min |  | 2026-11-22 12:25, without VAD, kaggle-t4 | 8.7 min | 6079 | 114 | 0.95 | OK |  |  |
| 37 | 45 min |  | 2026-11-22 12:44, without VAD, kaggle-t4 | 8.2 min | 4763 | 105 | 0.95 | OK |  |  |
| 38 | 47 min |  | 2026-11-22 12:33, without VAD, kaggle-t4 | 7.2 min | 4966 | 105 | 0.95 | OK |  |  |
| 39 | 48 min |  | 2026-11-22 12:51, without VAD, kaggle-t4 | 7.1 min | 5193 | 108 | 0.95 | OK |  |  |
| 40 | 45 min |  | 2026-11-22 12:39, without VAD, kaggle-t4 | 6.1 min | 4752 | 106 | 0.93 | OK |  |  |
| 41 | 41 min |  | 2026-11-22 14:59, without VAD, kaggle-t4 | 5.5 min | 4240 | 104 | 0.96 | OK |  |  |
| 42 | 37 min |  | 2026-11-22 15:00, without VAD, kaggle-t4 | 5.7 min | 4084 | 109 | 0.95 | OK |  |  |
| 43 | 49 min |  | 2026-11-22 15:08, without VAD, kaggle-t4 | 9.1 min | 5338 | 108 | 0.94 | OK |  |  |
| 44 | 47 min |  | 2026-11-22 15:06, without VAD, kaggle-t4 | 5.9 min | 4796 | 103 | 0.90 | OK |  |  |
| 45 | 54 min |  | 2026-11-22 15:18, without VAD, kaggle-t4 | 9.2 min | 5678 | 105 | 0.91 | OK |  |  |
| 46 | 34 min |  | 2026-11-22 15:10, without VAD, kaggle-t4 | 4.6 min | 3534 | 103 | 0.95 | OK |  |  |
| 47 | 49 min |  | 2026-11-22 15:26, without VAD, kaggle-t4 | 8.0 min | 5047 | 103 | 0.94 | OK |  |  |
| 48 | 48 min |  | 2026-11-22 15:18, without VAD, kaggle-t4 | 7.6 min | 5510 | 114 | 0.96 | OK |  |  |
| 49 | 51 min |  | 2026-11-22 15:35, without VAD, kaggle-t4 | 8.8 min | 5413 | 107 | 0.96 | OK |  |  |
| 50 | 39 min |  | 2026-11-22 15:24, without VAD, kaggle-t4 | 6.7 min | 4355 | 112 | 0.97 | OK |  |  |
| 51 | 49 min |  | 2026-11-22 15:44, without VAD, kaggle-t4 | 9.1 min | 5173 | 105 | 0.92 | OK |  |  |
| 52 | 38 min |  | 2026-11-22 15:30, without VAD, kaggle-t4 | 6.1 min | 4313 | 115 | 0.84 | OK |  |  |
| 53 | 47 min |  | 2026-11-22 15:52, without VAD, kaggle-t4 | 8.3 min | 5295 | 112 | 0.91 | OK |  |  |
| 54 | 48 min |  | not recorded | not recorded | 5249 | 110 | 0.88 | OK |  |  |
| 55 | 55 min |  | 2026-11-22 16:01, without VAD, kaggle-t4 | 8.8 min | 6006 | 110 | 0.87 | OK |  |  |
| 56 | 45 min |  | 2026-11-22 15:48, without VAD, kaggle-t4 | 8.6 min | 5279 | 116 | 0.87 | OK |  |  |
| 57 | 48 min |  | 2026-11-22 16:08, without VAD, kaggle-t4 | 7.5 min | 5206 | 109 | 0.88 | OK |  |  |
| 58 | 43 min |  | 2026-11-22 15:54, without VAD, kaggle-t4 | 6.2 min | 4681 | 109 | 0.86 | OK |  |  |
| 59 | 35 min |  | 2026-11-22 16:14, without VAD, kaggle-t4 | 5.9 min | 3777 | 107 | 0.93 | OK |  |  |
| 60 | 44 min |  | 2026-11-22 16:00, without VAD, kaggle-t4 | 6.3 min | 4753 | 108 | 0.91 | OK |  |  |
| 61 | 48 min |  | 2026-11-22 16:22, without VAD, kaggle-t4 | 7.7 min | 5002 | 104 | 0.97 | OK |  |  |
| 62 | 52 min |  | 2026-11-22 16:08, without VAD, kaggle-t4 | 8.1 min | 5893 | 114 | 0.96 | OK |  |  |
| 63 | 53 min |  | 2026-11-22 16:30, without VAD, kaggle-t4 | 8.0 min | 5819 | 110 | 0.95 | OK |  |  |
| 64 | 45 min |  | 2026-11-22 16:16, without VAD, kaggle-t4 | 7.3 min | 5124 | 114 | 0.95 | OK |  |  |
| 65 | 50 min |  | 2026-11-22 16:37, without VAD, kaggle-t4 | 7.1 min | 5292 | 105 | 0.96 | OK |  |  |
| 66 | 55 min |  | 2026-11-22 16:23, without VAD, kaggle-t4 | 7.5 min | 5695 | 103 | 0.95 | OK |  |  |
| 67 | 38 min |  | 2026-11-22 16:42, without VAD, kaggle-t4 | 5.1 min | 3802 | 101 | 0.96 | OK |  |  |
| 68 | 51 min |  | 2026-11-22 16:31, without VAD, kaggle-t4 | 8.0 min | 5401 | 105 | 0.96 | OK |  |  |
| 69 | 57 min |  | 2026-11-22 16:50, without VAD, kaggle-t4 | 8.0 min | 5834 | 103 | 0.96 | OK |  |  |
| 70 | 48 min |  | 2026-11-22 16:38, without VAD, kaggle-t4 | 7.2 min | 5046 | 104 | 0.96 | OK |  |  |
| 71 | 59 min |  | 2026-11-22 16:59, without VAD, kaggle-t4 | 9.3 min | 6112 | 104 | 0.95 | OK |  |  |
| 72 | 49 min |  | 2026-11-22 16:45, without VAD, kaggle-t4 | 6.5 min | 4684 | 96 | 0.96 | OK |  |  |
| 73 | 58 min |  | 2026-11-22 17:07, without VAD, kaggle-t4 | 8.0 min | 6037 | 105 | 0.96 | OK |  |  |
| 74 | 57 min |  | 2026-11-22 16:52, without VAD, kaggle-t4 | 7.3 min | 5783 | 102 | 0.96 | OK |  |  |
| 75 | 53 min |  | 2026-11-22 17:15, without VAD, kaggle-t4 | 7.6 min | 5507 | 103 | 0.96 | OK |  |  |
| 76 | 53 min |  | 2026-11-22 17:00, without VAD, kaggle-t4 | 7.9 min | 5536 | 104 | 0.97 | OK |  |  |
| 77 | 57 min |  | 2026-11-22 17:24, without VAD, kaggle-t4 | 8.7 min | 5996 | 106 | 0.95 | OK |  |  |
| 78 | 56 min |  | 2026-11-22 17:08, without VAD, kaggle-t4 | 8.3 min | 6066 | 108 | 0.97 | OK |  |  |
| 79 | 58 min |  | 2026-11-22 17:31, without VAD, kaggle-t4 | 7.7 min | 6105 | 106 | 0.95 | OK |  |  |
| 80 | 51 min |  | 2026-11-22 17:16, without VAD, kaggle-t4 | 7.5 min | 5260 | 103 | 0.94 | OK |  |  |
| 81 | 56 min |  | 2026-11-22 17:59, without VAD, kaggle-t4 | 8.0 min | 5855 | 105 | 0.93 | OK |  |  |
| 82 | 57 min |  | 2026-11-22 18:01, without VAD, kaggle-t4 | 9.4 min | 6138 | 107 | 0.95 | OK |  |  |
| 83 | 57 min |  | 2026-11-22 18:08, without VAD, kaggle-t4 | 8.2 min | 6006 | 105 | 0.94 | OK |  |  |
| 84 | 58 min |  | 2026-11-22 18:09, without VAD, kaggle-t4 | 8.3 min | 6058 | 104 | 0.94 | OK |  |  |
| 85 | 51 min |  | 2026-11-22 18:15, without VAD, kaggle-t4 | 7.5 min | 5188 | 101 | 0.97 | OK |  |  |
| 86 | 53 min |  | 2026-11-22 18:16, without VAD, kaggle-t4 | 7.2 min | 5042 | 95 | 0.97 | OK |  |  |
| 87 | 61 min |  | 2026-11-22 18:23, without VAD, kaggle-t4 | 8.3 min | 5312 | 87 | 0.98 | OK |  |  |
| 88 | 55 min |  | 2026-11-22 18:24, without VAD, kaggle-t4 | 7.7 min | 5715 | 105 | 0.96 | OK |  |  |
| 89 | 61 min |  | 2026-11-22 18:32, without VAD, kaggle-t4 | 8.2 min | 5813 | 95 | 0.97 | OK |  |  |
| 90 | 43 min |  | 2026-11-22 18:29, without VAD, kaggle-t4 | 4.5 min | 3940 | 92 | 0.97 | OK |  |  |
| 91 | 47 min |  | 2026-11-22 18:38, without VAD, kaggle-t4 | 6.7 min | 4627 | 97 | 0.97 | OK |  |  |
| 92 | 54 min |  | 2026-11-22 18:36, without VAD, kaggle-t4 | 7.6 min | 4903 | 91 | 0.97 | OK |  |  |
| 93 | 49 min |  | 2026-11-22 18:45, without VAD, kaggle-t4 | 6.2 min | 4465 | 90 | 0.97 | OK |  |  |
| 94 | 63 min |  | 2026-11-22 18:43, without VAD, kaggle-t4 | 7.1 min | 5576 | 89 | 0.97 | OK |  |  |
| 95 | 61 min |  | 2026-11-22 18:52, without VAD, kaggle-t4 | 7.8 min | 5426 | 89 | 0.95 | OK |  |  |
| 96 | 55 min |  | 2026-11-22 18:50, without VAD, kaggle-t4 | 6.8 min | 5001 | 92 | 0.96 | OK |  |  |
| 97 | 47 min |  | 2026-11-22 18:58, without VAD, kaggle-t4 | 6.2 min | 4457 | 94 | 0.96 | OK |  |  |
| 98 | 56 min |  | 2026-11-22 18:59, without VAD, kaggle-t4 | 8.6 min | 5241 | 93 | 0.96 | OK |  |  |
| 99 | 52 min |  | 2026-11-22 19:05, without VAD, kaggle-t4 | 6.6 min | 4667 | 90 | 0.96 | OK |  |  |
| 100 | 57 min |  | 2026-11-22 19:07, without VAD, kaggle-t4 | 8.7 min | 5260 | 92 | 0.96 | OK |  |  |
| 101 | 51 min |  | 2026-11-22 19:13, without VAD, kaggle-t4 | 7.8 min | 5324 | 104 | 0.94 | OK |  |  |
| 102 | 51 min |  | 2026-11-22 19:14, without VAD, kaggle-t4 | 6.9 min | 4928 | 97 | 0.95 | OK |  |  |
| 103 | 52 min |  | 2026-11-22 19:21, without VAD, kaggle-t4 | 8.5 min | 5498 | 106 | 0.94 | OK |  |  |
| 104 | 46 min |  | 2026-11-22 19:21, without VAD, kaggle-t4 | 6.3 min | 4720 | 103 | 0.96 | OK |  |  |
| 105 | 35 min |  | 2026-11-22 19:27, without VAD, kaggle-t4 | 5.3 min | 3696 | 104 | 0.96 | OK |  |  |
| 106 | 45 min |  | 2026-11-22 19:29, without VAD, kaggle-t4 | 8.7 min | 4851 | 107 | 0.94 | OK |  |  |
| 107 | 48 min |  | 2026-11-22 19:33, without VAD, kaggle-t4 | 6.3 min | 4615 | 96 | 0.96 | OK |  |  |
| 108 | 49 min |  | 2026-11-22 19:36, without VAD, kaggle-t4 | 6.5 min | 4630 | 94 | 0.95 | OK |  |  |
| 109 | 53 min |  | 2026-11-22 19:39, without VAD, kaggle-t4 | 6.1 min | 5046 | 95 | 0.96 | OK |  |  |
| 110 | 49 min |  | 2026-11-22 19:43, without VAD, kaggle-t4 | 7.1 min | 4956 | 101 | 0.96 | OK |  |  |
| 111 | 45 min |  | 2026-11-22 19:45, without VAD, kaggle-t4 | 6.3 min | 4539 | 102 | 0.96 | OK |  |  |
| 112 | 42 min |  | 2026-11-22 19:48, without VAD, kaggle-t4 | 4.6 min | 4025 | 96 | 0.97 | OK |  |  |
| 113 | 44 min |  | 2026-11-22 19:50, without VAD, kaggle-t4 | 5.0 min | 4230 | 96 | 0.96 | OK |  |  |
| 114 | 41 min |  | not recorded | not recorded | 1618 | 40 | 0.95 | FLAGGED: only 40 words per min; 2-word loop 47x at 40.3 min; loop: 6-word phrase 45x |  |  |
| 115 | 52 min |  | 2026-11-22 19:57, without VAD, kaggle-t4 | 6.5 min | 4885 | 94 | 0.97 | OK |  |  |
| 116 | 57 min |  | 2026-11-22 19:57, without VAD, kaggle-t4 | 7.5 min | 5621 | 98 | 0.97 | OK |  |  |
| 117 | 43 min |  | 2026-11-22 20:02, without VAD, kaggle-t4 | 5.1 min | 4174 | 98 | 0.96 | OK |  |  |
| 118 | 45 min |  | 2026-11-22 20:03, without VAD, kaggle-t4 | 5.3 min | 4206 | 93 | 0.96 | OK |  |  |
| 119 | 53 min |  | 2026-11-22 20:09, without VAD, kaggle-t4 | 6.8 min | 5080 | 97 | 0.96 | OK |  |  |
| 120 | 40 min |  | 2026-11-22 20:09, without VAD, kaggle-t4 | 5.7 min | 3979 | 100 | 0.96 | OK |  |  |
| 121 | 40 min |  | 2026-11-22 20:24, without VAD, kaggle-t4 | 4.9 min | 3885 | 97 | 0.95 | OK |  |  |
| 122 | 44 min |  | 2026-11-22 20:25, without VAD, kaggle-t4 | 5.6 min | 4434 | 102 | 0.96 | OK |  |  |
| 123 | 40 min |  | 2026-11-22 20:31, without VAD, kaggle-t4 | 6.2 min | 4032 | 101 | 0.96 | OK |  |  |
| 124 | 45 min |  | 2026-11-22 20:31, without VAD, kaggle-t4 | 5.8 min | 4392 | 98 | 0.97 | OK |  |  |
| 125 | 46 min |  | 2026-11-22 20:37, without VAD, kaggle-t4 | 6.0 min | 4531 | 99 | 0.96 | OK |  |  |
| 126 | 50 min |  | 2026-11-22 20:41, without VAD, kaggle-t4 | 9.8 min | 5245 | 105 | 0.97 | OK |  |  |
| 127 | 54 min |  | 2026-11-22 20:48, without VAD, kaggle-t4 | 11.3 min | 6126 | 114 | 0.95 | OK |  |  |
| 128 | 55 min |  | 2026-11-22 20:50, without VAD, kaggle-t4 | 9.0 min | 5515 | 100 | 0.97 | OK |  |  |
| 129 | 56 min |  | 2026-11-22 20:57, without VAD, kaggle-t4 | 9.5 min | 5838 | 105 | 0.96 | OK |  |  |
| 130 | 48 min |  | 2026-11-22 21:00, without VAD, kaggle-t4 | 10.5 min | 4997 | 104 | 0.97 | OK |  |  |
| 131 | 53 min |  | 2026-11-22 21:05, without VAD, kaggle-t4 | 7.6 min | 5471 | 103 | 0.95 | OK |  |  |
| 132 | 54 min |  | 2026-11-22 21:07, without VAD, kaggle-t4 | 7.3 min | 5353 | 98 | 0.96 | OK |  |  |
| 133 | 62 min |  | 2026-11-22 21:16, without VAD, kaggle-t4 | 11.1 min | 5198 | 84 | 0.98 | OK |  |  |
| 134 | 47 min |  | 2026-11-22 21:12, without VAD, kaggle-t4 | 4.7 min | 3783 | 80 | 0.98 | OK |  |  |
| 135 | 56 min |  | 2026-11-22 21:25, without VAD, kaggle-t4 | 8.6 min | 6043 | 108 | 0.96 | OK |  |  |
| 136 | 42 min |  | 2026-11-22 21:19, without VAD, kaggle-t4 | 6.6 min | 4320 | 104 | 0.96 | OK |  |  |
| 137 | 57 min |  | 2026-11-22 21:33, without VAD, kaggle-t4 | 8.6 min | 5777 | 101 | 0.96 | OK |  |  |
| 138 | 49 min |  | 2026-11-22 21:25, without VAD, kaggle-t4 | 6.0 min | 4789 | 97 | 0.96 | OK |  |  |
| 139 | 55 min |  | 2026-11-22 21:41, without VAD, kaggle-t4 | 7.8 min | 5693 | 103 | 0.96 | OK |  |  |
| 140 | 42 min |  | 2026-11-22 21:31, without VAD, kaggle-t4 | 6.4 min | 4265 | 102 | 0.96 | OK |  |  |
| 141 | 49 min |  | 2026-11-22 21:48, without VAD, kaggle-t4 | 7.2 min | 5164 | 106 | 0.95 | OK |  |  |
| 142 | 50 min |  | 2026-11-22 21:39, without VAD, kaggle-t4 | 7.9 min | 5164 | 103 | 0.94 | OK |  |  |
| 143 | 58 min |  | 2026-11-22 21:59, without VAD, kaggle-t4 | 10.5 min | 6204 | 107 | 0.95 | OK |  |  |
| 144 | 56 min |  | 2026-11-22 21:50, without VAD, kaggle-t4 | 10.8 min | 5816 | 104 | 0.95 | OK |  |  |
| 145 | 56 min |  | 2026-11-22 22:07, without VAD, kaggle-t4 | 8.3 min | 6108 | 108 | 0.95 | OK |  |  |
| 146 | 45 min |  | 2026-11-22 21:56, without VAD, kaggle-t4 | 6.3 min | 4536 | 101 | 0.96 | OK |  |  |
| 147 | 46 min |  | 2026-11-22 22:14, without VAD, kaggle-t4 | 6.7 min | 4391 | 95 | 0.95 | OK |  |  |
| 148 | 48 min |  | 2026-11-22 22:03, without VAD, kaggle-t4 | 6.6 min | 5113 | 107 | 0.96 | OK |  |  |
| 149 | 46 min |  | 2026-11-22 22:21, without VAD, kaggle-t4 | 7.0 min | 5163 | 112 | 0.96 | OK |  |  |
| 150 | 47 min |  | 2026-11-22 22:10, without VAD, kaggle-t4 | 7.8 min | 4766 | 102 | 0.96 | OK |  |  |
| 151 | 42 min |  | 2026-11-22 22:28, without VAD, kaggle-t4 | 7.1 min | 4300 | 101 | 0.96 | OK |  |  |
| 152 | 57 min |  | 2026-11-22 22:21, without VAD, kaggle-t4 | 10.3 min | 6644 | 117 | 0.95 | OK |  |  |
| 153 | 53 min |  | 2026-11-22 22:36, without VAD, kaggle-t4 | 8.7 min | 5620 | 105 | 0.95 | OK |  |  |
| 154 | 48 min |  | 2026-11-22 22:30, without VAD, kaggle-t4 | 9.0 min | 5327 | 110 | 0.95 | OK |  |  |
| 155 | 46 min |  | 2026-11-22 22:43, without VAD, kaggle-t4 | 6.8 min | 4927 | 107 | 0.96 | OK |  |  |
| 156 | 49 min |  | 2026-11-22 22:37, without VAD, kaggle-t4 | 7.2 min | 5089 | 103 | 0.96 | OK |  |  |
| 157 | 49 min |  | 2026-11-22 22:52, without VAD, kaggle-t4 | 8.6 min | 5742 | 118 | 0.95 | OK |  |  |
| 158 | 37 min |  | 2026-11-22 22:44, without VAD, kaggle-t4 | 6.8 min | 4007 | 108 | 0.95 | OK |  |  |
| 159 | 52 min |  | 2026-11-22 23:01, without VAD, kaggle-t4 | 8.7 min | 5546 | 106 | 0.95 | OK |  |  |
| 160 | 51 min |  | 2026-11-22 22:53, without VAD, kaggle-t4 | 9.4 min | 5217 | 102 | 0.95 | OK |  |  |
| 161 | 56 min |  | 2026-11-22 23:16, without VAD, kaggle-t4 | 8.8 min | 6029 | 107 | 0.94 | OK |  |  |
| 162 | 51 min |  | 2026-11-22 23:15, without VAD, kaggle-t4 | 8.4 min | 5450 | 106 | 0.95 | OK |  |  |
| 163 | 51 min |  | 2026-11-22 23:24, without VAD, kaggle-t4 | 8.5 min | 5357 | 106 | 0.96 | OK |  |  |
| 164 | 49 min |  | 2026-11-22 23:24, without VAD, kaggle-t4 | 8.8 min | 5358 | 109 | 0.95 | OK |  |  |
| 165 | 49 min |  | 2026-11-22 23:35, without VAD, kaggle-t4 | 10.8 min | 5527 | 112 | 0.95 | OK |  |  |
| 166 | 48 min |  | 2026-11-22 23:32, without VAD, kaggle-t4 | 7.6 min | 5242 | 109 | 0.95 | OK |  |  |
| 167 | 52 min |  | 2026-11-22 23:44, without VAD, kaggle-t4 | 9.1 min | 5769 | 110 | 0.95 | OK |  |  |
| 168 | 49 min |  | 2026-11-22 23:38, without VAD, kaggle-t4 | 6.7 min | 5361 | 109 | 0.96 | OK |  |  |
| 169 | 52 min |  | 2026-11-22 23:53, without VAD, kaggle-t4 | 9.1 min | 5550 | 107 | 0.96 | OK |  |  |
| 170 | 51 min |  | 2026-11-22 23:47, without VAD, kaggle-t4 | 9.0 min | 5631 | 110 | 0.96 | OK |  |  |
| 171 | 51 min |  | 2026-11-23 00:02, without VAD, kaggle-t4 | 8.7 min | 5695 | 112 | 0.95 | OK |  |  |
| 172 | 55 min |  | 2026-11-22 23:56, without VAD, kaggle-t4 | 8.8 min | 5889 | 106 | 0.96 | OK |  |  |
| 173 | 53 min |  | 2026-11-23 00:10, without VAD, kaggle-t4 | 8.5 min | 6098 | 114 | 0.94 | OK |  |  |
| 174 | 56 min |  | 2026-11-23 00:06, without VAD, kaggle-t4 | 10.3 min | 6432 | 114 | 0.96 | OK |  |  |
| 175 | 46 min |  | 2026-11-23 00:18, without VAD, kaggle-t4 | 7.6 min | 5092 | 111 | 0.95 | OK |  |  |
| 176 | 22 min |  | 2026-11-23 00:11, without VAD, kaggle-t4 | 4.2 min | 2467 | 111 | 0.95 | OK |  |  |
| 177 | 52 min |  | 2026-11-23 00:27, without VAD, kaggle-t4 | 9.2 min | 5503 | 106 | 0.96 | OK |  |  |
| 178 | 55 min |  | 2026-11-23 00:23, without VAD, kaggle-t4 | 12.2 min | 6177 | 112 | 0.94 | OK |  |  |
| 179 | 51 min |  | 2026-11-23 00:36, without VAD, kaggle-t4 | 8.9 min | 5464 | 107 | 0.97 | OK |  |  |
| 180 | 47 min |  | 2026-11-23 00:32, without VAD, kaggle-t4 | 9.3 min | 5207 | 111 | 0.96 | OK |  |  |
| 181 | 51 min |  | 2026-11-23 00:43, without VAD, kaggle-t4 | 7.3 min | 5677 | 110 | 0.95 | OK |  |  |
| 182 | 50 min |  | 2026-11-23 00:42, without VAD, kaggle-t4 | 9.6 min | 5629 | 113 | 0.95 | OK |  |  |
| 183 | 52 min |  | 2026-11-23 00:52, without VAD, kaggle-t4 | 8.9 min | 5760 | 111 | 0.95 | OK |  |  |
| 184 | 49 min |  | 2026-11-23 00:51, without VAD, kaggle-t4 | 9.8 min | 5385 | 109 | 0.96 | OK |  |  |
| 185 | 45 min |  | 2026-11-23 00:59, without VAD, kaggle-t4 | 6.9 min | 4595 | 102 | 0.96 | OK |  |  |
| 186 | 55 min |  | 2026-11-23 01:01, without VAD, kaggle-t4 | 9.8 min | 5600 | 101 | 0.95 | OK |  |  |
| 187 | 56 min |  | 2026-11-23 01:08, without VAD, kaggle-t4 | 8.4 min | 5833 | 105 | 0.96 | OK |  |  |
| 188 | 52 min |  | 2026-11-23 01:08, without VAD, kaggle-t4 | 7.0 min | 5325 | 103 | 0.96 | OK |  |  |
| 189 | 52 min |  | 2026-11-23 01:17, without VAD, kaggle-t4 | 9.0 min | 5646 | 109 | 0.97 | OK |  |  |
| 190 | 54 min |  | 2026-11-23 01:18, without VAD, kaggle-t4 | 9.6 min | 5883 | 109 | 0.96 | OK |  |  |
| 191 | 58 min |  | 2026-11-23 01:25, without VAD, kaggle-t4 | 8.4 min | 6134 | 105 | 0.96 | OK |  |  |
| 192 | 65 min |  | 2026-11-23 01:29, without VAD, kaggle-t4 | 11.2 min | 7007 | 108 | 0.96 | OK |  |  |
| 193 | 53 min |  | 2026-11-23 01:34, without VAD, kaggle-t4 | 8.5 min | 5549 | 105 | 0.96 | OK |  |  |
| 194 | 56 min |  | 2026-11-23 01:37, without VAD, kaggle-t4 | 8.1 min | 6085 | 108 | 0.94 | OK |  |  |
| 195 | 46 min |  | 2026-11-23 01:41, without VAD, kaggle-t4 | 7.0 min | 5013 | 109 | 0.94 | OK |  |  |
| 196 | 59 min |  | 2026-11-23 01:45, without VAD, kaggle-t4 | 7.9 min | 5990 | 102 | 0.97 | OK |  |  |
| 197 | 51 min |  | 2026-11-23 01:50, without VAD, kaggle-t4 | 9.0 min | 5282 | 104 | 0.87 | OK |  |  |
| 198 | 52 min |  | 2026-11-23 01:52, without VAD, kaggle-t4 | 7.4 min | 5337 | 104 | 0.97 | OK |  |  |
| 199 | 51 min |  | 2026-11-23 01:58, without VAD, kaggle-t4 | 8.1 min | 5611 | 109 | 0.95 | OK |  |  |
| 200 | 50 min |  | 2026-11-23 01:59, without VAD, kaggle-t4 | 7.0 min | 5100 | 102 | 0.94 | OK |  |  |
| 201 | 47 min |  | 2026-11-23 02:10, without VAD, kaggle-t4 | 6.8 min | 4695 | 101 | 0.95 | OK |  |  |
| 202 | 47 min |  | 2026-11-23 02:10, without VAD, kaggle-t4 | 6.8 min | 5044 | 106 | 0.95 | OK |  |  |
| 203 | 50 min |  | 2026-11-23 02:19, without VAD, kaggle-t4 | 8.9 min | 5269 | 106 | 0.95 | OK |  |  |
| 204 | 47 min |  | 2026-11-23 02:16, without VAD, kaggle-t4 | 6.5 min | 4657 | 100 | 0.97 | OK |  |  |
| 205 | 38 min |  | 2026-11-23 02:24, without VAD, kaggle-t4 | 5.7 min | 3936 | 103 | 0.97 | OK |  |  |
| 206 | 53 min |  | 2026-11-23 02:28, without VAD, kaggle-t4 | 11.4 min | 5855 | 110 | 0.95 | OK |  |  |
| 207 | 53 min |  | 2026-11-23 02:34, without VAD, kaggle-t4 | 9.2 min | 5816 | 109 | 0.94 | OK |  |  |
| 208 | 51 min |  | 2026-11-23 02:35, without VAD, kaggle-t4 | 7.1 min | 5349 | 105 | 0.95 | OK |  |  |
| 209 | 46 min |  | 2026-11-23 02:41, without VAD, kaggle-t4 | 7.1 min | 4728 | 102 | 0.95 | OK |  |  |
| 210 | 50 min |  | 2026-11-23 02:43, without VAD, kaggle-t4 | 8.6 min | 5161 | 103 | 0.95 | OK |  |  |
| 211 | 49 min |  | 2026-11-23 02:48, without VAD, kaggle-t4 | 7.2 min | 5085 | 103 | 0.95 | OK |  |  |
| 212 | 42 min |  | 2026-11-23 02:53, without VAD, kaggle-t4 | 9.9 min | 4555 | 107 | 0.93 | OK |  |  |
| 213 | 43 min |  | 2026-11-23 02:54, without VAD, kaggle-t4 | 6.5 min | 4319 | 101 | 0.94 | OK |  |  |
| 214 | 51 min |  | 2026-11-23 03:01, without VAD, kaggle-t4 | 8.0 min | 5617 | 110 | 0.96 | OK |  |  |
| 215 | 53 min |  | 2026-11-23 03:03, without VAD, kaggle-t4 | 8.7 min | 5685 | 108 | 0.96 | OK |  |  |
<!-- TABLE END -->
