# Hadith-Kommentare – Transkripte

Kommentare zu Hadith-Sammlungen: automatisch erzeugte Transkripte (überwiegend Whisper large-v3) von Unterrichtsreihen.
Übernommen am 11.12.2026 aus einer Proton-Drive-Sammlung („Sirah und Hadith Commentary – Transkripte“), ergänzt am 15.12.2026 („YouTube Transcripts“).

| Reihe | Lehrer | Sprache | Lektionen | Hauptfassung | Playlist |
|---|---|---|---|---|---|
| Sharḥ Riyāḍ aṣ-Ṣāliḥīn (Imām an-Nawawī) | Shaykh Muḥammad Saʿīd Ramaḍān al-Būṭī | Arabisch | 1000 | `transcripts/Sharh Riyad as-Salihin/Shaykh Muhammad Sa'id Ramadan al-Buti/Merged/` | https://www.youtube.com/playlist?list=PL01kYZIehH-ootb2tV22DU5pD5Fqa2R57 |
| Sharḥ Ṣaḥīḥ Muslim (an-Nawawī) | Shaykh Muḥammad Ḥasan Hītū | Arabisch | 215 | `transcripts/Sharh Sahih Muslim/Shaykh Hasan Hitu/Whisper/` | https://www.youtube.com/playlist?list=PLqoA3CjOQafUMI7yyM5WIONwE5U-PeXOZ |
| Sharḥ al-Muwaṭṭaʾ (Imām Mālik) | Shaykh Saʿīd al-Kamalī | Arabisch | 372 | `transcripts/Sharh al-Muwatta/Shaykh Sa'id al-Kamali/Whisper/` | https://www.youtube.com/playlist?list=PLFkuO76ICjPljROhOWwZ-z9Jzc81KuxFf |
| Sharḥ al-Muwaṭṭaʾ (Imām Mālik) – Kitab al-Jami | Shaykh Saʿīd al-Kamalī | Arabisch | 36 | `transcripts/Sharh al-Muwatta/Shaykh Sa'id al-Kamali/Kitab al-Jami/Whisper/` | – |
| al-Arbaʿīn an-Nawawiyya (English commentary) | Shaykh Faraz Rabbani | Englisch | 67 | `transcripts/al-Arba'in an-Nawawiyya/Shaykh Faraz Rabbani/Whisper/` | – |
| al-Arbaʿīn an-Nawawiyya (English commentary) | Shaykh Hatem al-Haj | Englisch | 42 | `transcripts/al-Arba'in an-Nawawiyya/Shaykh Hatem al-Haj/Whisper/` | https://www.youtube.com/playlist?list=PLERXZaggdbqQ54-aqgpnl_Qa-RVBelkzF |
| al-Arbaʿīn an-Nawawiyya (English commentary) | Ustadh Masood Yusuf | Englisch | 28 | `transcripts/al-Arba'in an-Nawawiyya/Ustadh Masood Yusuf/Whisper/` | https://www.youtube.com/playlist?list=PL0gwjNqpqS90GwIgYyOqG8KBPItftol1z |
| Sharh ash-Shama'il al-Muhammadiyya | Shaykh Hassan al-Hindi | Arabisch | 40 | `transcripts/ash-Shama'il al-Muhammadiyya/Shaykh Hassan al-Hindi/Whisper/` | https://www.youtube.com/playlist?list=PLr7X7rIaev6JLEyfpR6BbOuZZ_WRyOkco |

## Aufbau

- `transcripts/<Werk>/<Lehrer>/<Fassung>/<NNN> - <Thema> [Video-ID].md` – eine Lektion pro Datei, jeder Absatz beginnt mit `[mm:ss]`.
- Fassungen: `Whisper` (Whisper large-v3), `Merged` (aus mehreren Quellen korrigiert; wo vorhanden die beste Fassung),
  `Jais-ASR`, `Gemini`, `Qwen` (Vergleichstranskripte), `Arqadhi` (redigierte Mitschriften von Freiwilligen).
- `overview.json` (Angaben zur Reihe, Themen je Lektion), `renames.json` (falls vorhanden: Original-YouTube-Titel mit
  Video-ID in `[…]`), `Processing Log.md`, `<Fassung>/Raw Data/` (Rohdaten).

## Hinweise zu den Reihen

### Sharḥ Riyāḍ aṣ-Ṣāliḥīn (Imām an-Nawawī) – Shaykh Muḥammad Saʿīd Ramaḍān al-Būṭī

Arabic lesson series: Imam Muḥammad Saʿīd Ramaḍān al-Būṭī explaining Riyāḍ aṣ-Ṣāliḥīn of Imām an-Nawawī. 1001 recordings, about 825 hours (channel الإمام الشهيد البوطي).

- Lesson number = position in the YouTube playlist. Position 1 is a 10-minute index video ("000 - فهرس"); the teacher's own numbers in the titles drift from the positions.
- The audio quality is poor in many recordings (Talip, 2026-11-29).
- Lessons 1-5 were transcribed with both Whisper large-v3 (Whisper, modal.com T4) and Jais-ASR (Jais-ASR, modal.com L4) as a comparison on poor audio (Talip, 2026-11-29). Jais-ASR has no word timestamps: the lesson is cut into chunks of at most 30 s at pauses, so its timestamps are chunk times. Unreviewed machine output.
- Gemini (2026-12-06, OpenRouter, gemini-3.8-flash, refused chunks gemini-4-hydrogen): its own transcript for all 270 lessons under 70 % Whisper/Jais agreement (227.9 h, 26.58 USD); timestamps only every 2 minutes. In those lessons it is usually the most accurate text (e.g. lesson 307: Whisper and Jais largely invented, Gemini coherent); it also decided differences for Merged. Not checked by listening.
- Qwen (2026-12-09, OpenRouter, qwen/qwen3.8-omni-flash, 2-minute chunks, timestamps only every 2 minutes): its own transcript for 78 lessons without Gemini, as a third witness for Merged: the 7 test lessons 331 436 449 497 555 571 617 and the 71 lessons with the lowest Whisper/Jais agreement among the rest (70-74 %; 868 and 869 are not done: OpenRouter credit ran out). Test: Merged against gemini-3.8-flash on clips of the 7 test lessons 10.3 % -> 8.8 % different words. 0.10 USD per audio hour. Less accurate than Gemini; not checked by listening.

### Sharḥ Ṣaḥīḥ Muslim (an-Nawawī) – Shaykh Muḥammad Ḥasan Hītū

Arabic lesson series: Shaykh Muḥammad Ḥasan Hītū teaching an-Nawawī's commentary (sharh) on Ṣaḥīḥ Muslim. 215 recordings, about 176 hours.

- Lesson number = position in the YouTube playlist (2026-11-22: 215 videos). Positions 115 and 116 are swapped in the playlist: their titles carry the numbers 116 and 115, and almostaneer.com has lesson 115 with the length of position 116 and the other way round. Files keep the playlist order.
- 26 of 215 videos are members-only on YouTube (nos. 165-170, 174, 175, 177, 179, 180, 184, 185, 188, 189, 191, 192, 195, 196, 198, 200, 202, 204, 206, 214, 215). Their recordings were taken from almostaneer.com (https://almostaneer.com/v1/wp-content/uploads/audio/sharh-muslim/sharh-muslim-NNN.mp3, same lesson number); each file's length matched the YouTube video within 1 s. The files keep the YouTube title and id in their names.
- Whisper large-v3 on Kaggle, without VAD and without hotwords. Unreviewed machine output.
- Topics and file names (2026-11-24) are suggestions taken from the Whisper transcripts by scripts/lesson_topics.py (DeepSeek on OpenRouter, from the opening and samples of each lesson) and read through by Claude; not checked by listening.

### Sharḥ al-Muwaṭṭaʾ (Imām Mālik) – Shaykh Saʿīd al-Kamalī

Arabic lesson series: Shaykh Saʿīd al-Kamalī teaching the Muwaṭṭaʾ of Imām Mālik in the transmission of Yaḥyā ibn Yaḥyā al-Laythī. 372 recordings, about 290 hours; lesson 372 (2026-11-22) is in Kitāb al-Iʿtikāf, book 19 of 61.

- The teacher is Mālikī: his explanations follow the Mālikī school, not the Shāfiʿī one.
- Lesson number = the teacher's own lesson count. Lessons 195-372 come from his own channel (playlist above; 344 and 346 are not in that playlist), 1-194 from other uploaders: channel "Takwa", 31-34, 60, 66-70 from "al9or2en", 153 from "Khalid ash-Shamri"; 195 from Takwa because his own upload is an excerpt. Lesson -> video: lesson_to_video.json in the OneDrive folder.
- Not in this series: his parallel series on Kitāb al-Jāmiʿ (book 45, own numbering 001-033, OneDrive sub folder Kitab al-Jami).
- Whisper large-v3, without VAD and without hotwords. Unreviewed machine output.
- Topics and file names (2026-11-28) are suggestions taken from the Whisper transcripts by scripts/lesson_topics.py (DeepSeek on OpenRouter, from the opening and samples of each lesson); read through by Claude, not checked by listening. The YouTube titles are kept in renames.json.

### al-Arbaʿīn an-Nawawiyya (English commentary) – Shaykh Faraz Rabbani

English course (SeekersGuidance, "Nawawi's 40 Hadith Explained"): Shaykh Faraz Rabbani explaining the Forty Hadith of Imām an-Nawawī. 67 recordings, about 71 hours.

- The teacher is Ḥanafī: his explanations follow the Ḥanafī school where fiqh comes up, not the Shāfiʿī one.
- SeekersGuidance course recordings, not from a YouTube playlist, so the timestamps have no links. Moved on 2026-11-29 from `#Durūs/#SEEKERSGUIDANCE/Nawawis 40 Hadith Explained with Shaykh Faraz Rabbani` and numbered 001-067 in the order of the original file names (the course's own numbers 00-36d stay in the names; renames-from-seekersguidance.json in the OneDrive folder lists the original names). Lesson number = this position, not the hadith number; some hadiths have several parts, and there are review and Q&A sessions.
- Order of the two course files numbered 03 (Hadith 02 and On Definitions) is alphabetical, not checked against the course.
- Whisper large-v3, without VAD and without hotwords, language auto (English lessons with Arabic quotations). Unreviewed machine output.
- Topics and file names (2026-11-29) are suggestions taken from the Whisper transcripts by scripts/lesson_topics.py (DeepSeek on OpenRouter); read through by Claude, not checked by listening (042 corrected by hand to "Hadith 25 (continued)"). The hadith number in the file name is taken from the course file name; the course file names are kept in renames.json.

