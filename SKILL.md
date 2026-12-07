---
name: voice2text-minutes
description: Turn every audio file in a folder (for example a Google Drive voice-memo folder) into plain-text meeting minutes with nothing omitted, save each minutes file back into the same folder, optionally delete the finished audio, and optionally email each finished minutes file. Use when the user points at a folder of recordings and asks for minutes, 議事録, transcripts, or summaries of voice memos, lessons, meetings, or talks, especially when they want the text saved beside the audio, the audio removed afterwards, or the result sent by email.
---

# Voice2Text Minutes

Process a folder of recordings end to end, one file at a time. Each recording becomes a readable plain-text minutes file. The audio is the source of truth: never invent names, numbers, or decisions that cannot be heard.

## Workflow

### 1. Inventory and tracking

- List every audio file in the folder the user named. Record name, size, and duration for each.
- If a task tool is available and the user wants tracking, create one parent task with a subtask per file, plus subtasks for login/access checks and final verification. Update each subtask as its file moves through transcription, minutes, saving, deletion, and sending.
- Report the count and total duration before starting, so the user knows the scale of the work.

### 2. Download and verify

- Download each file at original quality. Chat attachments often downscale media; prefer the shared folder the user named.
- Verify the downloaded size matches the source size before transcribing. A silent zero-byte or truncated download must never be treated as the recording.

### 3. Transcribe

- Detect the spoken language per file from a few samples (start, middle, end). A folder can mix languages; do not assume one language for all files.
- Transcribe in bounded chunks so an interruption can resume without starting over. Keep timestamps in the working transcript.
- For long recordings, prefer a faster decoding setting after confirming on a short sample that quality stays acceptable. Accuracy on names and numbers matters more than speed; recheck those ranges with a slower setting.
- Recheck unclear ranges before writing minutes: try the other plausible language, different settings, or a shorter chunk. Overlapping group discussion and silence often produce hallucinated filler lines; treat repeated generic lines with suspicion and mark the range as unclear instead of quoting them.
- Note where the recording starts or ends mid-conversation, and where speech is inaudible.

### 4. Write the minutes

Write organized minutes, not a cleaned-up transcript. A transcript with punctuation added is a failure: the reader should grasp the whole session from the headings alone, then find any detail under them.

- Plain text, in the language the user asked for. If the speech is in another language, render it into the requested language without changing the meaning.
- Structure every file the same way:
  1. Title line naming the session by its content (for example `議事録：<topic>`), not by the recording file name.
  2. `【議題概要】` — a short paragraph (2–4 sentences) saying what was presented or discussed, by whom, and what the main conclusions or targets were.
  3. One section per topic, goal, or speaker, headed with ` * <section title>`. Use `■ <subheading>` inside a section when it has distinct parts (for example current state, targets, actions).
  4. Short bullet lines (`・…`) under each heading, one point per line. Put numbers, targets, and deadlines in the bullet that states them, keeping the original figures and units.
  5. End with decisions, action items, or next steps when the recording contains them, under their own heading.
- Reorganize by topic, not by speaking order. Merge the same point made twice, drop filler, false starts, and repeated phrasing, and paraphrase into clear written sentences. Keep the speaker's meaning and emphasis; do not keep their sentence structure.
- Omit nothing substantive: decisions, action items, names, dates, numbers, amounts, corrections, questions, and homework or next steps all belong in the minutes. Reorganizing is not summarizing away: every distinct fact, figure, and commitment must survive, even when the prose around it is rewritten.
- Repeated practice (for example language-lesson drills) can be grouped as repeated practice, but every distinct word, expression, correction, and example must be kept.
- Mark uncertainty explicitly, with an approximate timestamp: unclear name, unclear section name, inaudible passage. Never present a guessed name or title as fact; if context suggests a reading, say so.
- Do not add greetings, signatures, or commentary that was not in the recording.
- Before saving, reread the draft as a reader: if any paragraph still reads like spoken words in sequence, rewrite it into headings and bullets.

### 5. Save back and verify

- Save the minutes as a text file in the same folder as the audio, named after the recording (for example `<recording name> 議事録.txt` or `<recording name> minutes.txt`).
- Verify the saved file by name and size, and read it back when possible, before doing anything destructive.

### 6. Delete finished audio (only when asked)

- Only after the minutes file is saved and verified, delete that recording if the user asked for deletion.
- Prefer a recoverable trash over permanent deletion, and tell the user which one was used.
- Confirm the audio no longer appears in the folder listing.

### 7. Email finished minutes (only when asked)

- Send each finished minutes file as its own email as soon as it is ready; do not wait for the whole folder unless the user asks to batch.
- Use the exact minutes text as the body, with a clear subject naming the recording.
- Use only the login route the user approved. Never quote, log, or copy passwords, tokens, or magic links into messages, task notes, or reports.
- Verify delivery from the sent result or the receiving mailbox. If the outcome is unclear, check before resending; never resend blindly.

### 8. Progress and completion

- Report progress per file: done, transcribing, or not started. Long recordings take time; say so plainly instead of going silent.
- At the end, verify the folder contains the minutes files and no remaining processed audio, and that every requested email was delivered.
- Close or remove the tracking tasks according to the user's convention, and summarize what was saved, deleted, and sent, including any passages that stayed unclear.
