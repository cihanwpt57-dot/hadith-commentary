# Processing Log: Sharḥ Riyāḍ aṣ-Ṣāliḥīn (Imām an-Nawawī)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

## Timeline
- 2026-11-29 16:45 (local): Comparison run (Talip): lessons 1-5 with Whisper on modal.com (T4, float16) and with Jais-ASR on modal.com (L4, jais_run.py, chunks cut at pauses); result in docs/lessons-learned.md (2026-11-29).
- 2026-12-01 20:05 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 978-1001: all imported.
- 2026-12-01 20:35 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 954-977: all imported.
- 2026-12-01 21:09 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 930-953: all imported.
- 2026-12-01 21:41 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 906-929: all imported.
- 2026-12-01 22:10 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 882-905: all imported.
- 2026-12-01 22:45 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 858-881: all imported.
- 2026-12-01 23:19 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 834-857: all imported.
- 2026-12-01 23:50 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 810-833: all imported.
- 2026-12-02 00:22 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 786-809: all imported.
- 2026-12-02 00:48 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 762-785: all imported.
- 2026-12-02 01:19 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 738-761: all imported.
- 2026-12-02 01:53 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 714-737: all imported.
- 2026-12-02 02:20 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 690-713: all imported.
- 2026-12-02 02:54 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 666-689: all imported.
- 2026-12-02 03:26 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 642-665: all imported.
- 2026-12-02 04:01 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 618-641: all imported.
- 2026-12-02 04:35 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 594-617: all imported.
- 2026-12-02 05:04 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 570-593: all imported.
- 2026-12-02 05:37 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 546-569: all imported.
- 2026-12-02 05:57 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 522-545: all imported.
- 2026-12-02 07:26 (local): Second runs for the 17 lessons flagged by validate.py (Modal float16 for local-first lessons, local int8_float32 for Modal-first lessons), merged with merge_whisper.py and consolidated: 14 kept as merged. 199, 307 and 744 reverted to the first run, because the merge put words out of time order where both runs were mostly wrong (mean confidence 0.54-0.68, poor audio). 359: the last 8.6 min are hallucinated channel lines in both runs and were dropped. Still flagged: 1 (10-min index video), 199, 307, 744 (poor audio), 359 (end without speech), 803, 945, 963, 987 (one short loop each).
- 2026-12-02 07:31 (local): Topics and titles for 1001 lessons from lesson_topics.py (DeepSeek on OpenRouter, from the Whisper text; lesson 1 by hand: index video). Recordings, transcripts and raw data renamed to 'NNN - <title>' with rename_lessons.py (3067 files); the YouTube titles are kept in renames.json. Titles and topics are machine suggestions, not checked one by one.
- 2026-12-02 08:12 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 6-13.
- 2026-12-02 08:17 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 14-21.
- 2026-12-02 08:21 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 22-29.
- 2026-12-02 08:24 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 30-37.
- 2026-12-02 08:29 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 38-45.
- 2026-12-02 08:33 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 46-53.
- 2026-12-02 08:37 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 54-61.
- 2026-12-02 08:41 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 62-69.
- 2026-12-02 08:46 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 70-77.
- 2026-12-02 08:50 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 78-85.
- 2026-12-02 08:54 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 86-93.
- 2026-12-02 08:57 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 94-101.
- 2026-12-02 09:01 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 102-109.
- 2026-12-02 09:05 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 110-117.
- 2026-12-02 09:09 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 118-125.
- 2026-12-02 09:13 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 126-133.
- 2026-12-02 11:15 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 134-141.
- 2026-12-02 11:18 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 142-149.
- 2026-12-02 11:21 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 150-157.
- 2026-12-02 11:28 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 158-165.
- 2026-12-02 11:31 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 166-173.
- 2026-12-02 11:34 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 174-181.
- 2026-12-02 11:38 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 182-189.
- 2026-12-02 11:41 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 190-197.
- 2026-12-02 11:45 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 198-205.
- 2026-12-02 11:49 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 206-213.
- 2026-12-02 11:53 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 214-221.
- 2026-12-02 11:57 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 222-229.
- 2026-12-02 12:00 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 230-237.
- 2026-12-02 12:04 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 238-245.
- 2026-12-02 12:10 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 246-253.
- 2026-12-02 12:13 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 254-261.
- 2026-12-02 12:17 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 262-269.
- 2026-12-02 12:22 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 270-277.
- 2026-12-02 12:26 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 278-285.
- 2026-12-02 12:30 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 286-293.
- 2026-12-02 12:34 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 294-301.
- 2026-12-02 12:39 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 302-309.
- 2026-12-02 12:43 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 310-317.
- 2026-12-02 12:47 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 318-325.
- 2026-12-02 12:50 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 326-333.
- 2026-12-02 12:54 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 334-341.
- 2026-12-02 12:58 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 342-349.
- 2026-12-02 13:02 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 350-357.
- 2026-12-02 13:06 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 358-365.
- 2026-12-02 13:09 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 366-373.
- 2026-12-02 13:13 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 374-381.
- 2026-12-02 13:16 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 382-389.
- 2026-12-02 13:21 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 390-397.
- 2026-12-02 13:25 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 398-405.
- 2026-12-02 13:31 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 406-413.
- 2026-12-02 13:35 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 414-421.
- 2026-12-02 13:39 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 422-429.
- 2026-12-02 13:43 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 430-437.
- 2026-12-02 13:48 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 438-445.
- 2026-12-02 13:52 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 446-453.
- 2026-12-02 13:56 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 454-461.
- 2026-12-02 17:10 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 462-469.
- 2026-12-02 17:21 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 470-477.
- 2026-12-02 17:31 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 478-485.
- 2026-12-02 17:35 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 486-493.
- 2026-12-02 17:40 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 494-501.
- 2026-12-02 17:45 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 502-509.
- 2026-12-02 17:49 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 510-517.
- 2026-12-02 17:53 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 518-525.
- 2026-12-02 18:04 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 526-533.
- 2026-12-02 18:11 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 534-541.
- 2026-12-02 18:21 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 542-549.
- 2026-12-02 18:29 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 550-557.
- 2026-12-02 18:33 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 558-565.
- 2026-12-02 18:40 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 566-573.
- 2026-12-02 18:46 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 574-581.
- 2026-12-02 18:52 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 582-589.
- 2026-12-02 18:56 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 590-597.
- 2026-12-02 19:03 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 598-605.
- 2026-12-02 19:10 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 606-613.
- 2026-12-02 19:19 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 614-621.
- 2026-12-02 19:24 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 622-629.
- 2026-12-02 19:33 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 630-637.
- 2026-12-02 19:42 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 638-645.
- 2026-12-02 19:45 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 646-653.
- 2026-12-02 19:56 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 654-661.
- 2026-12-02 19:59 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 662-669.
- 2026-12-02 20:07 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 670-677.
- 2026-12-02 20:11 (local): Jais-ASR on modal.com (L4, bfloat16), lessons 678-685.
- 2026-12-02 20:19 (local): 2026-12-02 19:55-20:18: Merged (Whisper + Jais-ASR) for lessons 2-181 (180 lessons; 199 left out): faqieh.py compare --second Jais-ASR for 1-461 (cross-check/), jais_judge.py (DeepSeek v4.1 flash on OpenRouter, 125,984 cases, 1.25 USD), faqieh.py merge. Stopped at lessons 182-201 by HTTP 402 from OpenRouter (credit used up); 182-461 and 462-685 still to do.
- 2026-12-02 21:04 (local): 2026-12-02 21:00: Merged for lessons 182-685 without a judge (OpenRouter credit used up; a Sonnet subagent test on one lesson failed at its output limit): faqieh.py merge --second Jais-ASR with the rule different words -> Jais, Whisper-only words kept, Jais-only words left out. 497 lessons; 642 left out (under 40 % agreement). Their decisions can be added later with jais_judge.py and the merge run again.
- 2026-12-03 (local): lessons 182-685 (without 199 211 294 307 314 408 642) judged by jais_judge.py (DeepSeek v4.1 flash, OpenRouter, 259,347 cases, 2.90 USD; decisions made earlier by Claude were kept) and merged again. Hearing test with ten clips (docs/asr-test-2026-12-03-gemini): against gemini-3.8-flash as yardstick Merged 17.0 % different words before and 15.4 % after, Whisper 17.2 %, Jais-ASR 18.0 %. Nothing was checked by listening.
- 2026-12-05 20:14 (local): Jais-ASR on Kaggle (2 x Tesla T4, float16), run rj-687-736-a: lessons 687-736 imported.
- 2026-12-05 21:19 (local): Jais-ASR on Kaggle (2 x Tesla T4, float16), run rj-737-786-a: lessons 737-786 imported.
- 2026-12-05 22:30 (local): Jais-ASR on Kaggle (2 x Tesla T4, float16), run rj-787-836-a: lessons 787-836 imported.
- 2026-12-06 01:50 (local): Jais-ASR for 686-836 on Kaggle (2 x Tesla T4, float16, kaggle_run.py --engine jais, 2026-12-05). Merged (Whisper + Jais-ASR) for 686-836 like 182-685: faqieh.py compare --second Jais-ASR, jais_judge.py (DeepSeek v4.1 flash, 82,959 cases, 0.81 USD; W 20,742, Jais 62,217 incl. 543 unsure), faqieh.py merge. Not checked by listening.
- 2026-12-06 02:51 (local): Jais-ASR on Kaggle (2 x Tesla T4, float16), run rj-837-886-a: lessons 837-886 imported.
- 2026-12-06 03:58 (local): Jais-ASR on Kaggle (2 x Tesla T4, float16), run rj-887-936-a: lessons 887-936 imported.
- 2026-12-06 04:48 (local): Jais-ASR for 837-936 on Kaggle (2 x Tesla T4, float16). Merged (Whisper + Jais-ASR) for 837-936 like 182-685: faqieh.py compare --second Jais-ASR, jais_judge.py (DeepSeek v4.1 flash, 42,340 cases, 0.45 USD; W 11,727, Jais 30,613 incl. 163 unsure), faqieh.py merge. Not checked by listening.
- 2026-12-06 09:50 (local): Jais-ASR on Kaggle (2 x Tesla T4, float16), run rj-937-986-a: lessons 937-986 imported.
- 2026-12-06 10:14 (local): Jais-ASR on Kaggle (2 x Tesla T4, float16), run rj-987-1001-a: lessons 987-1001 imported.
- 2026-12-06 12:16 (local): Jais-ASR for 937-1001 on Kaggle (2 x Tesla T4, float16). Merged (Whisper + Jais-ASR) for 937-1001 like 182-685: faqieh.py compare --second Jais-ASR, jais_judge.py (DeepSeek v4.1 flash, 22,341 cases, 0.21 USD; W 6,521, Jais 15,820 incl. 140 unsure), faqieh.py merge. Riyad as-Salihin al-Buti now merged for all lessons that have Jais-ASR. Not checked by listening.
- 2026-12-06 18:53 (local): Gemini as third witness (gemini_witness.py, OpenRouter, google/gemini-3.8-flash, refused chunks to google/gemini-4-hydrogen; 2-minute chunks) for the 86 worst lessons by Whisper/Jais agreement (first half of Talip's 20 USD): 74.6 h audio, 9.74 USD (0.13 USD/h), 2283 chunks, 259 to the fallback, 0 without text. Vote: 17,916 of 66,375 differences decided by Gemini (Whisper 12,014, Jais 5,902), 8,956 of them against the DeepSeek judge; Merged rebuilt for these lessons. Spot check: in the worst lessons (e.g. 307) Whisper and Jais are largely invented text, Gemini's is coherent and matches the lesson; Merged moved closer to Gemini in every sample (e.g. 14: 0.57 W-J, Merged-Gemini 0.72). Not checked by listening.
- 2026-12-06 21:49 (local): Gemini third witness, second half (Talip's remaining OpenRouter credit): 106 more lessons in the order worst first, same method; 89.2 h audio, 9.96 USD, 0 chunks without text. Vote: 25,815 of 81,973 differences decided by Gemini (Whisper 16,191, Jais 9,624), 11,267 of them against the DeepSeek judge; Merged rebuilt. Together 192 of the 270 lessons under 70 % Whisper/Jais agreement, 163.8 h, 19.70 USD. Lessons without Gemini (better agreement): see gemini_list.txt order from 738 on. Not checked by listening.
- 2026-12-06 23:37 (local): Gemini third witness, last part (Talip topped up OpenRouter): the remaining 78 of the 270 lessons under 70 % Whisper/Jais agreement, same method; 64.1 h audio, 6.88 USD, 0 chunks without text. Vote: 18,685 of 55,257 differences decided by Gemini (Whisper 11,482, Jais 7,203), 7,635 against the DeepSeek judge; Merged rebuilt. All 270 lessons now have Gemini: 227.9 h, 26.58 USD. Not checked by listening.
- 2026-12-09 (local): Qwen as third witness (gemini_witness.py --model qwen/qwen3.8-omni-flash --engine Qwen, OpenRouter, 2-minute chunks, no fallback model). Test on 7 lessons with clips from docs/asr-test-2026-12-03-gemini (331 436 449 497 555 571 617, 0.59 USD): Merged against gemini-3.8-flash blind 10.3 % -> 8.8 % different words (gemini-4-hydrogen 10.4 -> 9.1), better in all 7. Then (Talip: about 10 % of the 721 lessons without Gemini, where it helps most) the 73 with the lowest Whisper/Jais agreement (70.0-73.6 %): 71 done, 5.83 USD (0.10 USD per audio hour); 868 and 869 failed (OpenRouter HTTP 402, balance under 0.50 USD) and have no Qwen text. Vote: 16,326 differences decided by Qwen (Whisper 9,771, Jais 6,555), 6,456 against the DeepSeek judge; Merged rebuilt. Not checked by listening.
- 2026-12-09 19:07 (local): Second runs (local, int8) of the flagged lessons 199, 307, 744, merged with the first runs (merge_whisper.py, consolidated); validate afterwards: 991 OK, 8 flagged, 0 missing
- 2026-12-09 21:13 (local): Riyad 199, 307, 744: the second runs of 2026-12-09 (local int8, on the 32 kbps mp3) merged with the first runs were rejected and the first runs restored, as on 2026-12-02. Measured against Gemini (word error): Whisper 199 88.4 % first run vs 95.3 % merged, 307 84.4 vs 86.9, 744 69.6 vs 70.6; agreement with Jais-ASR also fell (199 8 -> 4 %, 307 9 -> 6 %, 744 30 -> 26 %). All engines are far from each other on these lessons (poor audio). Rejected raw data kept in OneDrive 'Whisper (original)/Raw Data' as <stem>.merged-2026-12-09-rejected.json and .merge-2026-12-09-rejected.json. Merged unchanged.

## Problems and Findings

- **Merged = Whisper + Jais-ASR (2026-12-02, Talip: judge by language, when unsure take the more accurate engine).** Before the merge Claude read 150 random differences of lessons 2-11 (15 per lesson): Jais clearly right 65, Whisper 17, the rest equal or both wrong. Whisper was right on an-Nawawi's name (Jais writes "النّويّ"), on words Jais dropped and on single hadith wordings. Rule (`jais_judge.py`, DeepSeek v4.1 flash): different words -> judge, unsure -> Jais; words only Whisper has -> judge, unsure -> keep; words only Jais has -> judge, unsure -> leave out. The judge agreed with Claude on 72 of 82 decidable sample cases (88 %; "always Jais" 79 %). Overall 73 % of Whisper's words agree with Jais. Lessons 1 (index video), 199, 211, 294, 307, 314, 408 have under 40 % agreement: both engines unreliable there, Jais writes fluent text that was not said (lesson 199: "ابن القيم", "الدليل الفاسد"), so they have no Merged version; candidates for a third engine (Talip's decision). Nothing was checked by listening; the merged text is still machine output.
- **Part of lessons 182-685 judged by Claude (2026-12-02).** Candidates were the differences where Whisper's words are common in the Jais text and Jais's are rare in Whisper's (about 89,000 of 262,000), sorted by that score, in pieces of 300. Sonnet subagents were tried first and everything from them was thrown away: they skipped the middle of long files, and reported 305 answers per piece where the files held 306, 296 and 296 (answers shifted against the lines). Claude then read pieces 0-2 itself: Whisper better in 362 of 900 lines (40 %). This is the top of the sorting, not the rate of the series; a repeated pair was judged once and the answer used for all its occurrences (929 cases in all). The control lines in the pieces were not independent, because Claude had labelled them itself. An-Nawawi's name: 467 cases set to Whisper by rule. Everything else stays with the rule below.
- **Second part judged by Claude (2026-12-03), pieces 3-30 of 266 (8,400 lines).** Read by Claude itself, text only, nothing listened to. 1,136 lines (1,184 cases with repeats) were set to Whisper. The control lines (78 different ones, used repeatedly, labelled by Claude on 2026-12-02) showed the limit: no true Jais control was turned to Whisper (0 of 56 lines), but 46 of 84 true Whisper controls were missed, and 11 of the 23 pieces checked one by one (3-25) failed the limit of 4 of 5. The misses leave the text as the rule already had it, so only the Whisper decisions were written; every other line stays unjudged (no key in decisions.json) and can still be judged by DeepSeek. The share of Whisper lines fell from 27 % in piece 3 to about 10 % in pieces 20-25 and 8 % in pieces 29-30.
- **Merged without a judge for lessons 182-685 (2026-12-02).** The OpenRouter credit ran out at lesson 182 (HTTP 402); Talip offered Claude's own judging up to 50 % of the weekly plan limit, a Sonnet subagent given one lesson (738 cases) hit its output limit without a result, so lessons 182-685 were first merged by the rule alone (different words -> Jais, which matched Claude on 79 % of the decidable sample cases against 88 % with the judge; words only Whisper has kept; words only Jais has left out). Each of these files says so in its note line. Lesson 642 (under 40 % agreement) has no Merged version either. Known loss of the rule: where Whisper was right (e.g. lesson 500 "ترجوني", Jais "ترجيني") Jais's word is taken.

- **Last open differences judged by Claude agents (2026-12-14).** Lessons 199, 211, 294, 307, 314, 408, 642 still had 3,148 undecided differences (Whisper/Jais). Judged in 7 blocks with the series rule (different words: unsure -> Jais; words only Whisper has: unsure -> keep; words only Jais has: unsure -> leave out): W 1,264, F 2,491, ? 3 (199-23, 199-42, 211-2224). Agents reported that these lessons have very poor audio and both engines are badly garbled in long stretches (199 mostly; 294 about 3-23 min; 307 after 29 min; 314 after 26 min; 642 at 45-61 min); there a W or F choice says little, and long fluent Jais passages (invented isnads, unrelated topics, loops) were left out. All differences of the series are now judged.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8): 3 lessons, 2026-12-09 to 2026-12-09, mean runtime 12.5 min
- Whisper on **local** (int8_float32): 530 lessons, 2026-11-29 to 2026-12-02, mean runtime 6.4 min
- Whisper on **modal-t4** (float16): 468 lessons, 2026-11-29 to 2026-12-02, mean runtime 4.6 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Gemini`: 270 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Gemini\Raw Data`)
- `Jais-ASR`: 1001 transcripts in the text folder, 1001 raw data files in OneDrive (`Transcripts\Jais-ASR\Raw Data`)
- `Merge test 2026-11-29`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Merge test 2026-11-29\Raw Data`)
- `Merged`: 1000 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Merged\Raw Data`)
- `Qwen`: 78 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Qwen\Raw Data`)
- `Whisper`: 1001 transcripts in the text folder, 1001 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (merged)`: 0 transcripts in the text folder, 14 raw data files in OneDrive (`Transcripts\Whisper (merged)\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 26 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 17 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)
- `cross-check`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\cross-check\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 min |  | 2026-12-02 06:03, without VAD | 0.4 min | 59 | 6 | 0.95 | FLAGGED: only 6 words per min; 3-word loop 19x at 9.5 min; loop: 6-word phrase 18x |  |  |
| 2 | 55 min |  | 2026-11-29 15:15, without VAD, modal-t4 | 4.9 min | 4490 | 82 | 0.84 | OK |  |  |
| 3 | 44 min |  | 2026-11-29 15:14, without VAD, modal-t4 | 3.9 min | 3826 | 86 | 0.86 | OK |  |  |
| 4 | 49 min |  | 2026-11-29 15:14, without VAD, modal-t4 | 4.2 min | 4261 | 87 | 0.87 | OK |  |  |
| 5 | 48 min |  | 2026-11-29 15:14, without VAD, modal-t4 | 4.2 min | 4229 | 88 | 0.89 | OK |  |  |
| 6 | 45 min |  | 2026-11-29 21:24, without VAD | 5.7 min | 3743 | 84 | 0.92 | OK |  |  |
| 7 | 47 min |  | 2026-11-29 21:30, without VAD | 6.0 min | 3971 | 84 | 0.88 | OK |  |  |
| 8 | 46 min |  | 2026-11-29 21:36, without VAD | 5.7 min | 3673 | 80 | 0.96 | OK |  |  |
| 9 | 45 min |  | 2026-11-29 21:43, without VAD | 7.2 min | 3806 | 85 | 0.96 | OK |  |  |
| 10 | 54 min |  | 2026-11-29 21:51, without VAD | 7.4 min | 4304 | 80 | 0.90 | OK |  |  |
| 11 | 47 min |  | 2026-11-29 21:57, without VAD | 6.0 min | 3714 | 79 | 0.97 | OK |  |  |
| 12 | 47 min |  | 2026-11-29 22:03, without VAD | 6.4 min | 4325 | 91 | 0.95 | OK |  |  |
| 13 | 48 min |  | 2026-11-29 22:09, without VAD | 6.4 min | 4138 | 87 | 0.89 | OK |  |  |
| 14 | 51 min |  | 2026-11-29 22:16, without VAD | 6.4 min | 4067 | 80 | 0.81 | OK |  |  |
| 15 | 54 min |  | 2026-11-29 22:22, without VAD | 6.0 min | 4005 | 74 | 0.92 | OK |  |  |
| 16 | 52 min |  | 2026-11-29 22:28, without VAD | 6.0 min | 4121 | 80 | 0.89 | OK |  |  |
| 17 | 52 min |  | 2026-11-29 22:35, without VAD | 7.1 min | 4010 | 78 | 0.90 | OK |  |  |
| 18 | 58 min |  | 2026-11-29 23:03, without VAD | 27.9 min | 4551 | 79 | 0.91 | OK |  |  |
| 19 | 58 min |  | 2026-11-29 23:09, without VAD | 6.5 min | 4614 | 79 | 0.91 | OK |  |  |
| 20 | 54 min |  | 2026-11-29 23:15, without VAD | 6.0 min | 4143 | 77 | 0.89 | OK |  |  |
| 21 | 51 min |  | 2026-11-29 23:21, without VAD | 5.3 min | 3566 | 70 | 0.91 | OK |  |  |
| 22 | 48 min |  | 2026-11-29 23:26, without VAD | 5.3 min | 3526 | 73 | 0.92 | OK |  |  |
| 23 | 49 min |  | 2026-11-29 23:31, without VAD | 5.6 min | 3963 | 80 | 0.91 | OK |  |  |
| 24 | 58 min |  | 2026-11-29 23:38, without VAD | 6.6 min | 4435 | 76 | 0.86 | OK |  |  |
| 25 | 48 min |  | 2026-11-29 23:43, without VAD | 5.2 min | 3635 | 76 | 0.91 | OK |  |  |
| 26 | 48 min |  | 2026-11-29 23:48, without VAD | 5.2 min | 3444 | 72 | 0.81 | OK |  |  |
| 27 | 50 min |  | 2026-11-29 23:54, without VAD | 5.7 min | 3941 | 78 | 0.92 | OK |  |  |
| 28 | 56 min |  | 2026-11-30 00:00, without VAD | 6.3 min | 4542 | 82 | 0.92 | OK |  |  |
| 29 | 52 min |  | 2026-11-30 00:06, without VAD | 5.6 min | 3812 | 74 | 0.91 | OK |  |  |
| 30 | 50 min |  | not recorded | not recorded | 3879 | 78 | 0.92 | OK |  |  |
| 31 | 58 min |  | 2026-11-30 00:18, without VAD | 6.5 min | 4683 | 81 | 0.91 | OK |  |  |
| 32 | 57 min |  | 2026-11-30 00:25, without VAD | 7.0 min | 4729 | 84 | 0.83 | OK |  |  |
| 33 | 44 min |  | 2026-11-30 00:30, without VAD | 5.2 min | 3476 | 78 | 0.88 | OK |  |  |
| 34 | 49 min |  | 2026-11-30 00:36, without VAD | 5.3 min | 3670 | 75 | 0.94 | OK |  |  |
| 35 | 55 min |  | 2026-11-30 00:42, without VAD | 6.1 min | 4293 | 78 | 0.93 | OK |  |  |
| 36 | 46 min |  | 2026-11-30 00:47, without VAD | 5.3 min | 3874 | 84 | 0.92 | OK |  |  |
| 37 | 46 min |  | 2026-11-30 00:53, without VAD | 6.4 min | 3882 | 84 | 0.92 | OK |  |  |
| 38 | 52 min |  | 2026-11-30 01:00, without VAD | 6.3 min | 4628 | 89 | 0.89 | OK |  |  |
| 39 | 52 min |  | 2026-11-30 01:06, without VAD | 6.2 min | 4440 | 85 | 0.90 | OK |  |  |
| 40 | 65 min |  | 2026-11-30 01:14, without VAD | 7.7 min | 5406 | 83 | 0.88 | OK |  |  |
| 41 | 63 min |  | 2026-11-30 01:21, without VAD | 7.6 min | 5468 | 87 | 0.87 | OK |  |  |
| 42 | 62 min |  | 2026-11-30 01:28, without VAD | 7.4 min | 5166 | 84 | 0.87 | OK |  |  |
| 43 | 72 min |  | 2026-11-30 01:37, without VAD | 8.7 min | 6056 | 84 | 0.88 | OK |  |  |
| 44 | 66 min |  | 2026-11-30 01:45, without VAD | 8.0 min | 5365 | 81 | 0.91 | OK |  |  |
| 45 | 84 min |  | 2026-11-30 01:55, without VAD | 9.9 min | 6996 | 83 | 0.90 | OK |  |  |
| 46 | 62 min |  | 2026-11-30 02:02, without VAD | 7.1 min | 5074 | 81 | 0.88 | OK |  |  |
| 47 | 61 min |  | 2026-11-30 02:10, without VAD | 7.7 min | 4661 | 76 | 0.76 | OK |  |  |
| 48 | 69 min |  | 2026-11-30 02:18, without VAD | 8.1 min | 5198 | 76 | 0.82 | OK |  |  |
| 49 | 64 min |  | 2026-11-30 02:25, without VAD | 7.3 min | 5195 | 81 | 0.87 | OK |  |  |
| 50 | 58 min |  | 2026-11-30 02:32, without VAD | 6.4 min | 4651 | 80 | 0.90 | OK |  |  |
| 51 | 62 min |  | 2026-11-30 02:39, without VAD | 7.6 min | 5119 | 82 | 0.88 | OK |  |  |
| 52 | 57 min |  | 2026-11-30 02:46, without VAD | 6.4 min | 4305 | 76 | 0.77 | OK |  |  |
| 53 | 62 min |  | not recorded | not recorded | 4966 | 81 | 0.84 | OK |  |  |
| 54 | 62 min |  | 2026-11-30 03:01, without VAD | 7.5 min | 5021 | 80 | 0.94 | OK |  |  |
| 55 | 50 min |  | 2026-11-30 03:06, without VAD | 5.7 min | 4005 | 80 | 0.80 | OK |  |  |
| 56 | 51 min |  | 2026-11-30 03:12, without VAD | 6.0 min | 4110 | 81 | 0.83 | OK |  |  |
| 57 | 55 min |  | 2026-11-30 03:19, without VAD | 6.1 min | 4298 | 79 | 0.89 | OK |  |  |
| 58 | 48 min |  | 2026-11-30 03:24, without VAD | 5.3 min | 3743 | 78 | 0.91 | OK |  |  |
| 59 | 52 min |  | 2026-11-30 03:30, without VAD | 5.8 min | 4125 | 79 | 0.90 | OK |  |  |
| 60 | 55 min |  | 2026-11-30 03:36, without VAD | 6.6 min | 4571 | 83 | 0.90 | OK |  |  |
| 61 | 49 min |  | 2026-11-30 03:42, without VAD | 5.7 min | 3996 | 82 | 0.90 | OK |  |  |
| 62 | 51 min |  | 2026-11-30 03:48, without VAD | 5.9 min | 4195 | 83 | 0.90 | OK |  |  |
| 63 | 50 min |  | 2026-11-30 03:54, without VAD | 5.8 min | 4160 | 84 | 0.86 | OK |  |  |
| 64 | 50 min |  | 2026-11-30 03:59, without VAD | 5.8 min | 4096 | 82 | 0.90 | OK |  |  |
| 65 | 52 min |  | 2026-11-30 04:05, without VAD | 5.7 min | 3966 | 77 | 0.88 | OK |  |  |
| 66 | 49 min |  | 2026-11-30 04:10, without VAD | 5.1 min | 3585 | 74 | 0.89 | OK |  |  |
| 67 | 48 min |  | 2026-11-30 04:16, without VAD | 5.7 min | 3799 | 80 | 0.89 | OK |  |  |
| 68 | 51 min |  | 2026-11-30 04:22, without VAD | 5.8 min | 3987 | 78 | 0.91 | OK |  |  |
| 69 | 52 min |  | 2026-11-30 04:27, without VAD | 5.7 min | 3891 | 75 | 0.90 | OK |  |  |
| 70 | 50 min |  | 2026-11-30 04:33, without VAD | 5.6 min | 3870 | 78 | 0.90 | OK |  |  |
| 71 | 54 min |  | 2026-11-30 04:39, without VAD | 6.2 min | 4234 | 78 | 0.89 | OK |  |  |
| 72 | 51 min |  | 2026-11-30 04:45, without VAD | 5.9 min | 4120 | 81 | 0.90 | OK |  |  |
| 73 | 58 min |  | 2026-11-30 04:52, without VAD | 6.7 min | 4557 | 79 | 0.86 | OK |  |  |
| 74 | 55 min |  | 2026-11-30 04:58, without VAD | 6.1 min | 4300 | 79 | 0.92 | OK |  |  |
| 75 | 53 min |  | 2026-11-30 05:05, without VAD | 7.0 min | 4314 | 82 | 0.92 | OK |  |  |
| 76 | 53 min |  | 2026-11-30 05:11, without VAD | 6.1 min | 4203 | 79 | 0.89 | OK |  |  |
| 77 | 52 min |  | 2026-11-30 05:18, without VAD | 7.1 min | 4276 | 82 | 0.84 | OK |  |  |
| 78 | 46 min |  | 2026-11-30 05:23, without VAD | 5.0 min | 3509 | 77 | 0.90 | OK |  |  |
| 79 | 56 min |  | 2026-11-30 05:30, without VAD | 6.5 min | 4642 | 82 | 0.91 | OK |  |  |
| 80 | 54 min |  | 2026-11-30 05:36, without VAD | 6.1 min | 4210 | 77 | 0.92 | OK |  |  |
| 81 | 55 min |  | 2026-11-30 05:42, without VAD | 6.3 min | 4474 | 81 | 0.88 | OK |  |  |
| 82 | 56 min |  | 2026-11-30 05:48, without VAD | 6.1 min | 4229 | 75 | 0.89 | OK |  |  |
| 83 | 52 min |  | 2026-11-30 05:54, without VAD | 5.9 min | 4169 | 80 | 0.90 | OK |  |  |
| 84 | 60 min |  | 2026-11-30 06:01, without VAD | 6.8 min | 4839 | 81 | 0.88 | OK |  |  |
| 85 | 53 min |  | 2026-11-30 06:07, without VAD | 5.8 min | 4196 | 79 | 0.90 | OK |  |  |
| 86 | 56 min |  | 2026-11-30 06:13, without VAD | 6.3 min | 4340 | 78 | 0.85 | OK |  |  |
| 87 | 51 min |  | 2026-11-30 06:18, without VAD | 5.4 min | 3747 | 74 | 0.89 | OK |  |  |
| 88 | 46 min |  | 2026-11-30 06:24, without VAD | 5.1 min | 3593 | 79 | 0.85 | OK |  |  |
| 89 | 57 min |  | 2026-11-30 06:30, without VAD | 6.5 min | 4528 | 80 | 0.89 | OK |  |  |
| 90 | 51 min |  | 2026-11-30 06:36, without VAD | 5.6 min | 3836 | 75 | 0.83 | OK |  |  |
| 91 | 47 min |  | 2026-11-30 06:41, without VAD | 4.9 min | 3398 | 73 | 0.89 | OK |  |  |
| 92 | 56 min |  | 2026-11-30 06:47, without VAD | 6.0 min | 4094 | 74 | 0.89 | OK |  |  |
| 93 | 48 min |  | 2026-11-30 06:52, without VAD | 5.4 min | 3685 | 76 | 0.86 | OK |  |  |
| 94 | 54 min |  | 2026-11-30 06:58, without VAD | 6.1 min | 4168 | 77 | 0.89 | OK |  |  |
| 95 | 52 min |  | 2026-11-30 07:04, without VAD | 5.7 min | 3811 | 74 | 0.87 | OK |  |  |
| 96 | 46 min |  | 2026-11-30 07:09, without VAD | 5.1 min | 3501 | 75 | 0.88 | OK |  |  |
| 97 | 52 min |  | 2026-11-30 07:15, without VAD | 5.8 min | 4053 | 78 | 0.87 | OK |  |  |
| 98 | 57 min |  | 2026-11-30 07:21, without VAD | 6.3 min | 4153 | 73 | 0.90 | OK |  |  |
| 99 | 48 min |  | 2026-11-30 07:26, without VAD | 5.4 min | 3790 | 78 | 0.90 | OK |  |  |
| 100 | 53 min |  | 2026-11-30 07:32, without VAD | 5.9 min | 4052 | 76 | 0.89 | OK |  |  |
| 101 | 44 min |  | 2026-11-30 07:37, without VAD | 4.9 min | 3067 | 70 | 0.89 | OK |  |  |
| 102 | 49 min |  | 2026-11-30 07:43, without VAD | 5.6 min | 3836 | 78 | 0.89 | OK |  |  |
| 103 | 47 min |  | 2026-11-30 07:48, without VAD | 5.3 min | 3520 | 74 | 0.84 | OK |  |  |
| 104 | 43 min |  | 2026-11-30 07:53, without VAD | 4.7 min | 3165 | 73 | 0.86 | OK |  |  |
| 105 | 47 min |  | 2026-11-30 07:58, without VAD | 5.3 min | 3766 | 80 | 0.88 | OK |  |  |
| 106 | 41 min |  | 2026-11-30 08:03, without VAD | 4.8 min | 3288 | 80 | 0.89 | OK |  |  |
| 107 | 47 min |  | 2026-11-30 08:08, without VAD | 5.5 min | 3730 | 80 | 0.88 | OK |  |  |
| 108 | 50 min |  | 2026-11-30 08:15, without VAD | 6.3 min | 3760 | 75 | 0.87 | OK |  |  |
| 109 | 50 min |  | 2026-11-30 08:20, without VAD | 5.9 min | 3789 | 76 | 0.90 | OK |  |  |
| 110 | 50 min |  | 2026-11-30 09:03, without VAD | 5.8 min | 3882 | 78 | 0.89 | OK |  |  |
| 111 | 52 min |  | 2026-11-30 09:09, without VAD | 6.2 min | 4175 | 80 | 0.88 | OK |  |  |
| 112 | 56 min |  | 2026-11-30 09:16, without VAD | 6.8 min | 4631 | 83 | 0.88 | OK |  |  |
| 113 | 55 min |  | 2026-11-30 09:22, without VAD | 6.7 min | 4430 | 81 | 0.87 | OK |  |  |
| 114 | 54 min |  | 2026-11-30 09:29, without VAD | 6.7 min | 4117 | 77 | 0.87 | OK |  |  |
| 115 | 57 min |  | 2026-11-30 09:36, without VAD | 6.9 min | 4619 | 80 | 0.90 | OK |  |  |
| 116 | 54 min |  | 2026-11-30 09:42, without VAD | 6.5 min | 4307 | 80 | 0.88 | OK |  |  |
| 117 | 49 min |  | 2026-11-30 09:49, without VAD | 6.1 min | 4013 | 81 | 0.88 | OK |  |  |
| 118 | 58 min |  | 2026-11-30 09:55, without VAD | 7.0 min | 4393 | 76 | 0.87 | OK |  |  |
| 119 | 61 min |  | 2026-11-30 10:03, without VAD | 7.8 min | 4535 | 75 | 0.88 | OK |  |  |
| 120 | 62 min |  | 2026-11-30 10:11, without VAD | 7.5 min | 4420 | 71 | 0.88 | OK |  |  |
| 121 | 66 min |  | 2026-11-30 10:19, without VAD | 8.2 min | 5192 | 79 | 0.87 | OK |  |  |
| 122 | 61 min |  | 2026-11-30 10:27, without VAD | 7.7 min | 4954 | 82 | 0.75 | OK |  |  |
| 123 | 63 min |  | 2026-11-30 10:34, without VAD | 7.7 min | 4872 | 77 | 0.83 | OK |  |  |
| 124 | 65 min |  | 2026-11-30 10:42, without VAD | 7.8 min | 5188 | 80 | 0.86 | OK |  |  |
| 125 | 66 min |  | 2026-11-30 10:50, without VAD | 8.0 min | 4893 | 74 | 0.84 | OK |  |  |
| 126 | 66 min |  | 2026-11-30 10:58, without VAD | 7.8 min | 5103 | 77 | 0.88 | OK |  |  |
| 127 | 67 min |  | 2026-11-30 11:07, without VAD | 8.8 min | 5214 | 78 | 0.85 | OK |  |  |
| 128 | 62 min |  | 2026-11-30 11:15, without VAD | 8.5 min | 5074 | 82 | 0.82 | OK |  |  |
| 129 | 57 min |  | 2026-11-30 11:23, without VAD | 7.8 min | 4723 | 82 | 0.87 | OK |  |  |
| 130 | 62 min |  | 2026-11-30 11:31, without VAD | 7.9 min | 4964 | 80 | 0.86 | OK |  |  |
| 131 | 61 min |  | 2026-11-30 11:39, without VAD | 7.5 min | 4509 | 74 | 0.85 | OK |  |  |
| 132 | 58 min |  | 2026-11-30 11:46, without VAD | 7.1 min | 4478 | 77 | 0.84 | OK |  |  |
| 133 | 56 min |  | 2026-11-30 11:52, without VAD | 6.7 min | 4204 | 75 | 0.87 | OK |  |  |
| 134 | 52 min |  | 2026-11-30 11:59, without VAD | 6.3 min | 3783 | 73 | 0.84 | OK |  |  |
| 135 | 54 min |  | 2026-11-30 12:06, without VAD | 6.9 min | 4055 | 75 | 0.90 | OK |  |  |
| 136 | 57 min |  | 2026-11-30 12:13, without VAD | 7.3 min | 4227 | 74 | 0.91 | OK |  |  |
| 137 | 51 min |  | 2026-11-30 12:20, without VAD | 6.8 min | 3794 | 74 | 0.82 | OK |  |  |
| 138 | 54 min |  | 2026-11-30 12:27, without VAD | 7.1 min | 4337 | 80 | 0.90 | OK |  |  |
| 139 | 42 min |  | 2026-11-30 12:32, without VAD | 5.0 min | 3092 | 73 | 0.92 | OK |  |  |
| 140 | 44 min |  | 2026-11-30 12:38, without VAD | 5.8 min | 3541 | 81 | 0.91 | OK |  |  |
| 141 | 46 min |  | 2026-11-30 12:44, without VAD | 6.4 min | 4045 | 88 | 0.88 | OK |  |  |
| 142 | 49 min |  | 2026-11-30 12:50, without VAD | 5.7 min | 3583 | 73 | 0.83 | OK |  |  |
| 143 | 50 min |  | 2026-11-30 12:56, without VAD | 6.1 min | 3614 | 72 | 0.87 | OK |  |  |
| 144 | 50 min |  | 2026-11-30 13:01, without VAD | 5.6 min | 3449 | 69 | 0.88 | OK |  |  |
| 145 | 56 min |  | 2026-11-30 13:08, without VAD | 6.8 min | 4246 | 76 | 0.86 | OK |  |  |
| 146 | 48 min |  | 2026-11-30 13:14, without VAD | 5.7 min | 3640 | 76 | 0.87 | OK |  |  |
| 147 | 42 min |  | 2026-11-30 13:19, without VAD | 5.0 min | 3184 | 75 | 0.85 | OK |  |  |
| 148 | 45 min |  | 2026-11-30 13:24, without VAD | 5.1 min | 3007 | 67 | 0.86 | OK |  |  |
| 149 | 44 min |  | 2026-11-30 13:30, without VAD | 5.5 min | 3256 | 74 | 0.86 | OK |  |  |
| 150 | 49 min |  | 2026-11-30 13:35, without VAD | 5.6 min | 3543 | 72 | 0.89 | OK |  |  |
| 151 | 56 min |  | 2026-11-30 13:42, without VAD | 6.6 min | 4334 | 78 | 0.85 | OK |  |  |
| 152 | 50 min |  | 2026-11-30 13:48, without VAD | 6.1 min | 3737 | 74 | 0.87 | OK |  |  |
| 153 | 47 min |  | 2026-11-30 13:54, without VAD | 5.7 min | 3498 | 74 | 0.84 | OK |  |  |
| 154 | 47 min |  | 2026-11-30 13:59, without VAD | 5.5 min | 3353 | 71 | 0.87 | OK |  |  |
| 155 | 44 min |  | 2026-11-30 14:04, without VAD | 5.3 min | 3291 | 74 | 0.84 | OK |  |  |
| 156 | 50 min |  | 2026-11-30 14:10, without VAD | 6.1 min | 3654 | 73 | 0.87 | OK |  |  |
| 157 | 50 min |  | 2026-11-30 14:16, without VAD | 6.1 min | 3978 | 79 | 0.87 | OK |  |  |
| 158 | 49 min |  | 2026-11-30 14:22, without VAD | 6.0 min | 3702 | 75 | 0.87 | OK |  |  |
| 159 | 50 min |  | 2026-11-30 14:29, without VAD | 6.3 min | 4069 | 81 | 0.86 | OK |  |  |
| 160 | 53 min |  | 2026-11-30 14:36, without VAD | 7.2 min | 4177 | 79 | 0.84 | OK |  |  |
| 161 | 50 min |  | 2026-11-30 14:41, without VAD | 5.5 min | 3587 | 71 | 0.87 | OK |  |  |
| 162 | 51 min |  | 2026-11-30 14:48, without VAD | 6.3 min | 3819 | 75 | 0.87 | OK |  |  |
| 163 | 52 min |  | 2026-11-30 14:54, without VAD | 6.1 min | 4064 | 79 | 0.85 | OK |  |  |
| 164 | 55 min |  | 2026-11-30 15:01, without VAD | 7.0 min | 4029 | 73 | 0.82 | OK |  |  |
| 165 | 51 min |  | 2026-11-30 15:08, without VAD | 7.0 min | 4082 | 79 | 0.86 | OK |  |  |
| 166 | 54 min |  | 2026-11-30 15:15, without VAD | 7.4 min | 4449 | 82 | 0.87 | OK |  |  |
| 167 | 52 min |  | 2026-11-30 15:22, without VAD | 6.4 min | 4219 | 82 | 0.87 | OK |  |  |
| 168 | 50 min |  | 2026-11-30 15:28, without VAD | 6.3 min | 3694 | 73 | 0.86 | OK |  |  |
| 169 | 49 min |  | 2026-11-30 15:34, without VAD | 6.0 min | 3707 | 76 | 0.87 | OK |  |  |
| 170 | 21 min |  | 2026-11-30 15:36, without VAD | 2.2 min | 1444 | 68 | 0.88 | OK |  |  |
| 171 | 50 min |  | 2026-11-30 15:42, without VAD | 5.9 min | 3698 | 74 | 0.85 | OK |  |  |
| 172 | 50 min |  | 2026-11-30 15:48, without VAD | 5.9 min | 3674 | 73 | 0.84 | OK |  |  |
| 173 | 47 min |  | 2026-11-30 15:54, without VAD | 5.6 min | 3548 | 76 | 0.84 | OK |  |  |
| 174 | 51 min |  | 2026-11-30 16:00, without VAD | 6.3 min | 3804 | 74 | 0.84 | OK |  |  |
| 175 | 49 min |  | 2026-11-30 16:06, without VAD | 5.7 min | 3670 | 75 | 0.83 | OK |  |  |
| 176 | 29 min |  | 2026-11-30 16:09, without VAD | 3.4 min | 2161 | 74 | 0.84 | OK |  |  |
| 177 | 51 min |  | 2026-11-30 16:15, without VAD | 6.2 min | 3960 | 78 | 0.86 | OK |  |  |
| 178 | 51 min |  | 2026-11-30 16:21, without VAD | 6.2 min | 3920 | 77 | 0.81 | OK |  |  |
| 179 | 42 min |  | 2026-11-30 16:27, without VAD | 5.2 min | 3428 | 82 | 0.83 | OK |  |  |
| 180 | 55 min |  | 2026-11-30 16:34, without VAD | 7.0 min | 4322 | 79 | 0.85 | OK |  |  |
| 181 | 47 min |  | 2026-11-30 16:39, without VAD | 5.5 min | 3526 | 75 | 0.87 | OK |  |  |
| 182 | 50 min |  | 2026-11-30 16:45, without VAD | 5.8 min | 3819 | 76 | 0.87 | OK |  |  |
| 183 | 45 min |  | 2026-11-30 16:50, without VAD | 5.3 min | 3427 | 75 | 0.86 | OK |  |  |
| 184 | 41 min |  | 2026-11-30 16:55, without VAD | 4.6 min | 2893 | 70 | 0.87 | OK |  |  |
| 185 | 43 min |  | 2026-11-30 17:00, without VAD | 4.9 min | 3060 | 71 | 0.87 | OK |  |  |
| 186 | 53 min |  | 2026-11-30 17:06, without VAD | 6.4 min | 4025 | 75 | 0.85 | OK |  |  |
| 187 | 45 min |  | 2026-11-30 17:12, without VAD | 6.0 min | 3422 | 75 | 0.89 | OK |  |  |
| 188 | 43 min |  | 2026-11-30 17:18, without VAD | 5.6 min | 3025 | 71 | 0.87 | OK |  |  |
| 189 | 47 min |  | 2026-11-30 17:24, without VAD | 6.4 min | 3587 | 76 | 0.86 | OK |  |  |
| 190 | 49 min |  | 2026-11-30 17:31, without VAD | 6.6 min | 3583 | 74 | 0.87 | OK |  |  |
| 191 | 58 min |  | 2026-11-30 17:39, without VAD | 7.9 min | 4408 | 76 | 0.87 | OK |  |  |
| 192 | 52 min |  | 2026-11-30 17:46, without VAD | 7.1 min | 3840 | 74 | 0.85 | OK |  |  |
| 193 | 47 min |  | 2026-11-30 17:52, without VAD | 6.5 min | 3456 | 73 | 0.88 | OK |  |  |
| 194 | 49 min |  | 2026-11-30 17:59, without VAD | 7.1 min | 3630 | 74 | 0.85 | OK |  |  |
| 195 | 54 min |  | 2026-11-30 18:06, without VAD | 6.9 min | 3663 | 68 | 0.81 | OK |  |  |
| 196 | 52 min |  | 2026-11-30 18:12, without VAD | 6.2 min | 3961 | 77 | 0.86 | OK |  |  |
| 197 | 51 min |  | 2026-11-30 18:19, without VAD | 6.7 min | 4241 | 82 | 0.83 | OK |  |  |
| 198 | 57 min |  | 2026-11-30 18:26, without VAD | 6.6 min | 4304 | 76 | 0.83 | OK |  |  |
| 199 | 62 min |  | 2026-11-30 18:49, without VAD | 23.1 min | 3635 | 58 | 0.54 | FLAGGED: only 58 words per min; segment repeated 9x; 1-word loop 10x at 46.7 min; mean confidence 0.54 |  |  |
| 200 | 57 min |  | 2026-11-30 18:56, without VAD | 6.9 min | 4115 | 72 | 0.87 | OK |  |  |
| 201 | 53 min |  | 2026-11-30 19:02, without VAD | 6.8 min | 4116 | 78 | 0.85 | OK |  |  |
| 202 | 55 min |  | 2026-11-30 19:09, without VAD | 6.8 min | 4192 | 76 | 0.90 | OK |  |  |
| 203 | 59 min |  | 2026-11-30 19:16, without VAD | 7.3 min | 4404 | 75 | 0.77 | OK |  |  |
| 204 | 59 min |  | 2026-11-30 19:24, without VAD | 7.4 min | 4520 | 77 | 0.87 | OK |  |  |
| 205 | 63 min |  | 2026-11-30 19:31, without VAD | 7.4 min | 4751 | 75 | 0.88 | OK |  |  |
| 206 | 60 min |  | 2026-11-30 19:39, without VAD | 7.5 min | 4726 | 79 | 0.89 | OK |  |  |
| 207 | 63 min |  | 2026-11-30 19:47, without VAD | 8.3 min | 4597 | 73 | 0.74 | OK |  |  |
| 208 | 52 min |  | 2026-11-30 19:53, without VAD | 6.1 min | 3993 | 76 | 0.85 | OK |  |  |
| 209 | 63 min |  | 2026-11-30 20:01, without VAD | 7.5 min | 4494 | 72 | 0.86 | OK |  |  |
| 210 | 61 min |  | 2026-11-30 20:08, without VAD | 7.3 min | 4506 | 73 | 0.84 | OK |  |  |
| 211 | 62 min |  | 2026-11-30 20:16, without VAD | 8.0 min | 4263 | 68 | 0.70 | OK |  |  |
| 212 | 62 min |  | 2026-11-30 20:24, without VAD | 8.1 min | 4963 | 80 | 0.84 | OK |  |  |
| 213 | 59 min |  | 2026-11-30 20:32, without VAD | 8.0 min | 4440 | 75 | 0.84 | OK |  |  |
| 214 | 61 min |  | 2026-11-30 20:40, without VAD | 7.8 min | 4530 | 75 | 0.83 | OK |  |  |
| 215 | 61 min |  | 2026-11-30 20:47, without VAD | 7.3 min | 4537 | 75 | 0.84 | OK |  |  |
| 216 | 60 min |  | 2026-11-30 20:54, without VAD | 7.1 min | 4689 | 78 | 0.87 | OK |  |  |
| 217 | 57 min |  | 2026-11-30 21:01, without VAD | 6.6 min | 4302 | 76 | 0.83 | OK |  |  |
| 218 | 55 min |  | 2026-11-30 21:07, without VAD | 6.4 min | 4006 | 73 | 0.79 | OK |  |  |
| 219 | 52 min |  | 2026-11-30 21:13, without VAD | 6.1 min | 3808 | 74 | 0.86 | OK |  |  |
| 220 | 52 min |  | 2026-11-30 21:20, without VAD | 6.3 min | 3915 | 75 | 0.87 | OK |  |  |
| 221 | 54 min |  | 2026-11-30 21:26, without VAD | 6.3 min | 4066 | 76 | 0.86 | OK |  |  |
| 222 | 47 min |  | 2026-11-30 21:31, without VAD | 5.5 min | 3544 | 75 | 0.85 | OK |  |  |
| 223 | 54 min |  | 2026-11-30 21:38, without VAD | 6.3 min | 4026 | 75 | 0.86 | OK |  |  |
| 224 | 54 min |  | 2026-11-30 21:44, without VAD | 6.3 min | 3967 | 74 | 0.84 | OK |  |  |
| 225 | 47 min |  | 2026-11-30 21:49, without VAD | 5.4 min | 3525 | 75 | 0.88 | OK |  |  |
| 226 | 48 min |  | 2026-11-30 21:55, without VAD | 6.0 min | 3717 | 78 | 0.87 | OK |  |  |
| 227 | 47 min |  | 2026-11-30 22:01, without VAD | 5.5 min | 3490 | 74 | 0.87 | OK |  |  |
| 228 | 47 min |  | 2026-11-30 22:06, without VAD | 5.6 min | 3457 | 74 | 0.88 | OK |  |  |
| 229 | 53 min |  | 2026-11-30 22:13, without VAD | 6.3 min | 4342 | 81 | 0.87 | OK |  |  |
| 230 | 47 min |  | 2026-11-30 22:18, without VAD | 5.2 min | 3514 | 74 | 0.88 | OK |  |  |
| 231 | 47 min |  | 2026-11-30 22:23, without VAD | 5.2 min | 3536 | 75 | 0.88 | OK |  |  |
| 232 | 45 min |  | 2026-11-30 22:28, without VAD | 5.1 min | 3404 | 75 | 0.88 | OK |  |  |
| 233 | 47 min |  | 2026-11-30 22:33, without VAD | 5.0 min | 3385 | 72 | 0.86 | OK |  |  |
| 234 | 43 min |  | 2026-11-30 22:38, without VAD | 4.8 min | 3304 | 76 | 0.88 | OK |  |  |
| 235 | 47 min |  | 2026-11-30 22:43, without VAD | 5.0 min | 3381 | 71 | 0.87 | OK |  |  |
| 236 | 47 min |  | 2026-11-30 22:48, without VAD | 5.2 min | 3682 | 79 | 0.85 | OK |  |  |
| 237 | 45 min |  | 2026-11-30 22:54, without VAD | 5.5 min | 3633 | 81 | 0.94 | OK |  |  |
| 238 | 49 min |  | 2026-11-30 22:59, without VAD | 5.5 min | 3710 | 76 | 0.86 | OK |  |  |
| 239 | 46 min |  | 2026-11-30 23:04, without VAD | 5.0 min | 3436 | 75 | 0.86 | OK |  |  |
| 240 | 29 min |  | 2026-11-30 23:07, without VAD | 3.3 min | 2223 | 76 | 0.86 | OK |  |  |
| 241 | 46 min |  | 2026-11-30 23:12, without VAD | 5.1 min | 3532 | 77 | 0.87 | OK |  |  |
| 242 | 46 min |  | 2026-11-30 23:17, without VAD | 4.9 min | 3332 | 73 | 0.85 | OK |  |  |
| 243 | 50 min |  | 2026-11-30 23:23, without VAD | 5.6 min | 3596 | 73 | 0.84 | OK |  |  |
| 244 | 51 min |  | 2026-11-30 23:30, without VAD | 7.4 min | 4203 | 82 | 0.82 | OK |  |  |
| 245 | 49 min |  | 2026-11-30 23:36, without VAD | 5.9 min | 3824 | 78 | 0.83 | OK |  |  |
| 246 | 54 min |  | 2026-11-30 23:42, without VAD | 5.8 min | 3845 | 71 | 0.80 | OK |  |  |
| 247 | 53 min |  | 2026-11-30 23:48, without VAD | 6.0 min | 4069 | 77 | 0.85 | OK |  |  |
| 248 | 57 min |  | 2026-11-30 23:55, without VAD | 6.8 min | 4276 | 75 | 0.84 | OK |  |  |
| 249 | 52 min |  | 2026-12-01 00:01, without VAD | 5.7 min | 3854 | 74 | 0.84 | OK |  |  |
| 250 | 52 min |  | 2026-12-01 00:07, without VAD | 6.7 min | 3900 | 75 | 0.89 | OK |  |  |
| 251 | 54 min |  | 2026-12-01 00:13, without VAD | 6.0 min | 3939 | 73 | 0.86 | OK |  |  |
| 252 | 52 min |  | 2026-12-01 00:20, without VAD | 6.2 min | 4004 | 76 | 0.85 | OK |  |  |
| 253 | 54 min |  | 2026-12-01 00:26, without VAD | 6.6 min | 4326 | 80 | 0.83 | OK |  |  |
| 254 | 51 min |  | 2026-12-01 00:32, without VAD | 5.6 min | 3611 | 71 | 0.84 | OK |  |  |
| 255 | 52 min |  | 2026-12-01 00:38, without VAD | 5.7 min | 3757 | 72 | 0.84 | OK |  |  |
| 256 | 56 min |  | 2026-12-01 00:45, without VAD | 7.3 min | 4531 | 81 | 0.90 | OK |  |  |
| 257 | 57 min |  | 2026-12-01 00:52, without VAD | 6.9 min | 4402 | 77 | 0.84 | OK |  |  |
| 258 | 50 min |  | 2026-12-01 00:59, without VAD | 7.0 min | 3833 | 77 | 0.83 | OK |  |  |
| 259 | 51 min |  | 2026-12-01 01:05, without VAD | 6.4 min | 3850 | 75 | 0.84 | OK |  |  |
| 260 | 48 min |  | 2026-12-01 01:11, without VAD | 5.6 min | 3625 | 76 | 0.82 | OK |  |  |
| 261 | 49 min |  | 2026-12-01 01:16, without VAD | 5.6 min | 3728 | 76 | 0.83 | OK |  |  |
| 262 | 51 min |  | 2026-12-01 01:22, without VAD | 6.0 min | 3981 | 78 | 0.83 | OK |  |  |
| 263 | 49 min |  | 2026-12-01 01:28, without VAD | 5.6 min | 3760 | 77 | 0.82 | OK |  |  |
| 264 | 50 min |  | 2026-12-01 01:34, without VAD | 6.2 min | 4049 | 81 | 0.83 | OK |  |  |
| 265 | 46 min |  | 2026-12-01 01:40, without VAD | 5.4 min | 3663 | 79 | 0.79 | OK |  |  |
| 266 | 49 min |  | 2026-12-01 01:45, without VAD | 5.8 min | 3964 | 80 | 0.81 | OK |  |  |
| 267 | 49 min |  | 2026-12-01 01:51, without VAD | 5.2 min | 3545 | 73 | 0.83 | OK |  |  |
| 268 | 46 min |  | 2026-12-01 01:56, without VAD | 5.0 min | 3265 | 70 | 0.79 | OK |  |  |
| 269 | 45 min |  | 2026-12-01 02:01, without VAD | 5.6 min | 3381 | 74 | 0.80 | OK |  |  |
| 270 | 49 min |  | 2026-12-01 02:07, without VAD | 5.5 min | 3584 | 74 | 0.82 | OK |  |  |
| 271 | 47 min |  | 2026-12-01 02:12, without VAD | 5.3 min | 3647 | 78 | 0.79 | OK |  |  |
| 272 | 42 min |  | 2026-12-01 02:16, without VAD | 4.5 min | 2883 | 69 | 0.80 | OK |  |  |
| 273 | 45 min |  | 2026-12-01 02:22, without VAD | 5.1 min | 3351 | 75 | 0.87 | OK |  |  |
| 274 | 42 min |  | 2026-12-01 02:26, without VAD | 4.7 min | 3300 | 78 | 0.88 | OK |  |  |
| 275 | 48 min |  | 2026-12-01 02:32, without VAD | 5.5 min | 3669 | 76 | 0.87 | OK |  |  |
| 276 | 52 min |  | 2026-12-01 02:38, without VAD | 6.0 min | 4077 | 79 | 0.84 | OK |  |  |
| 277 | 50 min |  | 2026-12-01 02:44, without VAD | 6.0 min | 3971 | 79 | 0.85 | OK |  |  |
| 278 | 43 min |  | 2026-12-01 02:49, without VAD | 5.0 min | 3420 | 79 | 0.87 | OK |  |  |
| 279 | 38 min |  | 2026-12-01 02:53, without VAD | 4.5 min | 3131 | 83 | 0.88 | OK |  |  |
| 280 | 39 min |  | 2026-12-01 02:58, without VAD | 4.6 min | 3178 | 82 | 0.86 | OK |  |  |
| 281 | 38 min |  | 2026-12-01 03:02, without VAD | 4.3 min | 2927 | 77 | 0.83 | OK |  |  |
| 282 | 51 min |  | 2026-12-01 03:08, without VAD | 5.5 min | 3733 | 73 | 0.85 | OK |  |  |
| 283 | 51 min |  | 2026-12-01 03:13, without VAD | 5.6 min | 3892 | 76 | 0.88 | OK |  |  |
| 284 | 54 min |  | 2026-12-01 03:20, without VAD | 6.7 min | 4072 | 75 | 0.84 | OK |  |  |
| 285 | 48 min |  | 2026-12-01 03:26, without VAD | 5.6 min | 3657 | 76 | 0.86 | OK |  |  |
| 286 | 55 min |  | 2026-12-01 03:32, without VAD | 6.4 min | 4335 | 78 | 0.87 | OK |  |  |
| 287 | 54 min |  | 2026-12-01 03:38, without VAD | 6.2 min | 4068 | 76 | 0.84 | OK |  |  |
| 288 | 62 min |  | 2026-12-01 03:45, without VAD | 7.2 min | 4635 | 75 | 0.83 | OK |  |  |
| 289 | 61 min |  | 2026-12-01 03:53, without VAD | 7.2 min | 4808 | 79 | 0.88 | OK |  |  |
| 290 | 60 min |  | 2026-12-01 04:00, without VAD | 7.1 min | 4702 | 78 | 0.85 | OK |  |  |
| 291 | 53 min |  | 2026-12-01 04:07, without VAD | 7.0 min | 4398 | 82 | 0.85 | OK |  |  |
| 292 | 63 min |  | 2026-12-01 04:14, without VAD | 7.6 min | 5078 | 80 | 0.82 | OK |  |  |
| 293 | 60 min |  | 2026-12-01 04:21, without VAD | 7.0 min | 4733 | 79 | 0.83 | OK |  |  |
| 294 | 63 min |  | 2026-12-01 04:29, without VAD | 7.6 min | 4814 | 77 | 0.71 | OK |  |  |
| 295 | 62 min |  | 2026-12-01 04:36, without VAD | 6.6 min | 4381 | 70 | 0.86 | OK |  |  |
| 296 | 62 min |  | 2026-12-01 04:43, without VAD | 7.4 min | 5103 | 82 | 0.91 | OK |  |  |
| 297 | 62 min |  | 2026-12-01 04:50, without VAD | 7.2 min | 4940 | 80 | 0.85 | OK |  |  |
| 298 | 57 min |  | 2026-12-01 04:57, without VAD | 6.7 min | 4307 | 75 | 0.86 | OK |  |  |
| 299 | 58 min |  | 2026-12-01 05:04, without VAD | 6.8 min | 4513 | 78 | 0.85 | OK |  |  |
| 300 | 60 min |  | 2026-12-01 05:11, without VAD | 7.1 min | 4544 | 75 | 0.82 | OK |  |  |
| 301 | 59 min |  | 2026-12-01 05:17, without VAD | 6.6 min | 4349 | 74 | 0.84 | OK |  |  |
| 302 | 53 min |  | 2026-12-01 05:24, without VAD | 6.2 min | 4017 | 75 | 0.94 | OK |  |  |
| 303 | 55 min |  | 2026-12-01 05:30, without VAD | 6.0 min | 4167 | 76 | 0.97 | OK |  |  |
| 304 | 47 min |  | 2026-12-01 05:36, without VAD | 5.9 min | 3805 | 81 | 0.96 | OK |  |  |
| 305 | 49 min |  | 2026-12-01 05:41, without VAD | 5.5 min | 3692 | 75 | 0.96 | OK |  |  |
| 306 | 50 min |  | 2026-12-01 05:47, without VAD | 5.5 min | 3597 | 71 | 0.96 | OK |  |  |
| 307 | 45 min |  | 2026-12-01 05:55, without VAD | 8.7 min | 2976 | 65 | 0.58 | FLAGGED: 6 non-Arabic words, first at 19.3 min |  |  |
| 308 | 32 min |  | 2026-12-01 05:59, without VAD | 3.6 min | 2556 | 80 | 0.95 | OK |  |  |
| 309 | 42 min |  | 2026-12-01 06:04, without VAD | 5.0 min | 3456 | 81 | 0.96 | OK |  |  |
| 310 | 46 min |  | 2026-12-01 06:09, without VAD | 5.2 min | 3663 | 80 | 0.95 | OK |  |  |
| 311 | 47 min |  | 2026-12-01 06:14, without VAD | 5.4 min | 3506 | 75 | 0.95 | OK |  |  |
| 312 | 51 min |  | 2026-12-01 06:20, without VAD | 5.6 min | 3708 | 73 | 0.95 | OK |  |  |
| 313 | 57 min |  | 2026-12-01 06:28, without VAD | 7.6 min | 4433 | 77 | 0.80 | OK |  |  |
| 314 | 46 min |  | 2026-12-01 06:33, without VAD | 5.4 min | 3436 | 75 | 0.71 | OK |  |  |
| 315 | 50 min |  | 2026-12-01 06:39, without VAD | 5.6 min | 3833 | 77 | 0.96 | OK |  |  |
| 316 | 44 min |  | 2026-12-01 06:44, without VAD | 5.6 min | 3428 | 78 | 0.88 | OK |  |  |
| 317 | 53 min |  | 2026-12-01 06:50, without VAD | 6.0 min | 4017 | 75 | 0.95 | OK |  |  |
| 318 | 47 min |  | 2026-12-01 06:56, without VAD | 6.2 min | 3918 | 84 | 0.94 | OK |  |  |
| 319 | 48 min |  | 2026-12-01 07:02, without VAD | 5.4 min | 3801 | 80 | 0.97 | OK |  |  |
| 320 | 48 min |  | 2026-12-01 07:09, without VAD | 6.9 min | 3856 | 80 | 0.97 | OK |  |  |
| 321 | 46 min |  | 2026-12-01 07:14, without VAD | 5.1 min | 3518 | 77 | 0.95 | OK |  |  |
| 322 | 48 min |  | 2026-12-01 07:19, without VAD | 5.5 min | 3566 | 75 | 0.96 | OK |  |  |
| 323 | 49 min |  | 2026-12-01 07:25, without VAD | 5.4 min | 3837 | 79 | 0.96 | OK |  |  |
| 324 | 50 min |  | 2026-12-01 07:30, without VAD | 5.3 min | 3750 | 75 | 0.97 | OK |  |  |
| 325 | 53 min |  | 2026-12-01 07:36, without VAD | 6.0 min | 4237 | 80 | 0.96 | OK |  |  |
| 326 | 53 min |  | 2026-12-01 07:42, without VAD | 5.9 min | 3806 | 72 | 0.97 | OK |  |  |
| 327 | 49 min |  | 2026-12-01 07:48, without VAD | 5.8 min | 3603 | 74 | 0.96 | OK |  |  |
| 328 | 52 min |  | 2026-12-01 07:54, without VAD | 6.5 min | 4281 | 82 | 0.96 | OK |  |  |
| 329 | 51 min |  | 2026-12-01 08:00, without VAD | 5.9 min | 3982 | 78 | 0.95 | OK |  |  |
| 330 | 52 min |  | 2026-12-01 08:06, without VAD | 6.0 min | 4033 | 77 | 0.96 | OK |  |  |
| 331 | 45 min |  | 2026-12-01 08:11, without VAD | 5.1 min | 3393 | 76 | 0.97 | OK |  |  |
| 332 | 50 min |  | 2026-12-01 08:17, without VAD | 6.1 min | 4135 | 82 | 0.95 | OK |  |  |
| 333 | 51 min |  | 2026-12-01 08:24, without VAD | 6.2 min | 4046 | 79 | 0.97 | OK |  |  |
| 334 | 48 min |  | 2026-12-01 08:30, without VAD | 5.9 min | 3617 | 75 | 0.97 | OK |  |  |
| 335 | 48 min |  | 2026-12-01 08:35, without VAD | 5.7 min | 3737 | 78 | 0.96 | OK |  |  |
| 336 | 44 min |  | 2026-12-01 08:40, without VAD | 5.1 min | 3433 | 77 | 0.96 | OK |  |  |
| 337 | 43 min |  | 2026-12-01 08:45, without VAD | 4.8 min | 3069 | 71 | 0.97 | OK |  |  |
| 338 | 41 min |  | 2026-12-01 08:50, without VAD | 5.2 min | 3342 | 81 | 0.83 | OK |  |  |
| 339 | 43 min |  | 2026-12-01 08:56, without VAD | 5.2 min | 3120 | 73 | 0.81 | OK |  |  |
| 340 | 43 min |  | 2026-12-01 09:01, without VAD | 5.3 min | 3572 | 82 | 0.86 | OK |  |  |
| 341 | 43 min |  | 2026-12-01 09:06, without VAD | 5.2 min | 3139 | 74 | 0.84 | OK |  |  |
| 342 | 44 min |  | 2026-12-01 09:11, without VAD | 4.9 min | 3184 | 72 | 0.87 | OK |  |  |
| 343 | 42 min |  | 2026-12-01 09:16, without VAD | 4.9 min | 3148 | 75 | 0.88 | OK |  |  |
| 344 | 43 min |  | 2026-12-01 09:21, without VAD | 4.7 min | 2916 | 68 | 0.81 | OK |  |  |
| 345 | 43 min |  | 2026-12-01 09:26, without VAD | 5.6 min | 3490 | 81 | 0.82 | OK |  |  |
| 346 | 43 min |  | 2026-12-01 09:31, without VAD | 4.9 min | 3183 | 74 | 0.87 | OK |  |  |
| 347 | 45 min |  | 2026-12-01 09:37, without VAD | 6.0 min | 3468 | 77 | 0.81 | OK |  |  |
| 348 | 41 min |  | 2026-12-01 09:43, without VAD | 6.0 min | 2991 | 72 | 0.75 | OK |  |  |
| 349 | 46 min |  | 2026-12-01 09:49, without VAD | 5.7 min | 3403 | 74 | 0.77 | OK |  |  |
| 350 | 43 min |  | not recorded | not recorded | 3598 | 83 | 0.82 | OK |  |  |
| 351 | 38 min |  | 2026-12-01 10:01, without VAD | 5.8 min | 3025 | 79 | 0.76 | OK |  |  |
| 352 | 41 min |  | 2026-12-01 10:07, without VAD | 5.6 min | 3173 | 77 | 0.78 | OK |  |  |
| 353 | 42 min |  | 2026-12-01 10:12, without VAD | 4.6 min | 3188 | 76 | 0.97 | OK |  |  |
| 354 | 44 min |  | 2026-12-01 10:17, without VAD | 5.2 min | 3463 | 78 | 0.88 | OK |  |  |
| 355 | 52 min |  | 2026-12-01 10:24, without VAD | 6.8 min | 4350 | 83 | 0.91 | OK |  |  |
| 356 | 51 min |  | 2026-12-01 10:30, without VAD | 6.8 min | 4239 | 83 | 0.81 | OK |  |  |
| 357 | 52 min |  | 2026-12-01 10:37, without VAD | 6.8 min | 4330 | 84 | 0.83 | OK |  |  |
| 358 | 53 min |  | 2026-12-01 10:44, without VAD | 6.4 min | 4254 | 81 | 0.84 | OK |  |  |
| 359 | 58 min |  | not recorded | not recorded | 3925 | 68 | 0.96 | FLAGGED: last 8.6 min without text |  |  |
| 360 | 58 min |  | 2026-12-01 10:57, without VAD | 7.6 min | 4504 | 78 | 0.76 | OK |  |  |
| 361 | 56 min |  | 2026-12-01 11:04, without VAD | 6.8 min | 4392 | 79 | 0.83 | OK |  |  |
| 362 | 59 min |  | 2026-12-01 11:11, without VAD | 7.0 min | 4863 | 83 | 0.96 | OK |  |  |
| 363 | 62 min |  | 2026-12-01 11:19, without VAD | 7.5 min | 5166 | 83 | 0.95 | OK |  |  |
| 364 | 58 min |  | 2026-12-01 11:26, without VAD | 6.9 min | 4732 | 81 | 0.95 | OK |  |  |
| 365 | 57 min |  | 2026-12-01 11:33, without VAD | 7.9 min | 4578 | 80 | 0.96 | OK |  |  |
| 366 | 58 min |  | 2026-12-01 11:41, without VAD | 7.6 min | 4695 | 81 | 0.96 | OK |  |  |
| 367 | 51 min |  | 2026-12-01 11:47, without VAD | 6.3 min | 3982 | 78 | 0.96 | OK |  |  |
| 368 | 59 min |  | 2026-12-01 11:55, without VAD | 7.8 min | 4835 | 81 | 0.96 | OK |  |  |
| 369 | 60 min |  | 2026-12-01 12:03, without VAD | 7.9 min | 5007 | 84 | 0.97 | OK |  |  |
| 370 | 59 min |  | 2026-12-01 12:12, without VAD | 8.8 min | 4948 | 84 | 0.94 | OK |  |  |
| 371 | 63 min |  | 2026-12-01 12:21, without VAD | 9.2 min | 4921 | 78 | 0.88 | OK |  |  |
| 372 | 59 min |  | 2026-12-01 12:29, without VAD | 7.8 min | 4476 | 75 | 0.94 | OK |  |  |
| 373 | 62 min |  | 2026-12-01 12:37, without VAD | 8.3 min | 4545 | 73 | 0.91 | OK |  |  |
| 374 | 61 min |  | 2026-12-01 12:44, without VAD | 7.1 min | 4780 | 78 | 0.97 | OK |  |  |
| 375 | 58 min |  | 2026-12-01 12:52, without VAD | 7.7 min | 4643 | 80 | 0.96 | OK |  |  |
| 376 | 49 min |  | 2026-12-01 12:59, without VAD | 6.7 min | 4199 | 85 | 0.97 | OK |  |  |
| 377 | 62 min |  | 2026-12-01 13:06, without VAD | 7.5 min | 5050 | 81 | 0.96 | OK |  |  |
| 378 | 61 min |  | 2026-12-01 13:14, without VAD | 8.4 min | 5101 | 84 | 0.96 | OK |  |  |
| 379 | 61 min |  | 2026-12-01 13:22, without VAD | 8.0 min | 4682 | 76 | 0.96 | OK |  |  |
| 380 | 55 min |  | 2026-12-01 13:29, without VAD | 6.9 min | 4285 | 78 | 0.97 | OK |  |  |
| 381 | 56 min |  | 2026-12-01 13:36, without VAD | 6.5 min | 4241 | 76 | 0.95 | OK |  |  |
| 382 | 56 min |  | 2026-12-01 13:43, without VAD | 6.8 min | 4157 | 75 | 0.96 | OK |  |  |
| 383 | 49 min |  | 2026-12-01 13:48, without VAD | 5.6 min | 3675 | 76 | 0.89 | OK |  |  |
| 384 | 50 min |  | 2026-12-01 13:56, without VAD | 7.3 min | 4032 | 80 | 0.78 | OK |  |  |
| 385 | 51 min |  | 2026-12-01 14:02, without VAD | 6.6 min | 4150 | 81 | 0.84 | OK |  |  |
| 386 | 56 min |  | 2026-12-01 14:09, without VAD | 6.8 min | 4484 | 80 | 0.97 | OK |  |  |
| 387 | 46 min |  | 2026-12-01 14:14, without VAD | 5.4 min | 3632 | 79 | 0.88 | OK |  |  |
| 388 | 49 min |  | 2026-12-01 14:21, without VAD | 6.7 min | 4618 | 95 | 0.84 | OK |  |  |
| 389 | 46 min |  | 2026-12-01 14:27, without VAD | 6.2 min | 3683 | 80 | 0.86 | OK |  |  |
| 390 | 41 min |  | 2026-12-01 14:32, without VAD | 4.9 min | 3312 | 80 | 0.84 | OK |  |  |
| 391 | 62 min |  | 2026-12-01 14:41, without VAD | 8.9 min | 5444 | 87 | 0.92 | OK |  |  |
| 392 | 46 min |  | 2026-12-01 14:47, without VAD | 5.6 min | 3639 | 79 | 0.79 | OK |  |  |
| 393 | 46 min |  | 2026-12-01 14:52, without VAD | 5.6 min | 3493 | 75 | 0.92 | OK |  |  |
| 394 | 41 min |  | 2026-12-01 14:58, without VAD | 5.7 min | 3429 | 83 | 0.88 | OK |  |  |
| 395 | 45 min |  | 2026-12-01 15:03, without VAD | 5.3 min | 3546 | 79 | 0.86 | OK |  |  |
| 396 | 47 min |  | 2026-12-01 15:09, without VAD | 5.9 min | 3638 | 77 | 0.86 | OK |  |  |
| 397 | 57 min |  | 2026-12-01 15:16, without VAD | 6.6 min | 4039 | 71 | 0.84 | OK |  |  |
| 398 | 46 min |  | 2026-12-01 15:22, without VAD | 5.8 min | 3584 | 78 | 0.97 | OK |  |  |
| 399 | 52 min |  | 2026-12-01 15:28, without VAD | 6.3 min | 3853 | 75 | 0.96 | OK |  |  |
| 400 | 43 min |  | 2026-12-01 15:34, without VAD | 5.8 min | 3632 | 84 | 0.97 | OK |  |  |
| 401 | 63 min |  | 2026-12-01 15:42, without VAD | 8.3 min | 4905 | 78 | 0.96 | OK |  |  |
| 402 | 55 min |  | 2026-12-01 15:50, without VAD | 7.4 min | 4245 | 77 | 0.96 | OK |  |  |
| 403 | 55 min |  | 2026-12-01 15:57, without VAD | 7.3 min | 4533 | 82 | 0.89 | OK |  |  |
| 404 | 50 min |  | 2026-12-01 16:03, without VAD | 6.0 min | 4137 | 83 | 0.94 | OK |  |  |
| 405 | 53 min |  | 2026-12-01 16:09, without VAD | 6.5 min | 3838 | 72 | 0.82 | OK |  |  |
| 406 | 54 min |  | 2026-12-01 16:17, without VAD | 7.3 min | 4210 | 79 | 0.95 | OK |  |  |
| 407 | 51 min |  | 2026-12-01 16:23, without VAD | 5.9 min | 3810 | 75 | 0.96 | OK |  |  |
| 408 | 57 min |  | 2026-12-01 16:31, without VAD | 7.9 min | 3643 | 63 | 0.65 | OK |  |  |
| 409 | 52 min |  | 2026-12-01 16:36, without VAD | 5.7 min | 3790 | 73 | 0.97 | OK |  |  |
| 410 | 49 min |  | 2026-12-01 16:42, without VAD | 5.8 min | 3887 | 79 | 0.97 | OK |  |  |
| 411 | 51 min |  | 2026-12-01 16:48, without VAD | 6.0 min | 4014 | 79 | 0.97 | OK |  |  |
| 412 | 62 min |  | 2026-12-01 16:55, without VAD | 7.2 min | 4928 | 79 | 0.97 | OK |  |  |
| 413 | 49 min |  | 2026-12-01 17:01, without VAD | 5.6 min | 3994 | 82 | 0.98 | OK |  |  |
| 414 | 53 min |  | 2026-12-01 17:07, without VAD | 6.0 min | 3921 | 74 | 0.95 | OK |  |  |
| 415 | 60 min |  | 2026-12-01 17:13, without VAD | 6.5 min | 4390 | 73 | 0.96 | OK |  |  |
| 416 | 45 min |  | 2026-12-01 17:19, without VAD | 5.4 min | 3707 | 83 | 0.96 | OK |  |  |
| 417 | 50 min |  | 2026-12-01 17:24, without VAD | 5.3 min | 3468 | 69 | 0.93 | OK |  |  |
| 418 | 43 min |  | 2026-12-01 17:29, without VAD | 5.4 min | 3603 | 83 | 0.95 | OK |  |  |
| 419 | 53 min |  | 2026-12-01 17:35, without VAD | 5.9 min | 3895 | 73 | 0.94 | OK |  |  |
| 420 | 59 min |  | 2026-12-01 17:42, without VAD | 7.1 min | 3905 | 66 | 0.86 | OK |  |  |
| 421 | 48 min |  | 2026-12-01 17:48, without VAD | 6.1 min | 3753 | 79 | 0.98 | OK |  |  |
| 422 | 57 min |  | 2026-12-01 17:57, without VAD | 8.5 min | 4604 | 81 | 0.95 | OK |  |  |
| 423 | 52 min |  | 2026-12-01 18:04, without VAD | 7.0 min | 4285 | 83 | 0.97 | OK |  |  |
| 424 | 58 min |  | 2026-12-01 18:11, without VAD | 7.5 min | 4749 | 82 | 0.96 | OK |  |  |
| 425 | 58 min |  | 2026-12-01 18:18, without VAD | 6.9 min | 4730 | 81 | 0.98 | OK |  |  |
| 426 | 60 min |  | 2026-12-01 18:25, without VAD | 6.6 min | 4727 | 79 | 0.98 | OK |  |  |
| 427 | 49 min |  | 2026-12-01 18:30, without VAD | 5.3 min | 3383 | 68 | 0.80 | OK |  |  |
| 428 | 63 min |  | 2026-12-01 18:38, without VAD | 7.5 min | 5005 | 79 | 0.97 | OK |  |  |
| 429 | 63 min |  | 2026-12-01 18:45, without VAD | 7.6 min | 4918 | 78 | 0.98 | OK |  |  |
| 430 | 59 min |  | 2026-12-01 18:53, without VAD | 7.4 min | 4580 | 77 | 0.96 | OK |  |  |
| 431 | 61 min |  | 2026-12-01 19:01, without VAD | 8.1 min | 4850 | 79 | 0.96 | OK |  |  |
| 432 | 62 min |  | 2026-12-01 19:09, without VAD | 8.0 min | 5027 | 81 | 0.96 | OK |  |  |
| 433 | 58 min |  | 2026-12-01 19:17, without VAD | 7.8 min | 4898 | 84 | 0.96 | OK |  |  |
| 434 | 59 min |  | 2026-12-01 19:25, without VAD | 7.8 min | 4635 | 78 | 0.96 | OK |  |  |
| 435 | 56 min |  | 2026-12-01 19:32, without VAD | 7.2 min | 4227 | 75 | 0.97 | OK |  |  |
| 436 | 59 min |  | 2026-12-01 19:40, without VAD | 8.3 min | 5103 | 86 | 0.96 | OK |  |  |
| 437 | 53 min |  | 2026-12-01 19:47, without VAD | 7.2 min | 4304 | 81 | 0.97 | OK |  |  |
| 438 | 62 min |  | 2026-12-01 19:55, without VAD | 7.9 min | 4975 | 80 | 0.96 | OK |  |  |
| 439 | 50 min |  | 2026-12-01 20:01, without VAD | 6.3 min | 4131 | 83 | 0.96 | OK |  |  |
| 440 | 47 min |  | 2026-12-01 20:08, without VAD | 6.2 min | 3886 | 82 | 0.94 | OK |  |  |
| 441 | 57 min |  | 2026-12-01 20:15, without VAD | 7.2 min | 4224 | 74 | 0.82 | OK |  |  |
| 442 | 47 min |  | 2026-12-01 20:21, without VAD | 6.1 min | 3771 | 80 | 0.96 | OK |  |  |
| 443 | 45 min |  | 2026-12-01 20:27, without VAD | 5.5 min | 3742 | 82 | 0.97 | OK |  |  |
| 444 | 62 min |  | 2026-12-01 20:34, without VAD | 7.1 min | 4644 | 75 | 0.96 | OK |  |  |
| 445 | 46 min |  | 2026-12-01 20:40, without VAD | 5.9 min | 3778 | 83 | 0.98 | OK |  |  |
| 446 | 48 min |  | 2026-12-01 20:46, without VAD | 6.1 min | 3652 | 76 | 0.95 | OK |  |  |
| 447 | 47 min |  | 2026-12-01 20:51, without VAD | 5.8 min | 3543 | 75 | 0.91 | OK |  |  |
| 448 | 48 min |  | 2026-12-01 21:00, without VAD | 8.3 min | 4295 | 89 | 0.96 | OK |  |  |
| 449 | 48 min |  | 2026-12-01 21:06, without VAD | 6.7 min | 4052 | 85 | 0.98 | OK |  |  |
| 450 | 48 min |  | 2026-12-01 21:14, without VAD | 7.2 min | 4209 | 87 | 0.98 | OK |  |  |
| 451 | 48 min |  | 2026-12-01 21:20, without VAD | 6.1 min | 3833 | 80 | 0.98 | OK |  |  |
| 452 | 50 min |  | 2026-12-01 21:26, without VAD | 6.6 min | 4137 | 83 | 0.98 | OK |  |  |
| 453 | 50 min |  | 2026-12-01 21:33, without VAD | 6.3 min | 3999 | 79 | 0.97 | OK |  |  |
| 454 | 51 min |  | 2026-12-01 21:39, without VAD | 6.7 min | 4269 | 84 | 0.98 | OK |  |  |
| 455 | 51 min |  | 2026-12-01 21:46, without VAD | 6.6 min | 4186 | 82 | 0.98 | OK |  |  |
| 456 | 49 min |  | 2026-12-01 21:52, without VAD | 6.1 min | 3811 | 78 | 0.98 | OK |  |  |
| 457 | 53 min |  | 2026-12-01 21:59, without VAD | 7.3 min | 4614 | 86 | 0.96 | OK |  |  |
| 458 | 44 min |  | 2026-12-01 22:05, without VAD | 6.1 min | 3876 | 88 | 0.97 | OK |  |  |
| 459 | 45 min |  | 2026-12-01 22:12, without VAD | 6.4 min | 3860 | 86 | 0.96 | OK |  |  |
| 460 | 42 min |  | 2026-12-01 22:18, without VAD | 5.7 min | 3600 | 86 | 0.96 | OK |  |  |
| 461 | 33 min |  | 2026-12-01 22:22, without VAD | 4.2 min | 2697 | 82 | 0.95 | OK |  |  |
| 462 | 46 min |  | 2026-12-01 22:28, without VAD | 6.4 min | 3869 | 84 | 0.92 | OK |  |  |
| 463 | 45 min |  | 2026-12-01 22:33, without VAD | 5.3 min | 3402 | 76 | 0.90 | OK |  |  |
| 464 | 57 min |  | 2026-12-01 22:40, without VAD | 6.8 min | 4459 | 78 | 0.95 | OK |  |  |
| 465 | 58 min |  | 2026-12-01 22:47, without VAD | 6.9 min | 4337 | 75 | 0.95 | OK |  |  |
| 466 | 60 min |  | 2026-12-01 22:54, without VAD | 6.8 min | 4383 | 73 | 0.96 | OK |  |  |
| 467 | 56 min |  | 2026-12-01 23:01, without VAD | 6.8 min | 4504 | 80 | 0.94 | OK |  |  |
| 468 | 62 min |  | 2026-12-01 23:08, without VAD | 7.4 min | 4672 | 75 | 0.95 | OK |  |  |
| 469 | 60 min |  | 2026-12-01 23:17, without VAD | 8.4 min | 4864 | 81 | 0.95 | OK |  |  |
| 470 | 60 min |  | 2026-12-01 23:24, without VAD | 7.8 min | 4896 | 82 | 0.97 | OK |  |  |
| 471 | 62 min |  | 2026-12-01 23:33, without VAD | 8.3 min | 5257 | 84 | 0.90 | OK |  |  |
| 472 | 59 min |  | 2026-12-01 23:40, without VAD | 7.5 min | 4564 | 78 | 0.95 | OK |  |  |
| 473 | 59 min |  | 2026-12-01 23:48, without VAD | 7.3 min | 4503 | 76 | 0.95 | OK |  |  |
| 474 | 55 min |  | 2026-12-01 23:54, without VAD | 6.9 min | 4013 | 74 | 0.96 | OK |  |  |
| 475 | 54 min |  | 2026-12-02 00:01, without VAD | 6.8 min | 4107 | 75 | 0.90 | OK |  |  |
| 476 | 50 min |  | 2026-12-02 00:08, without VAD | 6.4 min | 4211 | 83 | 0.95 | OK |  |  |
| 477 | 51 min |  | 2026-12-02 00:14, without VAD | 6.0 min | 3887 | 76 | 0.95 | OK |  |  |
| 478 | 48 min |  | 2026-12-02 00:19, without VAD | 5.8 min | 3801 | 79 | 0.95 | OK |  |  |
| 479 | 44 min |  | 2026-12-02 00:25, without VAD | 5.5 min | 3538 | 81 | 0.95 | OK |  |  |
| 480 | 47 min |  | 2026-12-02 00:31, without VAD | 5.6 min | 3564 | 76 | 0.97 | OK |  |  |
| 481 | 42 min |  | 2026-12-02 00:36, without VAD | 5.7 min | 3417 | 81 | 0.96 | OK |  |  |
| 482 | 46 min |  | 2026-12-02 00:42, without VAD | 5.5 min | 3387 | 74 | 0.94 | OK |  |  |
| 483 | 45 min |  | 2026-12-02 00:47, without VAD | 5.2 min | 3297 | 74 | 0.95 | OK |  |  |
| 484 | 46 min |  | 2026-12-02 00:53, without VAD | 5.6 min | 3389 | 74 | 0.95 | OK |  |  |
| 485 | 44 min |  | 2026-12-02 00:58, without VAD | 5.1 min | 3162 | 72 | 0.92 | OK |  |  |
| 486 | 44 min |  | 2026-12-02 01:03, without VAD | 5.1 min | 3285 | 75 | 0.97 | OK |  |  |
| 487 | 47 min |  | 2026-12-02 01:08, without VAD | 5.5 min | 3541 | 75 | 0.95 | OK |  |  |
| 488 | 46 min |  | 2026-12-02 01:14, without VAD | 5.3 min | 3427 | 75 | 0.96 | OK |  |  |
| 489 | 47 min |  | 2026-12-02 01:20, without VAD | 6.0 min | 3971 | 85 | 0.97 | OK |  |  |
| 490 | 47 min |  | 2026-12-02 01:25, without VAD | 5.8 min | 3602 | 77 | 0.96 | OK |  |  |
| 491 | 50 min |  | 2026-12-02 01:31, without VAD | 5.9 min | 3799 | 76 | 0.97 | OK |  |  |
| 492 | 50 min |  | 2026-12-02 01:37, without VAD | 6.2 min | 3986 | 80 | 0.94 | OK |  |  |
| 493 | 52 min |  | 2026-12-02 01:44, without VAD | 6.1 min | 4027 | 78 | 0.94 | OK |  |  |
| 494 | 51 min |  | 2026-12-02 01:50, without VAD | 5.9 min | 3752 | 74 | 0.95 | OK |  |  |
| 495 | 50 min |  | 2026-12-02 01:56, without VAD | 6.3 min | 3902 | 79 | 0.94 | OK |  |  |
| 496 | 50 min |  | 2026-12-02 02:02, without VAD | 6.1 min | 3947 | 79 | 0.95 | OK |  |  |
| 497 | 50 min |  | 2026-12-02 02:08, without VAD | 6.0 min | 3818 | 76 | 0.94 | OK |  |  |
| 498 | 44 min |  | 2026-12-02 02:14, without VAD | 5.7 min | 3472 | 79 | 0.95 | OK |  |  |
| 499 | 40 min |  | 2026-12-02 02:18, without VAD | 4.8 min | 3073 | 76 | 0.96 | OK |  |  |
| 500 | 38 min |  | 2026-12-02 02:23, without VAD | 5.1 min | 3129 | 83 | 0.95 | OK |  |  |
| 501 | 44 min |  | 2026-12-02 02:29, without VAD | 5.5 min | 3462 | 78 | 0.90 | OK |  |  |
| 502 | 44 min |  | 2026-12-02 02:34, without VAD | 5.3 min | 3469 | 78 | 0.94 | OK |  |  |
| 503 | 47 min |  | 2026-12-02 02:40, without VAD | 5.9 min | 3823 | 81 | 0.95 | OK |  |  |
| 504 | 41 min |  | 2026-12-02 02:45, without VAD | 4.8 min | 3078 | 75 | 0.96 | OK |  |  |
| 505 | 49 min |  | 2026-12-02 02:51, without VAD | 6.2 min | 3797 | 78 | 0.96 | OK |  |  |
| 506 | 50 min |  | 2026-12-02 02:58, without VAD | 6.5 min | 4104 | 82 | 0.95 | OK |  |  |
| 507 | 53 min |  | 2026-12-02 03:04, without VAD | 6.1 min | 4055 | 77 | 0.94 | OK |  |  |
| 508 | 59 min |  | 2026-12-02 03:11, without VAD | 7.0 min | 4648 | 79 | 0.92 | OK |  |  |
| 509 | 55 min |  | 2026-12-02 03:18, without VAD | 7.1 min | 4608 | 84 | 0.91 | OK |  |  |
| 510 | 60 min |  | 2026-12-02 03:26, without VAD | 8.0 min | 4901 | 82 | 0.90 | OK |  |  |
| 511 | 62 min |  | 2026-12-02 03:33, without VAD | 7.7 min | 4926 | 79 | 0.92 | OK |  |  |
| 512 | 63 min |  | 2026-12-02 03:42, without VAD | 8.5 min | 5344 | 85 | 0.89 | OK |  |  |
| 513 | 66 min |  | 2026-12-02 03:50, without VAD | 7.9 min | 5050 | 77 | 0.93 | OK |  |  |
| 514 | 63 min |  | 2026-12-02 03:59, without VAD | 9.2 min | 5437 | 86 | 0.93 | OK |  |  |
| 515 | 64 min |  | 2026-12-02 04:07, without VAD | 8.2 min | 4963 | 78 | 0.95 | OK |  |  |
| 516 | 64 min |  | 2026-12-02 04:15, without VAD | 8.0 min | 4690 | 73 | 0.88 | OK |  |  |
| 517 | 60 min |  | 2026-12-02 04:22, without VAD | 7.3 min | 4807 | 80 | 0.92 | OK |  |  |
| 518 | 57 min |  | 2026-12-02 04:29, without VAD | 6.9 min | 4620 | 81 | 0.89 | OK |  |  |
| 519 | 54 min |  | 2026-12-02 04:36, without VAD | 6.6 min | 4336 | 80 | 0.89 | OK |  |  |
| 520 | 56 min |  | 2026-12-02 04:44, without VAD | 7.8 min | 4848 | 86 | 0.89 | OK |  |  |
| 521 | 47 min |  | 2026-12-02 04:50, without VAD | 6.6 min | 3921 | 83 | 0.95 | OK |  |  |
| 522 | 47 min |  | 2026-12-02 04:56, without VAD | 5.7 min | 3451 | 74 | 0.96 | OK |  |  |
| 523 | 48 min |  | 2026-12-02 05:03, without VAD | 6.4 min | 3990 | 83 | 0.89 | OK |  |  |
| 524 | 48 min |  | 2026-12-02 05:09, without VAD | 6.0 min | 3752 | 79 | 0.91 | OK |  |  |
| 525 | 45 min |  | 2026-12-02 05:14, without VAD | 5.5 min | 3729 | 82 | 0.92 | OK |  |  |
| 526 | 42 min |  | 2026-12-02 05:19, without VAD | 5.1 min | 3389 | 80 | 0.93 | OK |  |  |
| 527 | 45 min |  | 2026-12-02 05:24, without VAD | 5.1 min | 3545 | 79 | 0.95 | OK |  |  |
| 528 | 47 min |  | 2026-12-02 05:30, without VAD | 5.3 min | 3577 | 77 | 0.95 | OK |  |  |
| 529 | 47 min |  | 2026-12-02 05:36, without VAD | 6.0 min | 3588 | 77 | 0.87 | OK |  |  |
| 530 | 49 min |  | 2026-12-02 04:43, without VAD, modal-t4 | 3.8 min | 3810 | 79 | 0.96 | OK |  |  |
| 531 | 47 min |  | 2026-12-02 05:47, without VAD | 5.8 min | 3672 | 78 | 0.95 | OK |  |  |
| 532 | 47 min |  | 2026-12-02 04:43, without VAD, modal-t4 | 4.1 min | 3854 | 82 | 0.93 | OK |  |  |
| 533 | 50 min |  | 2026-12-02 04:43, without VAD, modal-t4 | 4.3 min | 3870 | 78 | 0.94 | OK |  |  |
| 534 | 51 min |  | 2026-12-02 04:47, without VAD, modal-t4 | 4.3 min | 4214 | 82 | 0.93 | OK |  |  |
| 535 | 46 min |  | 2026-12-02 04:47, without VAD, modal-t4 | 3.9 min | 3787 | 83 | 0.95 | OK |  |  |
| 536 | 52 min |  | 2026-12-02 05:55, without VAD | 7.1 min | 4017 | 77 | 0.95 | OK |  |  |
| 537 | 47 min |  | 2026-12-02 04:48, without VAD, modal-t4 | 4.7 min | 4042 | 87 | 0.96 | OK |  |  |
| 538 | 50 min |  | 2026-12-02 04:51, without VAD, modal-t4 | 4.1 min | 3947 | 79 | 0.94 | OK |  |  |
| 539 | 48 min |  | 2026-12-02 04:51, without VAD, modal-t4 | 4.0 min | 3761 | 78 | 0.96 | OK |  |  |
| 540 | 45 min |  | 2026-12-02 04:52, without VAD, modal-t4 | 4.0 min | 3292 | 73 | 0.97 | OK |  |  |
| 541 | 44 min |  | 2026-12-02 04:53, without VAD, modal-t4 | 4.3 min | 3583 | 82 | 0.96 | OK |  |  |
| 542 | 41 min |  | 2026-12-02 04:54, without VAD, modal-t4 | 3.3 min | 3285 | 80 | 0.96 | OK |  |  |
| 543 | 35 min |  | 2026-12-02 04:54, without VAD, modal-t4 | 3.1 min | 3149 | 89 | 0.97 | OK |  |  |
| 544 | 41 min |  | 2026-12-02 04:57, without VAD, modal-t4 | 4.3 min | 3764 | 91 | 0.96 | OK |  |  |
| 545 | 39 min |  | 2026-12-02 04:57, without VAD, modal-t4 | 3.9 min | 3223 | 82 | 0.97 | OK |  |  |
| 546 | 43 min |  | 2026-12-02 04:10, without VAD, modal-t4 | 3.9 min | 3666 | 85 | 0.96 | OK |  |  |
| 547 | 44 min |  | 2026-12-02 04:10, without VAD, modal-t4 | 4.0 min | 3804 | 86 | 0.95 | OK |  |  |
| 548 | 47 min |  | 2026-12-02 04:11, without VAD, modal-t4 | 4.2 min | 4176 | 88 | 0.94 | OK |  |  |
| 549 | 45 min |  | 2026-12-02 04:10, without VAD, modal-t4 | 3.9 min | 3597 | 79 | 0.97 | OK |  |  |
| 550 | 47 min |  | 2026-12-02 04:14, without VAD, modal-t4 | 4.0 min | 3773 | 80 | 0.93 | OK |  |  |
| 551 | 51 min |  | 2026-12-02 04:14, without VAD, modal-t4 | 4.2 min | 4172 | 82 | 0.92 | OK |  |  |
| 552 | 48 min |  | 2026-12-02 04:15, without VAD, modal-t4 | 4.1 min | 3977 | 83 | 0.95 | OK |  |  |
| 553 | 58 min |  | 2026-12-02 04:15, without VAD, modal-t4 | 4.7 min | 4399 | 76 | 0.94 | OK |  |  |
| 554 | 56 min |  | 2026-12-02 04:20, without VAD, modal-t4 | 5.7 min | 5161 | 92 | 0.93 | OK |  |  |
| 555 | 59 min |  | 2026-12-02 04:20, without VAD, modal-t4 | 5.2 min | 5166 | 88 | 0.91 | OK |  |  |
| 556 | 59 min |  | 2026-12-02 04:21, without VAD, modal-t4 | 6.0 min | 5379 | 91 | 0.93 | OK |  |  |
| 557 | 58 min |  | 2026-12-02 04:21, without VAD, modal-t4 | 5.4 min | 5332 | 92 | 0.87 | OK |  |  |
| 558 | 60 min |  | 2026-12-02 04:25, without VAD, modal-t4 | 5.4 min | 5467 | 91 | 0.92 | OK |  |  |
| 559 | 60 min |  | 2026-12-02 04:26, without VAD, modal-t4 | 5.6 min | 5202 | 87 | 0.92 | OK |  |  |
| 560 | 60 min |  | 2026-12-02 04:27, without VAD, modal-t4 | 6.4 min | 5207 | 87 | 0.93 | OK |  |  |
| 561 | 57 min |  | 2026-12-02 04:26, without VAD, modal-t4 | 5.3 min | 4938 | 86 | 0.95 | OK |  |  |
| 562 | 54 min |  | 2026-12-02 04:30, without VAD, modal-t4 | 4.7 min | 4593 | 85 | 0.90 | OK |  |  |
| 563 | 58 min |  | 2026-12-02 04:31, without VAD, modal-t4 | 4.7 min | 4677 | 81 | 0.93 | OK |  |  |
| 564 | 63 min |  | 2026-12-02 04:32, without VAD, modal-t4 | 5.7 min | 5314 | 84 | 0.94 | OK |  |  |
| 565 | 47 min |  | 2026-12-02 04:32, without VAD, modal-t4 | 4.5 min | 4349 | 92 | 0.95 | OK |  |  |
| 566 | 48 min |  | 2026-12-02 04:35, without VAD, modal-t4 | 4.4 min | 4232 | 88 | 0.95 | OK |  |  |
| 567 | 45 min |  | 2026-12-02 04:35, without VAD, modal-t4 | 3.9 min | 3923 | 87 | 0.93 | OK |  |  |
| 568 | 53 min |  | 2026-12-02 04:37, without VAD, modal-t4 | 4.6 min | 4198 | 80 | 0.93 | OK |  |  |
| 569 | 49 min |  | 2026-12-02 04:37, without VAD, modal-t4 | 4.4 min | 4087 | 84 | 0.90 | OK |  |  |
| 570 | 49 min |  | 2026-12-02 03:42, without VAD, modal-t4 | 4.3 min | 4106 | 83 | 0.94 | OK |  |  |
| 571 | 48 min |  | 2026-12-02 03:42, without VAD, modal-t4 | 4.4 min | 4302 | 89 | 0.90 | OK |  |  |
| 572 | 44 min |  | 2026-12-02 03:42, without VAD, modal-t4 | 3.8 min | 3872 | 87 | 0.94 | OK |  |  |
| 573 | 46 min |  | 2026-12-02 03:42, without VAD, modal-t4 | 3.7 min | 3630 | 79 | 0.94 | OK |  |  |
| 574 | 48 min |  | 2026-12-02 03:46, without VAD, modal-t4 | 4.1 min | 4094 | 85 | 0.94 | OK |  |  |
| 575 | 52 min |  | 2026-12-02 03:46, without VAD, modal-t4 | 4.3 min | 4166 | 79 | 0.93 | OK |  |  |
| 576 | 48 min |  | 2026-12-02 03:46, without VAD, modal-t4 | 4.3 min | 4136 | 86 | 0.95 | OK |  |  |
| 577 | 48 min |  | 2026-12-02 03:46, without VAD, modal-t4 | 4.0 min | 3835 | 80 | 0.95 | OK |  |  |
| 578 | 52 min |  | 2026-12-02 03:51, without VAD, modal-t4 | 4.9 min | 4564 | 88 | 0.95 | OK |  |  |
| 579 | 54 min |  | 2026-12-02 03:51, without VAD, modal-t4 | 4.7 min | 4611 | 85 | 0.96 | OK |  |  |
| 580 | 50 min |  | 2026-12-02 03:51, without VAD, modal-t4 | 4.3 min | 4089 | 82 | 0.96 | OK |  |  |
| 581 | 49 min |  | 2026-12-02 03:51, without VAD, modal-t4 | 4.2 min | 4155 | 85 | 0.90 | OK |  |  |
| 582 | 49 min |  | 2026-12-02 03:55, without VAD, modal-t4 | 4.6 min | 4336 | 89 | 0.94 | OK |  |  |
| 583 | 48 min |  | 2026-12-02 03:55, without VAD, modal-t4 | 4.1 min | 4036 | 84 | 0.95 | OK |  |  |
| 584 | 44 min |  | 2026-12-02 03:55, without VAD, modal-t4 | 4.1 min | 4250 | 96 | 0.92 | OK |  |  |
| 585 | 39 min |  | 2026-12-02 03:55, without VAD, modal-t4 | 4.0 min | 3593 | 92 | 0.86 | OK |  |  |
| 586 | 40 min |  | 2026-12-02 03:59, without VAD, modal-t4 | 3.8 min | 3850 | 97 | 0.94 | OK |  |  |
| 587 | 36 min |  | 2026-12-02 03:58, without VAD, modal-t4 | 3.4 min | 3459 | 95 | 0.87 | OK |  |  |
| 588 | 44 min |  | 2026-12-02 03:59, without VAD, modal-t4 | 4.0 min | 3882 | 89 | 0.97 | OK |  |  |
| 589 | 41 min |  | 2026-12-02 04:00, without VAD, modal-t4 | 4.0 min | 3944 | 95 | 0.93 | OK |  |  |
| 590 | 39 min |  | 2026-12-02 04:03, without VAD, modal-t4 | 4.3 min | 3789 | 98 | 0.94 | OK |  |  |
| 591 | 40 min |  | 2026-12-02 04:03, without VAD, modal-t4 | 3.8 min | 3445 | 86 | 0.93 | OK |  |  |
| 592 | 42 min |  | 2026-12-02 04:04, without VAD, modal-t4 | 4.3 min | 3683 | 88 | 0.93 | OK |  |  |
| 593 | 42 min |  | 2026-12-02 04:04, without VAD, modal-t4 | 4.2 min | 3692 | 87 | 0.93 | OK |  |  |
| 594 | 46 min |  | 2026-12-02 03:08, without VAD, modal-t4 | 5.1 min | 4231 | 92 | 0.87 | OK |  |  |
| 595 | 43 min |  | 2026-12-02 03:07, without VAD, modal-t4 | 4.0 min | 3802 | 88 | 0.91 | OK |  |  |
| 596 | 49 min |  | 2026-12-02 03:08, without VAD, modal-t4 | 4.9 min | 4172 | 85 | 0.88 | OK |  |  |
| 597 | 54 min |  | not recorded | not recorded | 4817 | 90 | 0.83 | OK |  |  |
| 598 | 57 min |  | 2026-12-02 03:13, without VAD, modal-t4 | 5.4 min | 5238 | 92 | 0.91 | OK |  |  |
| 599 | 59 min |  | 2026-12-02 03:14, without VAD, modal-t4 | 6.0 min | 5254 | 89 | 0.97 | OK |  |  |
| 600 | 59 min |  | 2026-12-02 03:14, without VAD, modal-t4 | 5.5 min | 5229 | 88 | 0.87 | OK |  |  |
| 601 | 62 min |  | 2026-12-02 03:15, without VAD, modal-t4 | 5.9 min | 5346 | 87 | 0.96 | OK |  |  |
| 602 | 58 min |  | 2026-12-02 03:19, without VAD, modal-t4 | 5.5 min | 4982 | 86 | 0.86 | OK |  |  |
| 603 | 59 min |  | 2026-12-02 03:20, without VAD, modal-t4 | 5.5 min | 5027 | 85 | 0.82 | OK |  |  |
| 604 | 58 min |  | 2026-12-02 03:20, without VAD, modal-t4 | 5.6 min | 4919 | 84 | 0.87 | OK |  |  |
| 605 | 50 min |  | 2026-12-02 03:20, without VAD, modal-t4 | 5.0 min | 4328 | 87 | 0.93 | OK |  |  |
| 606 | 54 min |  | 2026-12-02 03:23, without VAD, modal-t4 | 4.8 min | 4649 | 87 | 0.93 | OK |  |  |
| 607 | 52 min |  | 2026-12-02 03:25, without VAD, modal-t4 | 4.8 min | 4614 | 89 | 0.93 | OK |  |  |
| 608 | 52 min |  | 2026-12-02 03:25, without VAD, modal-t4 | 4.7 min | 4650 | 89 | 0.95 | OK |  |  |
| 609 | 51 min |  | 2026-12-02 03:26, without VAD, modal-t4 | 5.7 min | 4689 | 92 | 0.91 | OK |  |  |
| 610 | 49 min |  | 2026-12-02 03:28, without VAD, modal-t4 | 4.8 min | 4561 | 93 | 0.88 | OK |  |  |
| 611 | 57 min |  | 2026-12-02 03:30, without VAD, modal-t4 | 5.5 min | 5066 | 88 | 0.90 | OK |  |  |
| 612 | 57 min |  | 2026-12-02 03:30, without VAD, modal-t4 | 5.4 min | 5069 | 89 | 0.89 | OK |  |  |
| 613 | 42 min |  | 2026-12-02 03:30, without VAD, modal-t4 | 4.1 min | 3613 | 85 | 0.84 | OK |  |  |
| 614 | 44 min |  | 2026-12-02 03:32, without VAD, modal-t4 | 4.0 min | 3838 | 87 | 0.95 | OK |  |  |
| 615 | 42 min |  | 2026-12-02 03:34, without VAD, modal-t4 | 4.2 min | 3769 | 89 | 0.95 | OK |  |  |
| 616 | 44 min |  | 2026-12-02 03:34, without VAD, modal-t4 | 4.0 min | 3274 | 75 | 0.92 | OK |  |  |
| 617 | 46 min |  | 2026-12-02 03:35, without VAD, modal-t4 | 4.6 min | 3771 | 81 | 0.90 | OK |  |  |
| 618 | 44 min |  | 2026-12-02 02:33, without VAD, modal-t4 | 4.1 min | 3530 | 80 | 0.90 | OK |  |  |
| 619 | 44 min |  | 2026-12-02 02:33, without VAD, modal-t4 | 4.3 min | 3763 | 86 | 0.81 | OK |  |  |
| 620 | 45 min |  | not recorded | not recorded | 3831 | 86 | 0.81 | OK |  |  |
| 621 | 47 min |  | 2026-12-02 02:34, without VAD, modal-t4 | 5.0 min | 4182 | 89 | 0.92 | OK |  |  |
| 622 | 44 min |  | 2026-12-02 02:38, without VAD, modal-t4 | 4.9 min | 3938 | 90 | 0.89 | OK |  |  |
| 623 | 48 min |  | 2026-12-02 02:38, without VAD, modal-t4 | 5.1 min | 4068 | 85 | 0.94 | OK |  |  |
| 624 | 50 min |  | 2026-12-02 02:39, without VAD, modal-t4 | 5.1 min | 4560 | 92 | 0.91 | OK |  |  |
| 625 | 42 min |  | 2026-12-02 02:38, without VAD, modal-t4 | 4.2 min | 3705 | 88 | 0.92 | OK |  |  |
| 626 | 43 min |  | 2026-12-02 02:42, without VAD, modal-t4 | 4.4 min | 3626 | 84 | 0.87 | OK |  |  |
| 627 | 41 min |  | 2026-12-02 02:42, without VAD, modal-t4 | 4.1 min | 3614 | 87 | 0.95 | OK |  |  |
| 628 | 44 min |  | 2026-12-02 02:43, without VAD, modal-t4 | 4.3 min | 3617 | 83 | 0.92 | OK |  |  |
| 629 | 44 min |  | 2026-12-02 02:43, without VAD, modal-t4 | 4.2 min | 3697 | 84 | 0.84 | OK |  |  |
| 630 | 44 min |  | 2026-12-02 02:47, without VAD, modal-t4 | 4.5 min | 3855 | 88 | 0.91 | OK |  |  |
| 631 | 42 min |  | 2026-12-02 02:47, without VAD, modal-t4 | 4.4 min | 3708 | 89 | 0.89 | OK |  |  |
| 632 | 36 min |  | 2026-12-02 02:46, without VAD, modal-t4 | 3.4 min | 2918 | 81 | 0.88 | OK |  |  |
| 633 | 42 min |  | 2026-12-02 02:48, without VAD, modal-t4 | 5.1 min | 3916 | 93 | 0.86 | OK |  |  |
| 634 | 47 min |  | 2026-12-02 02:51, without VAD, modal-t4 | 4.8 min | 4282 | 92 | 0.91 | OK |  |  |
| 635 | 53 min |  | 2026-12-02 02:52, without VAD, modal-t4 | 5.2 min | 4594 | 86 | 0.92 | OK |  |  |
| 636 | 55 min |  | 2026-12-02 02:53, without VAD, modal-t4 | 5.6 min | 4841 | 89 | 0.97 | OK |  |  |
| 637 | 61 min |  | 2026-12-02 02:54, without VAD, modal-t4 | 5.7 min | 4990 | 81 | 0.96 | OK |  |  |
| 638 | 53 min |  | 2026-12-02 02:58, without VAD, modal-t4 | 6.0 min | 5225 | 98 | 0.96 | OK |  |  |
| 639 | 62 min |  | 2026-12-02 02:58, without VAD, modal-t4 | 5.7 min | 4384 | 71 | 0.96 | OK |  |  |
| 640 | 61 min |  | 2026-12-02 02:59, without VAD, modal-t4 | 5.9 min | 5049 | 83 | 0.94 | OK |  |  |
| 641 | 55 min |  | 2026-12-02 03:01, without VAD, modal-t4 | 6.4 min | 5279 | 96 | 0.93 | OK |  |  |
| 642 | 61 min |  | 2026-12-02 02:04, without VAD, modal-t4 | 6.8 min | 5144 | 84 | 0.69 | OK |  |  |
| 643 | 62 min |  | not recorded | not recorded | 5670 | 91 | 0.77 | OK |  |  |
| 644 | 59 min |  | 2026-12-02 02:02, without VAD, modal-t4 | 5.4 min | 5355 | 91 | 0.89 | OK |  |  |
| 645 | 53 min |  | 2026-12-02 02:02, without VAD, modal-t4 | 5.1 min | 4777 | 90 | 0.96 | OK |  |  |
| 646 | 57 min |  | 2026-12-02 02:08, without VAD, modal-t4 | 5.6 min | 5199 | 91 | 0.96 | OK |  |  |
| 647 | 55 min |  | 2026-12-02 02:08, without VAD, modal-t4 | 5.5 min | 5073 | 92 | 0.92 | OK |  |  |
| 648 | 54 min |  | 2026-12-02 02:08, without VAD, modal-t4 | 4.3 min | 4129 | 76 | 0.96 | OK |  |  |
| 649 | 55 min |  | 2026-12-02 02:09, without VAD, modal-t4 | 4.8 min | 4554 | 83 | 0.95 | OK |  |  |
| 650 | 49 min |  | 2026-12-02 02:12, without VAD, modal-t4 | 4.2 min | 4050 | 83 | 0.91 | OK |  |  |
| 651 | 50 min |  | 2026-12-02 02:12, without VAD, modal-t4 | 4.4 min | 4372 | 87 | 0.94 | OK |  |  |
| 652 | 49 min |  | 2026-12-02 02:12, without VAD, modal-t4 | 4.1 min | 4062 | 83 | 0.97 | OK |  |  |
| 653 | 48 min |  | 2026-12-02 02:13, without VAD, modal-t4 | 4.1 min | 3907 | 82 | 0.94 | OK |  |  |
| 654 | 45 min |  | 2026-12-02 02:17, without VAD, modal-t4 | 4.6 min | 3688 | 82 | 0.96 | OK |  |  |
| 655 | 45 min |  | 2026-12-02 02:17, without VAD, modal-t4 | 4.3 min | 3941 | 89 | 0.79 | OK |  |  |
| 656 | 49 min |  | 2026-12-02 02:17, without VAD, modal-t4 | 4.1 min | 3994 | 82 | 0.95 | OK |  |  |
| 657 | 42 min |  | 2026-12-02 02:17, without VAD, modal-t4 | 4.0 min | 3534 | 84 | 0.86 | OK |  |  |
| 658 | 43 min |  | 2026-12-02 02:21, without VAD, modal-t4 | 3.9 min | 3945 | 91 | 0.93 | OK |  |  |
| 659 | 52 min |  | 2026-12-02 02:22, without VAD, modal-t4 | 5.1 min | 4399 | 85 | 0.97 | OK |  |  |
| 660 | 52 min |  | not recorded | not recorded | 4671 | 89 | 0.94 | OK |  |  |
| 661 | 48 min |  | 2026-12-02 02:21, without VAD, modal-t4 | 4.3 min | 4341 | 91 | 0.97 | OK |  |  |
| 662 | 44 min |  | 2026-12-02 02:25, without VAD, modal-t4 | 4.4 min | 4432 | 101 | 0.96 | OK |  |  |
| 663 | 51 min |  | 2026-12-02 02:26, without VAD, modal-t4 | 4.7 min | 4689 | 92 | 0.91 | OK |  |  |
| 664 | 44 min |  | 2026-12-02 02:26, without VAD, modal-t4 | 4.0 min | 3879 | 89 | 0.96 | OK |  |  |
| 665 | 38 min |  | 2026-12-02 02:26, without VAD, modal-t4 | 3.3 min | 3198 | 85 | 0.95 | OK |  |  |
| 666 | 46 min |  | 2026-12-02 01:26, without VAD, modal-t4 | 3.9 min | 3696 | 81 | 0.97 | OK |  |  |
| 667 | 46 min |  | 2026-12-02 01:26, without VAD, modal-t4 | 4.0 min | 4003 | 87 | 0.97 | OK |  |  |
| 668 | 44 min |  | 2026-12-02 01:26, without VAD, modal-t4 | 3.9 min | 3869 | 89 | 0.91 | OK |  |  |
| 669 | 44 min |  | 2026-12-02 01:26, without VAD, modal-t4 | 3.7 min | 3712 | 84 | 0.97 | OK |  |  |
| 670 | 44 min |  | 2026-12-02 01:30, without VAD, modal-t4 | 4.2 min | 3892 | 89 | 0.97 | OK |  |  |
| 671 | 44 min |  | 2026-12-02 01:30, without VAD, modal-t4 | 3.8 min | 3868 | 87 | 0.97 | OK |  |  |
| 672 | 45 min |  | 2026-12-02 01:30, without VAD, modal-t4 | 4.4 min | 3913 | 87 | 0.96 | OK |  |  |
| 673 | 46 min |  | 2026-12-02 01:30, without VAD, modal-t4 | 4.1 min | 3834 | 84 | 0.96 | OK |  |  |
| 674 | 43 min |  | 2026-12-02 01:34, without VAD, modal-t4 | 4.4 min | 4007 | 93 | 0.96 | OK |  |  |
| 675 | 44 min |  | 2026-12-02 01:34, without VAD, modal-t4 | 3.6 min | 3507 | 79 | 0.98 | OK |  |  |
| 676 | 43 min |  | 2026-12-02 01:35, without VAD, modal-t4 | 4.4 min | 4011 | 93 | 0.96 | OK |  |  |
| 677 | 50 min |  | 2026-12-02 01:36, without VAD, modal-t4 | 5.2 min | 4675 | 94 | 0.94 | OK |  |  |
| 678 | 57 min |  | 2026-12-02 01:39, without VAD, modal-t4 | 4.9 min | 4883 | 86 | 0.97 | OK |  |  |
| 679 | 58 min |  | 2026-12-02 01:40, without VAD, modal-t4 | 5.3 min | 5100 | 87 | 0.96 | OK |  |  |
| 680 | 57 min |  | 2026-12-02 01:40, without VAD, modal-t4 | 5.2 min | 5114 | 90 | 0.97 | OK |  |  |
| 681 | 56 min |  | 2026-12-02 01:41, without VAD, modal-t4 | 5.6 min | 5352 | 95 | 0.97 | OK |  |  |
| 682 | 57 min |  | 2026-12-02 01:45, without VAD, modal-t4 | 6.3 min | 5446 | 96 | 0.96 | OK |  |  |
| 683 | 59 min |  | 2026-12-02 01:45, without VAD, modal-t4 | 5.4 min | 5037 | 86 | 0.97 | OK |  |  |
| 684 | 56 min |  | 2026-12-02 01:45, without VAD, modal-t4 | 4.6 min | 4581 | 82 | 0.96 | OK |  |  |
| 685 | 55 min |  | 2026-12-02 01:54, without VAD, modal-t4 | 5.0 min | 4600 | 83 | 0.97 | OK |  |  |
| 686 | 54 min |  | 2026-12-02 01:50, without VAD, modal-t4 | 5.0 min | 4893 | 91 | 0.95 | OK |  |  |
| 687 | 48 min |  | 2026-12-02 01:49, without VAD, modal-t4 | 4.1 min | 4170 | 86 | 0.96 | OK |  |  |
| 688 | 43 min |  | 2026-12-02 01:49, without VAD, modal-t4 | 3.9 min | 3802 | 88 | 0.94 | OK |  |  |
| 689 | 43 min |  | 2026-12-02 01:50, without VAD, modal-t4 | 3.9 min | 3789 | 88 | 0.95 | OK |  |  |
| 690 | 43 min |  | 2026-12-02 00:59, without VAD, modal-t4 | 4.3 min | 4150 | 97 | 0.98 | OK |  |  |
| 691 | 40 min |  | 2026-12-02 00:59, without VAD, modal-t4 | 4.0 min | 3731 | 94 | 0.94 | OK |  |  |
| 692 | 44 min |  | 2026-12-02 00:59, without VAD, modal-t4 | 4.0 min | 3865 | 89 | 0.97 | OK |  |  |
| 693 | 41 min |  | 2026-12-02 00:58, without VAD, modal-t4 | 3.9 min | 3859 | 95 | 0.97 | OK |  |  |
| 694 | 38 min |  | 2026-12-02 01:02, without VAD, modal-t4 | 3.5 min | 3479 | 93 | 0.95 | OK |  |  |
| 695 | 41 min |  | 2026-12-02 01:03, without VAD, modal-t4 | 3.9 min | 3958 | 96 | 0.95 | OK |  |  |
| 696 | 42 min |  | 2026-12-02 01:03, without VAD, modal-t4 | 4.6 min | 4042 | 95 | 0.95 | OK |  |  |
| 697 | 43 min |  | 2026-12-02 01:03, without VAD, modal-t4 | 3.9 min | 3841 | 89 | 0.95 | OK |  |  |
| 698 | 42 min |  | 2026-12-02 01:06, without VAD, modal-t4 | 3.9 min | 3841 | 92 | 0.92 | OK |  |  |
| 699 | 52 min |  | 2026-12-02 01:07, without VAD, modal-t4 | 4.5 min | 4457 | 85 | 0.96 | OK |  |  |
| 700 | 48 min |  | 2026-12-02 01:08, without VAD, modal-t4 | 4.5 min | 4410 | 93 | 0.92 | OK |  |  |
| 701 | 41 min |  | 2026-12-02 01:08, without VAD, modal-t4 | 4.2 min | 3632 | 88 | 0.95 | OK |  |  |
| 702 | 44 min |  | 2026-12-02 01:11, without VAD, modal-t4 | 4.8 min | 3810 | 88 | 0.93 | OK |  |  |
| 703 | 39 min |  | 2026-12-02 01:11, without VAD, modal-t4 | 4.2 min | 3721 | 96 | 0.92 | OK |  |  |
| 704 | 42 min |  | 2026-12-02 01:12, without VAD, modal-t4 | 4.2 min | 3964 | 95 | 0.91 | OK |  |  |
| 705 | 44 min |  | 2026-12-02 01:12, without VAD, modal-t4 | 3.9 min | 3835 | 87 | 0.97 | OK |  |  |
| 706 | 39 min |  | 2026-12-02 01:15, without VAD, modal-t4 | 3.5 min | 3471 | 88 | 0.94 | OK |  |  |
| 707 | 39 min |  | 2026-12-02 01:15, without VAD, modal-t4 | 3.4 min | 3404 | 88 | 0.93 | OK |  |  |
| 708 | 39 min |  | 2026-12-02 01:15, without VAD, modal-t4 | 3.6 min | 3604 | 92 | 0.91 | OK |  |  |
| 709 | 39 min |  | 2026-12-02 01:16, without VAD, modal-t4 | 3.6 min | 3488 | 90 | 0.84 | OK |  |  |
| 710 | 37 min |  | 2026-12-02 01:18, without VAD, modal-t4 | 3.4 min | 3404 | 91 | 0.93 | OK |  |  |
| 711 | 37 min |  | 2026-12-02 01:19, without VAD, modal-t4 | 3.4 min | 3366 | 92 | 0.90 | OK |  |  |
| 712 | 43 min |  | 2026-12-02 01:19, without VAD, modal-t4 | 3.8 min | 3703 | 85 | 0.98 | OK |  |  |
| 713 | 42 min |  | 2026-12-02 01:20, without VAD, modal-t4 | 4.0 min | 3747 | 89 | 0.90 | OK |  |  |
| 714 | 40 min |  | 2026-12-02 00:25, without VAD, modal-t4 | 3.6 min | 3397 | 84 | 0.92 | OK |  |  |
| 715 | 42 min |  | 2026-12-02 00:25, without VAD, modal-t4 | 4.1 min | 3914 | 93 | 0.90 | OK |  |  |
| 716 | 44 min |  | 2026-12-02 00:25, without VAD, modal-t4 | 4.2 min | 3827 | 87 | 0.96 | OK |  |  |
| 717 | 47 min |  | 2026-12-02 00:26, without VAD, modal-t4 | 4.6 min | 4146 | 88 | 0.97 | OK |  |  |
| 718 | 55 min |  | 2026-12-02 00:30, without VAD, modal-t4 | 4.7 min | 4466 | 81 | 0.92 | OK |  |  |
| 719 | 54 min |  | 2026-12-02 00:30, without VAD, modal-t4 | 4.7 min | 4416 | 82 | 0.91 | OK |  |  |
| 720 | 58 min |  | 2026-12-02 00:31, without VAD, modal-t4 | 5.5 min | 4925 | 86 | 0.96 | OK |  |  |
| 721 | 59 min |  | 2026-12-02 00:32, without VAD, modal-t4 | 5.9 min | 5009 | 85 | 0.89 | OK |  |  |
| 722 | 58 min |  | 2026-12-02 00:35, without VAD, modal-t4 | 5.2 min | 4500 | 77 | 0.92 | OK |  |  |
| 723 | 51 min |  | 2026-12-02 00:35, without VAD, modal-t4 | 4.9 min | 4475 | 88 | 0.91 | OK |  |  |
| 724 | 59 min |  | 2026-12-02 00:38, without VAD, modal-t4 | 6.5 min | 5283 | 90 | 0.92 | OK |  |  |
| 725 | 59 min |  | 2026-12-02 00:38, without VAD, modal-t4 | 5.9 min | 5114 | 86 | 0.88 | OK |  |  |
| 726 | 52 min |  | 2026-12-02 00:40, without VAD, modal-t4 | 5.3 min | 4791 | 92 | 0.81 | OK |  |  |
| 727 | 50 min |  | 2026-12-02 00:40, without VAD, modal-t4 | 4.8 min | 4626 | 92 | 0.81 | OK |  |  |
| 728 | 43 min |  | 2026-12-02 00:43, without VAD, modal-t4 | 4.7 min | 4126 | 96 | 0.92 | OK |  |  |
| 729 | 46 min |  | 2026-12-02 00:43, without VAD, modal-t4 | 4.7 min | 4140 | 91 | 0.90 | OK |  |  |
| 730 | 48 min |  | 2026-12-02 00:44, without VAD, modal-t4 | 4.5 min | 4220 | 87 | 0.89 | OK |  |  |
| 731 | 48 min |  | 2026-12-02 00:45, without VAD, modal-t4 | 4.0 min | 3715 | 77 | 0.86 | OK |  |  |
| 732 | 44 min |  | 2026-12-02 00:47, without VAD, modal-t4 | 4.1 min | 3516 | 80 | 0.89 | OK |  |  |
| 733 | 45 min |  | 2026-12-02 00:48, without VAD, modal-t4 | 4.6 min | 3855 | 87 | 0.86 | OK |  |  |
| 734 | 38 min |  | 2026-12-02 00:48, without VAD, modal-t4 | 3.5 min | 3457 | 90 | 0.92 | OK |  |  |
| 735 | 40 min |  | 2026-12-02 00:48, without VAD, modal-t4 | 3.8 min | 3323 | 83 | 0.89 | OK |  |  |
| 736 | 39 min |  | 2026-12-02 00:51, without VAD, modal-t4 | 4.3 min | 3593 | 91 | 0.87 | OK |  |  |
| 737 | 42 min |  | 2026-12-02 00:52, without VAD, modal-t4 | 4.4 min | 3638 | 87 | 0.93 | OK |  |  |
| 738 | 41 min |  | 2026-12-01 23:54, without VAD, modal-t4 | 4.0 min | 3582 | 88 | 0.87 | OK |  |  |
| 739 | 44 min |  | 2026-12-01 23:54, without VAD, modal-t4 | 3.9 min | 3797 | 86 | 0.87 | OK |  |  |
| 740 | 40 min |  | 2026-12-01 23:54, without VAD, modal-t4 | 3.8 min | 3453 | 86 | 0.90 | OK |  |  |
| 741 | 41 min |  | 2026-12-01 23:54, without VAD, modal-t4 | 4.3 min | 3613 | 89 | 0.87 | OK |  |  |
| 742 | 37 min |  | 2026-12-01 23:58, without VAD, modal-t4 | 3.5 min | 3325 | 91 | 0.85 | OK |  |  |
| 743 | 42 min |  | 2026-12-01 23:58, without VAD, modal-t4 | 4.2 min | 3341 | 80 | 0.88 | OK |  |  |
| 744 | 51 min |  | 2026-12-01 23:59, without VAD, modal-t4 | 4.4 min | 3402 | 67 | 0.68 | FLAGGED: 1-word loop 8x at 46.3 min; 2-word loop 7x at 50.1 min |  |  |
| 745 | 43 min |  | 2026-12-01 23:59, without VAD, modal-t4 | 4.4 min | 3753 | 88 | 0.91 | OK |  |  |
| 746 | 40 min |  | 2026-12-02 00:02, without VAD, modal-t4 | 4.0 min | 3539 | 88 | 0.88 | OK |  |  |
| 747 | 39 min |  | 2026-12-02 00:02, without VAD, modal-t4 | 3.5 min | 3197 | 81 | 0.93 | OK |  |  |
| 748 | 38 min |  | 2026-12-02 00:02, without VAD, modal-t4 | 3.4 min | 3355 | 87 | 0.92 | OK |  |  |
| 749 | 39 min |  | 2026-12-02 00:03, without VAD, modal-t4 | 3.9 min | 3401 | 87 | 0.92 | OK |  |  |
| 750 | 39 min |  | 2026-12-02 00:06, without VAD, modal-t4 | 4.0 min | 3256 | 84 | 0.89 | OK |  |  |
| 751 | 40 min |  | 2026-12-02 00:05, without VAD, modal-t4 | 3.4 min | 3241 | 81 | 0.88 | OK |  |  |
| 752 | 44 min |  | 2026-12-02 00:06, without VAD, modal-t4 | 4.1 min | 3958 | 89 | 0.90 | OK |  |  |
| 753 | 44 min |  | 2026-12-02 00:07, without VAD, modal-t4 | 4.2 min | 3958 | 89 | 0.90 | OK |  |  |
| 754 | 45 min |  | 2026-12-02 00:10, without VAD, modal-t4 | 4.1 min | 3859 | 86 | 0.89 | OK |  |  |
| 755 | 48 min |  | 2026-12-02 00:10, without VAD, modal-t4 | 4.0 min | 3913 | 81 | 0.87 | OK |  |  |
| 756 | 52 min |  | 2026-12-02 00:11, without VAD, modal-t4 | 4.9 min | 4681 | 91 | 0.91 | OK |  |  |
| 757 | 60 min |  | 2026-12-02 00:13, without VAD, modal-t4 | 5.3 min | 5021 | 84 | 0.93 | OK |  |  |
| 758 | 55 min |  | 2026-12-02 00:15, without VAD, modal-t4 | 5.4 min | 4773 | 86 | 0.93 | OK |  |  |
| 759 | 52 min |  | not recorded | not recorded | 4666 | 90 | 0.86 | OK |  |  |
| 760 | 58 min |  | 2026-12-02 00:17, without VAD, modal-t4 | 5.7 min | 5401 | 92 | 0.89 | OK |  |  |
| 761 | 56 min |  | 2026-12-02 00:19, without VAD, modal-t4 | 6.1 min | 5515 | 99 | 0.86 | OK |  |  |
| 762 | 53 min |  | 2026-12-01 23:29, without VAD, modal-t4 | 4.9 min | 4723 | 89 | 0.93 | OK |  |  |
| 763 | 49 min |  | 2026-12-01 23:29, without VAD, modal-t4 | 4.6 min | 4153 | 85 | 0.95 | OK |  |  |
| 764 | 45 min |  | 2026-12-01 23:28, without VAD, modal-t4 | 4.2 min | 4183 | 93 | 0.89 | OK |  |  |
| 765 | 48 min |  | 2026-12-01 23:29, without VAD, modal-t4 | 4.5 min | 4113 | 86 | 0.91 | OK |  |  |
| 766 | 43 min |  | 2026-12-01 23:32, without VAD, modal-t4 | 3.8 min | 3480 | 81 | 0.90 | OK |  |  |
| 767 | 42 min |  | 2026-12-01 23:33, without VAD, modal-t4 | 3.9 min | 3510 | 83 | 0.93 | OK |  |  |
| 768 | 42 min |  | 2026-12-01 23:33, without VAD, modal-t4 | 4.0 min | 3661 | 87 | 0.93 | OK |  |  |
| 769 | 43 min |  | 2026-12-01 23:33, without VAD, modal-t4 | 4.4 min | 3638 | 85 | 0.92 | OK |  |  |
| 770 | 40 min |  | 2026-12-01 23:36, without VAD, modal-t4 | 3.6 min | 3340 | 83 | 0.90 | OK |  |  |
| 771 | 40 min |  | 2026-12-01 23:37, without VAD, modal-t4 | 4.3 min | 3666 | 92 | 0.93 | OK |  |  |
| 772 | 39 min |  | 2026-12-01 23:36, without VAD, modal-t4 | 3.5 min | 3417 | 87 | 0.93 | OK |  |  |
| 773 | 41 min |  | 2026-12-01 23:37, without VAD, modal-t4 | 3.9 min | 3756 | 92 | 0.90 | OK |  |  |
| 774 | 39 min |  | 2026-12-01 23:40, without VAD, modal-t4 | 3.7 min | 3671 | 94 | 0.92 | OK |  |  |
| 775 | 41 min |  | 2026-12-01 23:41, without VAD, modal-t4 | 4.0 min | 3864 | 93 | 0.90 | OK |  |  |
| 776 | 27 min |  | 2026-12-01 23:40, without VAD, modal-t4 | 2.8 min | 2423 | 89 | 0.86 | OK |  |  |
| 777 | 23 min |  | 2026-12-01 23:40, without VAD, modal-t4 | 2.2 min | 2138 | 95 | 0.91 | OK |  |  |
| 778 | 46 min |  | 2026-12-01 23:44, without VAD, modal-t4 | 4.1 min | 4082 | 88 | 0.91 | OK |  |  |
| 779 | 46 min |  | 2026-12-01 23:44, without VAD, modal-t4 | 4.1 min | 3924 | 86 | 0.85 | OK |  |  |
| 780 | 42 min |  | 2026-12-01 23:44, without VAD, modal-t4 | 4.2 min | 3734 | 89 | 0.93 | OK |  |  |
| 781 | 40 min |  | 2026-12-01 23:44, without VAD, modal-t4 | 3.4 min | 3344 | 83 | 0.91 | OK |  |  |
| 782 | 41 min |  | 2026-12-01 23:48, without VAD, modal-t4 | 3.7 min | 3583 | 87 | 0.85 | OK |  |  |
| 783 | 40 min |  | 2026-12-01 23:48, without VAD, modal-t4 | 3.6 min | 3592 | 89 | 0.86 | OK |  |  |
| 784 | 40 min |  | 2026-12-01 23:48, without VAD, modal-t4 | 3.7 min | 3683 | 91 | 0.96 | OK |  |  |
| 785 | 37 min |  | 2026-12-01 23:48, without VAD, modal-t4 | 3.4 min | 2964 | 79 | 0.94 | OK |  |  |
| 786 | 38 min |  | 2026-12-01 22:55, without VAD, modal-t4 | 3.4 min | 3218 | 86 | 0.96 | OK |  |  |
| 787 | 39 min |  | 2026-12-01 22:56, without VAD, modal-t4 | 3.8 min | 3490 | 90 | 0.92 | OK |  |  |
| 788 | 42 min |  | 2026-12-01 22:56, without VAD, modal-t4 | 4.0 min | 3722 | 88 | 0.93 | OK |  |  |
| 789 | 41 min |  | 2026-12-01 22:56, without VAD, modal-t4 | 3.6 min | 3529 | 86 | 0.95 | OK |  |  |
| 790 | 44 min |  | 2026-12-01 22:59, without VAD, modal-t4 | 4.2 min | 4121 | 95 | 0.87 | OK |  |  |
| 791 | 44 min |  | 2026-12-01 23:00, without VAD, modal-t4 | 4.3 min | 3810 | 87 | 0.94 | OK |  |  |
| 792 | 51 min |  | 2026-12-01 23:00, without VAD, modal-t4 | 4.5 min | 4344 | 85 | 0.96 | OK |  |  |
| 793 | 52 min |  | 2026-12-01 23:01, without VAD, modal-t4 | 5.1 min | 4526 | 87 | 0.94 | OK |  |  |
| 794 | 52 min |  | 2026-12-01 23:05, without VAD, modal-t4 | 5.1 min | 4741 | 92 | 0.91 | OK |  |  |
| 795 | 52 min |  | 2026-12-01 23:05, without VAD, modal-t4 | 5.1 min | 4319 | 83 | 0.93 | OK |  |  |
| 796 | 58 min |  | 2026-12-01 23:06, without VAD, modal-t4 | 5.4 min | 5120 | 89 | 0.87 | OK |  |  |
| 797 | 57 min |  | 2026-12-01 23:07, without VAD, modal-t4 | 5.8 min | 5289 | 92 | 0.90 | OK |  |  |
| 798 | 59 min |  | 2026-12-01 23:10, without VAD, modal-t4 | 5.2 min | 4958 | 85 | 0.91 | OK |  |  |
| 799 | 58 min |  | 2026-12-01 23:11, without VAD, modal-t4 | 5.4 min | 5043 | 87 | 0.94 | OK |  |  |
| 800 | 54 min |  | 2026-12-01 23:11, without VAD, modal-t4 | 5.5 min | 4745 | 88 | 0.94 | OK |  |  |
| 801 | 50 min |  | 2026-12-01 23:12, without VAD, modal-t4 | 4.8 min | 4462 | 89 | 0.86 | OK |  |  |
| 802 | 51 min |  | 2026-12-01 23:15, without VAD, modal-t4 | 5.0 min | 4580 | 90 | 0.93 | OK |  |  |
| 803 | 46 min |  | not recorded | not recorded | 4176 | 91 | 0.89 | FLAGGED: 1-word loop 7x at 38.3 min |  |  |
| 804 | 46 min |  | 2026-12-01 23:16, without VAD, modal-t4 | 4.4 min | 4239 | 93 | 0.92 | OK |  |  |
| 805 | 43 min |  | 2026-12-01 23:17, without VAD, modal-t4 | 5.0 min | 3815 | 89 | 0.89 | OK |  |  |
| 806 | 39 min |  | 2026-12-01 23:19, without VAD, modal-t4 | 3.6 min | 3469 | 89 | 0.94 | OK |  |  |
| 807 | 38 min |  | 2026-12-01 23:19, without VAD, modal-t4 | 3.4 min | 3370 | 88 | 0.86 | OK |  |  |
| 808 | 37 min |  | 2026-12-01 23:20, without VAD, modal-t4 | 3.7 min | 3744 | 100 | 0.91 | OK |  |  |
| 809 | 42 min |  | 2026-12-01 23:22, without VAD, modal-t4 | 4.4 min | 3925 | 93 | 0.90 | OK |  |  |
| 810 | 37 min |  | 2026-12-01 22:24, without VAD, modal-t4 | 3.4 min | 3399 | 91 | 0.83 | OK |  |  |
| 811 | 39 min |  | 2026-12-01 22:25, without VAD, modal-t4 | 3.7 min | 3469 | 90 | 0.87 | OK |  |  |
| 812 | 37 min |  | 2026-12-01 22:25, without VAD, modal-t4 | 3.9 min | 3146 | 86 | 0.94 | OK |  |  |
| 813 | 44 min |  | 2026-12-01 22:26, without VAD, modal-t4 | 4.5 min | 3758 | 85 | 0.89 | OK |  |  |
| 814 | 41 min |  | 2026-12-01 22:29, without VAD, modal-t4 | 4.2 min | 3690 | 89 | 0.95 | OK |  |  |
| 815 | 38 min |  | 2026-12-01 22:28, without VAD, modal-t4 | 3.3 min | 3122 | 83 | 0.86 | OK |  |  |
| 816 | 42 min |  | 2026-12-01 22:30, without VAD, modal-t4 | 4.4 min | 3757 | 89 | 0.84 | OK |  |  |
| 817 | 44 min |  | 2026-12-01 22:30, without VAD, modal-t4 | 4.2 min | 3798 | 86 | 0.94 | OK |  |  |
| 818 | 46 min |  | 2026-12-01 22:32, without VAD, modal-t4 | 4.1 min | 3949 | 86 | 0.90 | OK |  |  |
| 819 | 42 min |  | 2026-12-01 22:33, without VAD, modal-t4 | 3.8 min | 3511 | 84 | 0.89 | OK |  |  |
| 820 | 43 min |  | 2026-12-01 22:34, without VAD, modal-t4 | 4.2 min | 3728 | 87 | 0.92 | OK |  |  |
| 821 | 40 min |  | 2026-12-01 22:35, without VAD, modal-t4 | 4.8 min | 3830 | 95 | 0.92 | OK |  |  |
| 822 | 37 min |  | 2026-12-01 22:36, without VAD, modal-t4 | 3.3 min | 3139 | 84 | 0.90 | OK |  |  |
| 823 | 41 min |  | 2026-12-01 22:37, without VAD, modal-t4 | 4.5 min | 3664 | 90 | 0.89 | OK |  |  |
| 824 | 38 min |  | 2026-12-01 22:38, without VAD, modal-t4 | 3.6 min | 3530 | 92 | 0.89 | OK |  |  |
| 825 | 39 min |  | 2026-12-01 22:39, without VAD, modal-t4 | 3.6 min | 3231 | 83 | 0.94 | OK |  |  |
| 826 | 41 min |  | 2026-12-01 22:40, without VAD, modal-t4 | 3.9 min | 3706 | 90 | 0.93 | OK |  |  |
| 827 | 40 min |  | 2026-12-01 22:42, without VAD, modal-t4 | 4.2 min | 3814 | 94 | 0.92 | OK |  |  |
| 828 | 45 min |  | 2026-12-01 22:43, without VAD, modal-t4 | 4.9 min | 4288 | 95 | 0.93 | OK |  |  |
| 829 | 45 min |  | 2026-12-01 22:44, without VAD, modal-t4 | 5.2 min | 4104 | 91 | 0.94 | OK |  |  |
| 830 | 47 min |  | 2026-12-01 22:44, without VAD, modal-t4 | 4.3 min | 4300 | 92 | 0.90 | OK |  |  |
| 831 | 52 min |  | 2026-12-01 22:46, without VAD, modal-t4 | 4.8 min | 4797 | 92 | 0.92 | OK |  |  |
| 832 | 57 min |  | 2026-12-01 22:49, without VAD, modal-t4 | 6.2 min | 5356 | 93 | 0.92 | OK |  |  |
| 833 | 56 min |  | 2026-12-01 22:50, without VAD, modal-t4 | 5.9 min | 4989 | 88 | 0.86 | OK |  |  |
| 834 | 58 min |  | 2026-12-01 21:53, without VAD, modal-t4 | 6.0 min | 5238 | 90 | 0.90 | OK |  |  |
| 835 | 54 min |  | 2026-12-01 21:54, without VAD, modal-t4 | 6.2 min | 4742 | 88 | 0.84 | OK |  |  |
| 836 | 55 min |  | 2026-12-01 21:54, without VAD, modal-t4 | 6.0 min | 4767 | 86 | 0.86 | OK |  |  |
| 837 | 52 min |  | 2026-12-01 21:53, without VAD, modal-t4 | 5.5 min | 4698 | 91 | 0.92 | OK |  |  |
| 838 | 53 min |  | 2026-12-01 22:00, without VAD, modal-t4 | 6.8 min | 5112 | 96 | 0.94 | OK |  |  |
| 839 | 51 min |  | 2026-12-01 21:59, without VAD, modal-t4 | 5.7 min | 4588 | 91 | 0.95 | OK |  |  |
| 840 | 49 min |  | 2026-12-01 22:00, without VAD, modal-t4 | 6.0 min | 4362 | 90 | 0.95 | OK |  |  |
| 841 | 48 min |  | 2026-12-01 22:00, without VAD, modal-t4 | 5.8 min | 4601 | 96 | 0.92 | OK |  |  |
| 842 | 47 min |  | 2026-12-01 22:05, without VAD, modal-t4 | 5.4 min | 4434 | 95 | 0.92 | OK |  |  |
| 843 | 41 min |  | 2026-12-01 22:04, without VAD, modal-t4 | 4.6 min | 3686 | 90 | 0.93 | OK |  |  |
| 844 | 42 min |  | 2026-12-01 22:05, without VAD, modal-t4 | 4.7 min | 3513 | 84 | 0.87 | OK |  |  |
| 845 | 42 min |  | 2026-12-01 22:04, without VAD, modal-t4 | 4.2 min | 3817 | 91 | 0.92 | OK |  |  |
| 846 | 40 min |  | 2026-12-01 22:09, without VAD, modal-t4 | 4.1 min | 3734 | 93 | 0.92 | OK |  |  |
| 847 | 39 min |  | 2026-12-01 22:09, without VAD, modal-t4 | 4.4 min | 3744 | 95 | 0.89 | OK |  |  |
| 848 | 38 min |  | 2026-12-01 22:09, without VAD, modal-t4 | 4.3 min | 3327 | 88 | 0.90 | OK |  |  |
| 849 | 41 min |  | 2026-12-01 22:09, without VAD, modal-t4 | 4.2 min | 3688 | 90 | 0.90 | OK |  |  |
| 850 | 35 min |  | 2026-12-01 22:13, without VAD, modal-t4 | 3.6 min | 3103 | 89 | 0.92 | OK |  |  |
| 851 | 34 min |  | 2026-12-01 22:12, without VAD, modal-t4 | 3.3 min | 3057 | 89 | 0.91 | OK |  |  |
| 852 | 45 min |  | 2026-12-01 22:14, without VAD, modal-t4 | 4.5 min | 3977 | 89 | 0.91 | OK |  |  |
| 853 | 39 min |  | 2026-12-01 22:14, without VAD, modal-t4 | 4.4 min | 3436 | 89 | 0.96 | OK |  |  |
| 854 | 33 min |  | 2026-12-01 22:15, without VAD, modal-t4 | 3.0 min | 2813 | 85 | 0.97 | OK |  |  |
| 855 | 52 min |  | 2026-12-01 22:18, without VAD, modal-t4 | 5.6 min | 4486 | 86 | 0.96 | OK |  |  |
| 856 | 50 min |  | 2026-12-01 22:19, without VAD, modal-t4 | 5.4 min | 4316 | 86 | 0.96 | OK |  |  |
| 857 | 46 min |  | 2026-12-01 22:19, without VAD, modal-t4 | 4.8 min | 3681 | 80 | 0.97 | OK |  |  |
| 858 | 46 min |  | 2026-12-01 21:16, without VAD, modal-t4 | 4.0 min | 3728 | 81 | 0.93 | OK |  |  |
| 859 | 39 min |  | 2026-12-01 21:15, without VAD, modal-t4 | 3.7 min | 3595 | 92 | 0.95 | OK |  |  |
| 860 | 47 min |  | 2026-12-01 21:16, without VAD, modal-t4 | 4.4 min | 4026 | 85 | 0.91 | OK |  |  |
| 861 | 44 min |  | 2026-12-01 21:15, without VAD, modal-t4 | 3.5 min | 3399 | 78 | 0.92 | OK |  |  |
| 862 | 43 min |  | 2026-12-01 21:20, without VAD, modal-t4 | 4.4 min | 3781 | 88 | 0.93 | OK |  |  |
| 863 | 42 min |  | 2026-12-01 21:20, without VAD, modal-t4 | 4.0 min | 3854 | 91 | 0.94 | OK |  |  |
| 864 | 39 min |  | 2026-12-01 21:20, without VAD, modal-t4 | 4.0 min | 3624 | 92 | 0.94 | OK |  |  |
| 865 | 43 min |  | 2026-12-01 21:20, without VAD, modal-t4 | 4.0 min | 3303 | 76 | 0.93 | OK |  |  |
| 866 | 40 min |  | 2026-12-01 21:23, without VAD, modal-t4 | 3.8 min | 3500 | 88 | 0.93 | OK |  |  |
| 867 | 45 min |  | 2026-12-01 21:24, without VAD, modal-t4 | 4.3 min | 3920 | 87 | 0.88 | OK |  |  |
| 868 | 53 min |  | 2026-12-01 21:25, without VAD, modal-t4 | 4.9 min | 4446 | 83 | 0.88 | OK |  |  |
| 869 | 51 min |  | 2026-12-01 21:25, without VAD, modal-t4 | 4.6 min | 4472 | 88 | 0.88 | OK |  |  |
| 870 | 57 min |  | 2026-12-01 21:29, without VAD, modal-t4 | 5.0 min | 4796 | 84 | 0.91 | OK |  |  |
| 871 | 58 min |  | 2026-12-01 21:30, without VAD, modal-t4 | 6.0 min | 5084 | 88 | 0.93 | OK |  |  |
| 872 | 57 min |  | 2026-12-01 21:33, without VAD, modal-t4 | 7.2 min | 5628 | 99 | 0.84 | OK |  |  |
| 873 | 58 min |  | 2026-12-01 21:31, without VAD, modal-t4 | 6.2 min | 5570 | 96 | 0.90 | OK |  |  |
| 874 | 58 min |  | 2026-12-01 21:35, without VAD, modal-t4 | 6.3 min | 5532 | 95 | 0.91 | OK |  |  |
| 875 | 55 min |  | 2026-12-01 21:36, without VAD, modal-t4 | 5.8 min | 5183 | 95 | 0.90 | OK |  |  |
| 876 | 52 min |  | 2026-12-01 21:45, without VAD, modal-t4 | 5.8 min | 5165 | 100 | 0.83 | OK |  |  |
| 877 | 49 min |  | 2026-12-01 21:38, without VAD, modal-t4 | 5.5 min | 4959 | 100 | 0.83 | OK |  |  |
| 878 | 54 min |  | 2026-12-01 21:39, without VAD, modal-t4 | 5.6 min | 5166 | 95 | 0.92 | OK |  |  |
| 879 | 50 min |  | 2026-12-01 21:39, without VAD, modal-t4 | 4.4 min | 4198 | 84 | 0.93 | OK |  |  |
| 880 | 47 min |  | 2026-12-01 21:42, without VAD, modal-t4 | 5.7 min | 4631 | 98 | 0.94 | OK |  |  |
| 881 | 46 min |  | 2026-12-01 21:43, without VAD, modal-t4 | 4.3 min | 4070 | 88 | 0.93 | OK |  |  |
| 882 | 45 min |  | 2026-12-01 20:47, without VAD, modal-t4 | 4.7 min | 4198 | 94 | 0.92 | OK |  |  |
| 883 | 49 min |  | 2026-12-01 20:47, without VAD, modal-t4 | 4.7 min | 4236 | 86 | 0.96 | OK |  |  |
| 884 | 42 min |  | 2026-12-01 20:47, without VAD, modal-t4 | 4.4 min | 3683 | 88 | 0.95 | OK |  |  |
| 885 | 44 min |  | 2026-12-01 20:47, without VAD, modal-t4 | 4.8 min | 4339 | 99 | 0.91 | OK |  |  |
| 886 | 43 min |  | 2026-12-01 20:51, without VAD, modal-t4 | 4.4 min | 3891 | 91 | 0.95 | OK |  |  |
| 887 | 38 min |  | 2026-12-01 20:51, without VAD, modal-t4 | 3.7 min | 3553 | 93 | 0.96 | OK |  |  |
| 888 | 40 min |  | 2026-12-01 20:52, without VAD, modal-t4 | 4.6 min | 3610 | 90 | 0.94 | OK |  |  |
| 889 | 37 min |  | 2026-12-01 20:51, without VAD, modal-t4 | 3.4 min | 3225 | 88 | 0.95 | OK |  |  |
| 890 | 37 min |  | 2026-12-01 20:54, without VAD, modal-t4 | 3.4 min | 3232 | 86 | 0.94 | OK |  |  |
| 891 | 38 min |  | 2026-12-01 20:55, without VAD, modal-t4 | 3.9 min | 3444 | 90 | 0.93 | OK |  |  |
| 892 | 40 min |  | 2026-12-01 20:56, without VAD, modal-t4 | 4.1 min | 3632 | 91 | 0.92 | OK |  |  |
| 893 | 45 min |  | 2026-12-01 20:56, without VAD, modal-t4 | 4.3 min | 4107 | 91 | 0.97 | OK |  |  |
| 894 | 49 min |  | 2026-12-01 21:00, without VAD, modal-t4 | 5.3 min | 4469 | 91 | 0.97 | OK |  |  |
| 895 | 49 min |  | 2026-12-01 21:00, without VAD, modal-t4 | 5.2 min | 4273 | 88 | 0.97 | OK |  |  |
| 896 | 46 min |  | 2026-12-01 21:00, without VAD, modal-t4 | 4.7 min | 4096 | 89 | 0.97 | OK |  |  |
| 897 | 53 min |  | 2026-12-01 21:01, without VAD, modal-t4 | 5.0 min | 4405 | 83 | 0.97 | OK |  |  |
| 898 | 46 min |  | 2026-12-01 21:04, without VAD, modal-t4 | 4.2 min | 4119 | 89 | 0.97 | OK |  |  |
| 899 | 46 min |  | 2026-12-01 21:05, without VAD, modal-t4 | 4.4 min | 3850 | 84 | 0.98 | OK |  |  |
| 900 | 42 min |  | 2026-12-01 21:04, without VAD, modal-t4 | 3.7 min | 3237 | 78 | 0.96 | OK |  |  |
| 901 | 44 min |  | 2026-12-01 21:06, without VAD, modal-t4 | 4.4 min | 3517 | 80 | 0.98 | OK |  |  |
| 902 | 47 min |  | 2026-12-01 21:08, without VAD, modal-t4 | 4.2 min | 4009 | 85 | 0.98 | OK |  |  |
| 903 | 41 min |  | 2026-12-01 21:08, without VAD, modal-t4 | 3.5 min | 3256 | 80 | 0.96 | OK |  |  |
| 904 | 47 min |  | 2026-12-01 21:09, without VAD, modal-t4 | 4.5 min | 3872 | 82 | 0.98 | OK |  |  |
| 905 | 44 min |  | 2026-12-01 21:10, without VAD, modal-t4 | 3.7 min | 3553 | 81 | 0.98 | OK |  |  |
| 906 | 45 min |  | 2026-12-01 20:15, without VAD, modal-t4 | 4.6 min | 3919 | 88 | 0.97 | OK |  |  |
| 907 | 48 min |  | 2026-12-01 20:15, without VAD, modal-t4 | 4.6 min | 4177 | 87 | 0.97 | OK |  |  |
| 908 | 55 min |  | 2026-12-01 20:16, without VAD, modal-t4 | 5.8 min | 4896 | 90 | 0.97 | OK |  |  |
| 909 | 56 min |  | 2026-12-01 20:16, without VAD, modal-t4 | 5.2 min | 4941 | 88 | 0.96 | OK |  |  |
| 910 | 55 min |  | 2026-12-01 20:20, without VAD, modal-t4 | 5.1 min | 4885 | 89 | 0.97 | OK |  |  |
| 911 | 61 min |  | 2026-12-01 20:21, without VAD, modal-t4 | 5.5 min | 5340 | 87 | 0.97 | OK |  |  |
| 912 | 61 min |  | 2026-12-01 20:21, without VAD, modal-t4 | 5.4 min | 5179 | 85 | 0.96 | OK |  |  |
| 913 | 50 min |  | 2026-12-01 20:21, without VAD, modal-t4 | 4.6 min | 4211 | 84 | 0.97 | OK |  |  |
| 914 | 58 min |  | 2026-12-01 20:27, without VAD, modal-t4 | 6.2 min | 5429 | 93 | 0.96 | OK |  |  |
| 915 | 57 min |  | 2026-12-01 20:26, without VAD, modal-t4 | 5.0 min | 4780 | 83 | 0.97 | OK |  |  |
| 916 | 55 min |  | 2026-12-01 20:27, without VAD, modal-t4 | 5.8 min | 4741 | 87 | 0.95 | OK |  |  |
| 917 | 53 min |  | 2026-12-01 20:27, without VAD, modal-t4 | 6.2 min | 4723 | 89 | 0.96 | OK |  |  |
| 918 | 47 min |  | 2026-12-01 20:30, without VAD, modal-t4 | 4.4 min | 4184 | 88 | 0.97 | OK |  |  |
| 919 | 46 min |  | 2026-12-01 20:31, without VAD, modal-t4 | 4.4 min | 3834 | 84 | 0.97 | OK |  |  |
| 920 | 45 min |  | 2026-12-01 20:32, without VAD, modal-t4 | 4.6 min | 4029 | 89 | 0.97 | OK |  |  |
| 921 | 40 min |  | 2026-12-01 20:31, without VAD, modal-t4 | 3.5 min | 3210 | 80 | 0.98 | OK |  |  |
| 922 | 41 min |  | 2026-12-01 20:35, without VAD, modal-t4 | 4.2 min | 3485 | 86 | 0.97 | OK |  |  |
| 923 | 44 min |  | 2026-12-01 20:36, without VAD, modal-t4 | 5.0 min | 3987 | 92 | 0.97 | OK |  |  |
| 924 | 43 min |  | 2026-12-01 20:35, without VAD, modal-t4 | 4.0 min | 3731 | 87 | 0.98 | OK |  |  |
| 925 | 34 min |  | 2026-12-01 20:35, without VAD, modal-t4 | 3.7 min | 2980 | 87 | 0.97 | OK |  |  |
| 926 | 49 min |  | 2026-12-01 20:39, without VAD, modal-t4 | 4.3 min | 4073 | 84 | 0.97 | OK |  |  |
| 927 | 46 min |  | 2026-12-01 20:40, without VAD, modal-t4 | 4.4 min | 4104 | 89 | 0.96 | OK |  |  |
| 928 | 51 min |  | 2026-12-01 20:40, without VAD, modal-t4 | 4.9 min | 4279 | 84 | 0.97 | OK |  |  |
| 929 | 54 min |  | 2026-12-01 20:41, without VAD, modal-t4 | 4.6 min | 4345 | 80 | 0.97 | OK |  |  |
| 930 | 46 min |  | 2026-12-01 19:41, without VAD, modal-t4 | 4.5 min | 4064 | 89 | 0.97 | OK |  |  |
| 931 | 45 min |  | 2026-12-01 19:41, without VAD, modal-t4 | 4.1 min | 3970 | 89 | 0.97 | OK |  |  |
| 932 | 44 min |  | 2026-12-01 19:41, without VAD, modal-t4 | 3.9 min | 3768 | 87 | 0.96 | OK |  |  |
| 933 | 45 min |  | 2026-12-01 19:41, without VAD, modal-t4 | 4.1 min | 3811 | 84 | 0.97 | OK |  |  |
| 934 | 41 min |  | 2026-12-01 19:45, without VAD, modal-t4 | 3.9 min | 3564 | 86 | 0.97 | OK |  |  |
| 935 | 42 min |  | 2026-12-01 19:46, without VAD, modal-t4 | 4.8 min | 3759 | 90 | 0.96 | OK |  |  |
| 936 | 44 min |  | 2026-12-01 19:45, without VAD, modal-t4 | 4.2 min | 3894 | 88 | 0.97 | OK |  |  |
| 937 | 44 min |  | 2026-12-01 19:47, without VAD, modal-t4 | 5.0 min | 3987 | 90 | 0.97 | OK |  |  |
| 938 | 40 min |  | 2026-12-01 19:50, without VAD, modal-t4 | 5.0 min | 3878 | 97 | 0.97 | OK |  |  |
| 939 | 48 min |  | 2026-12-01 19:50, without VAD, modal-t4 | 4.8 min | 4337 | 89 | 0.97 | OK |  |  |
| 940 | 46 min |  | 2026-12-01 19:51, without VAD, modal-t4 | 4.5 min | 4326 | 94 | 0.95 | OK |  |  |
| 941 | 44 min |  | 2026-12-01 19:52, without VAD, modal-t4 | 4.8 min | 4060 | 92 | 0.97 | OK |  |  |
| 942 | 47 min |  | 2026-12-01 19:55, without VAD, modal-t4 | 4.7 min | 4323 | 91 | 0.97 | OK |  |  |
| 943 | 55 min |  | 2026-12-01 19:56, without VAD, modal-t4 | 5.6 min | 5114 | 93 | 0.96 | OK |  |  |
| 944 | 54 min |  | 2026-12-01 19:56, without VAD, modal-t4 | 5.2 min | 5016 | 93 | 0.96 | OK |  |  |
| 945 | 57 min |  | not recorded | not recorded | 5117 | 90 | 0.97 | FLAGGED: 2-word loop 7x at 56.8 min |  |  |
| 946 | 59 min |  | 2026-12-01 20:01, without VAD, modal-t4 | 6.1 min | 5465 | 93 | 0.97 | OK |  |  |
| 947 | 60 min |  | 2026-12-01 20:02, without VAD, modal-t4 | 5.7 min | 5261 | 88 | 0.97 | OK |  |  |
| 948 | 60 min |  | 2026-12-01 20:02, without VAD, modal-t4 | 6.1 min | 5688 | 95 | 0.96 | OK |  |  |
| 949 | 60 min |  | 2026-12-01 20:04, without VAD, modal-t4 | 6.1 min | 5291 | 89 | 0.97 | OK |  |  |
| 950 | 60 min |  | 2026-12-01 20:08, without VAD, modal-t4 | 6.7 min | 5551 | 93 | 0.96 | OK |  |  |
| 951 | 54 min |  | 2026-12-01 20:07, without VAD, modal-t4 | 5.6 min | 5079 | 95 | 0.96 | OK |  |  |
| 952 | 61 min |  | 2026-12-01 20:09, without VAD, modal-t4 | 6.4 min | 5256 | 86 | 0.97 | OK |  |  |
| 953 | 46 min |  | 2026-12-01 20:09, without VAD, modal-t4 | 4.9 min | 4002 | 88 | 0.97 | OK |  |  |
| 954 | 42 min |  | 2026-12-01 19:11, without VAD, modal-t4 | 3.8 min | 3723 | 89 | 0.96 | OK |  |  |
| 955 | 41 min |  | 2026-12-01 19:12, without VAD, modal-t4 | 4.2 min | 3747 | 91 | 0.97 | OK |  |  |
| 956 | 41 min |  | 2026-12-01 19:12, without VAD, modal-t4 | 4.0 min | 3774 | 92 | 0.97 | OK |  |  |
| 957 | 42 min |  | 2026-12-01 19:12, without VAD, modal-t4 | 3.8 min | 3768 | 89 | 0.97 | OK |  |  |
| 958 | 39 min |  | 2026-12-01 19:15, without VAD, modal-t4 | 4.1 min | 3650 | 93 | 0.97 | OK |  |  |
| 959 | 34 min |  | 2026-12-01 19:15, without VAD, modal-t4 | 3.2 min | 3062 | 89 | 0.97 | OK |  |  |
| 960 | 37 min |  | 2026-12-01 19:16, without VAD, modal-t4 | 3.8 min | 3534 | 96 | 0.96 | OK |  |  |
| 961 | 38 min |  | 2026-12-01 19:16, without VAD, modal-t4 | 3.7 min | 3614 | 94 | 0.96 | OK |  |  |
| 962 | 69 min |  | 2026-12-01 19:22, without VAD, modal-t4 | 6.9 min | 5481 | 80 | 0.96 | OK |  |  |
| 963 | 48 min |  | not recorded | not recorded | 4494 | 94 | 0.95 | FLAGGED: 3-word loop 6x at 47.9 min |  |  |
| 964 | 47 min |  | 2026-12-01 19:21, without VAD, modal-t4 | 4.8 min | 3897 | 83 | 0.95 | OK |  |  |
| 965 | 47 min |  | 2026-12-01 19:21, without VAD, modal-t4 | 4.7 min | 4261 | 91 | 0.96 | OK |  |  |
| 966 | 45 min |  | 2026-12-01 19:25, without VAD, modal-t4 | 4.2 min | 4007 | 89 | 0.96 | OK |  |  |
| 967 | 48 min |  | 2026-12-01 19:25, without VAD, modal-t4 | 4.1 min | 3927 | 82 | 0.95 | OK |  |  |
| 968 | 50 min |  | 2026-12-01 19:26, without VAD, modal-t4 | 5.6 min | 4305 | 87 | 0.96 | OK |  |  |
| 969 | 45 min |  | 2026-12-01 19:27, without VAD, modal-t4 | 4.3 min | 3807 | 85 | 0.97 | OK |  |  |
| 970 | 47 min |  | 2026-12-01 19:29, without VAD, modal-t4 | 4.3 min | 3777 | 80 | 0.97 | OK |  |  |
| 971 | 41 min |  | 2026-12-01 19:29, without VAD, modal-t4 | 4.5 min | 3732 | 91 | 0.95 | OK |  |  |
| 972 | 43 min |  | 2026-12-01 19:31, without VAD, modal-t4 | 4.5 min | 3752 | 86 | 0.97 | OK |  |  |
| 973 | 41 min |  | 2026-12-01 19:31, without VAD, modal-t4 | 3.9 min | 3604 | 87 | 0.95 | OK |  |  |
| 974 | 40 min |  | 2026-12-01 19:33, without VAD, modal-t4 | 4.1 min | 3697 | 92 | 0.95 | OK |  |  |
| 975 | 41 min |  | 2026-12-01 19:34, without VAD, modal-t4 | 4.0 min | 3678 | 90 | 0.95 | OK |  |  |
| 976 | 42 min |  | 2026-12-01 19:35, without VAD, modal-t4 | 4.3 min | 3712 | 89 | 0.95 | OK |  |  |
| 977 | 43 min |  | 2026-12-01 19:35, without VAD, modal-t4 | 4.3 min | 3922 | 91 | 0.95 | OK |  |  |
| 978 | 44 min |  | 2026-12-01 18:35, without VAD, modal-t4 | 4.1 min | 4000 | 92 | 0.98 | OK |  |  |
| 979 | 47 min |  | 2026-12-01 18:36, without VAD, modal-t4 | 5.2 min | 3929 | 84 | 0.96 | OK |  |  |
| 980 | 50 min |  | 2026-12-01 18:36, without VAD, modal-t4 | 4.9 min | 4677 | 93 | 0.96 | OK |  |  |
| 981 | 52 min |  | 2026-12-01 18:37, without VAD, modal-t4 | 6.1 min | 4759 | 91 | 0.95 | OK |  |  |
| 982 | 55 min |  | 2026-12-01 18:42, without VAD, modal-t4 | 6.4 min | 5212 | 96 | 0.94 | OK |  |  |
| 983 | 54 min |  | 2026-12-01 18:41, without VAD, modal-t4 | 5.1 min | 4758 | 87 | 0.96 | OK |  |  |
| 984 | 50 min |  | 2026-12-01 18:42, without VAD, modal-t4 | 5.4 min | 4460 | 89 | 0.95 | OK |  |  |
| 985 | 56 min |  | 2026-12-01 18:44, without VAD, modal-t4 | 7.0 min | 4852 | 87 | 0.96 | OK |  |  |
| 986 | 55 min |  | 2026-12-01 18:47, without VAD, modal-t4 | 6.0 min | 5001 | 92 | 0.96 | OK |  |  |
| 987 | 56 min |  | not recorded | not recorded | 5226 | 94 | 0.94 | FLAGGED: 3-word loop 7x at 55.7 min |  |  |
| 988 | 52 min |  | 2026-12-01 18:48, without VAD, modal-t4 | 5.7 min | 4899 | 93 | 0.97 | OK |  |  |
| 989 | 54 min |  | 2026-12-01 18:50, without VAD, modal-t4 | 5.5 min | 4269 | 80 | 0.97 | OK |  |  |
| 990 | 54 min |  | 2026-12-01 18:53, without VAD, modal-t4 | 5.6 min | 4870 | 90 | 0.97 | OK |  |  |
| 991 | 51 min |  | 2026-12-01 18:53, without VAD, modal-t4 | 5.1 min | 4738 | 93 | 0.95 | OK |  |  |
| 992 | 48 min |  | 2026-12-01 18:53, without VAD, modal-t4 | 4.8 min | 4233 | 88 | 0.96 | OK |  |  |
| 993 | 48 min |  | 2026-12-01 18:55, without VAD, modal-t4 | 5.1 min | 4241 | 88 | 0.96 | OK |  |  |
| 994 | 47 min |  | 2026-12-01 18:57, without VAD, modal-t4 | 4.4 min | 4146 | 88 | 0.96 | OK |  |  |
| 995 | 46 min |  | 2026-12-01 18:58, without VAD, modal-t4 | 4.9 min | 4138 | 90 | 0.96 | OK |  |  |
| 996 | 41 min |  | 2026-12-01 18:57, without VAD, modal-t4 | 3.8 min | 3729 | 90 | 0.95 | OK |  |  |
| 997 | 39 min |  | 2026-12-01 19:00, without VAD, modal-t4 | 4.5 min | 3364 | 87 | 0.96 | OK |  |  |
| 998 | 40 min |  | 2026-12-01 19:01, without VAD, modal-t4 | 3.9 min | 3629 | 90 | 0.97 | OK |  |  |
| 999 | 34 min |  | 2026-12-01 19:01, without VAD, modal-t4 | 3.4 min | 3110 | 92 | 0.96 | OK |  |  |
| 1000 | 30 min |  | 2026-12-01 19:01, without VAD, modal-t4 | 2.9 min | 2762 | 91 | 0.96 | OK |  |  |
| 1001 | 43 min |  | 2026-12-01 19:05, without VAD, modal-t4 | 4.6 min | 3955 | 92 | 0.96 | OK |  |  |
<!-- TABLE END -->