### al-Arbaʿīn an-Nawawiyya (English commentary) – Shaykh Hatem al-Haj

English lesson series: Shaykh Hatem al-Haj explaining the Forty Hadith of Imām an-Nawawī, continuing with Ibn Rajab's additions. 42 recordings, about 37 hours.

- The teacher is Ḥanbalī: his explanations follow the Ḥanbalī school, not the Shāfiʿī one.
- Lesson number = position in the playlist, not the hadith number: the playlist begins with hadith 2 (hadith 1 is not in it), some hadiths have two parts, and lesson 042 is hadith 43 from Ibn Rajab's additions.
- Whisper large-v3, without VAD and without hotwords, language auto (English lessons with Arabic quotations). Unreviewed machine output.
- Topics and file names (2026-11-29) are suggestions taken from the Whisper transcripts by scripts/lesson_topics.py (DeepSeek on OpenRouter); read through by Claude, not checked by listening. The YouTube titles are kept in renames.json. The hadith number in the file name is taken from the YouTube title.

### al-Arbaʿīn an-Nawawiyya (English commentary) – Ustadh Masood Yusuf

English lesson series (UmranTV, weekly from September 2019): Ustadh Masood Yusuf explaining the Forty Hadith of Imām an-Nawawī. 28 recordings, about 34 hours.

- Lesson number = position in the playlist (29 videos). Video 029 is private (JK-mr_Kp13Y) and one more video is hidden by YouTube, so 28 lessons exist.
- Whisper large-v3, without VAD and without hotwords, language auto (English lessons with Arabic quotations). Unreviewed machine output.
- Topics and file names (2026-11-29) are suggestions taken from the Whisper transcripts by scripts/lesson_topics.py (DeepSeek on OpenRouter); read through by Claude, not checked by listening. The YouTube titles are kept in renames.json.

### Sharh ash-Shama'il al-Muhammadiyya – Shaykh Hassan al-Hindi

Arabic (fusha) explanation of ash-Shama'il al-Muhammadiyya of Imam at-Tirmidhi by Shaykh Hassan al-Hindi, chapter by chapter from the Prophet's ﷺ appearance to seeing him in dreams. 40 recordings, about 13.9 hours.

- Not transcribed here: Whisper run by Cihan (github.com/cihanwpt57-dot/shamail-hassan-al-hindi, commit ff3faa8) on Kaggle, 2 x Tesla T4, faster-whisper large-v3, float16, language ar, beam 5, word timestamps, no VAD, condition_on_previous_text off, no prompt or hotwords: the same settings as this repo's own runs. His raw data with word timestamps is in Proton Drive; the transcripts in Whisper/ were written from it with this repo's own writer (2026-12-11). See the Processing Log.
- File names are the YouTube titles, shortened; topics are translations of those titles, not checked by listening. Unreviewed machine output.
