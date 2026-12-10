# Library and transcripts

All your recordings in one place, turned into **text you can search**, with **who speaks when** and a **summary** of the conversation. Everything is done **on your PC** by models that run on your own computer: no audio and no text is sent anywhere.

## The list

Open **Library & transcripts** from the bar.

- Recordings from the newest, with **date, length and state** (Transcribed, Not transcribed, Transcribing 40%, Summarizing…).
- On each row: **transcribe** (or stop), **play**, and **move to the Recycle Bin** (together with its transcript).
- Click a row to open its transcript.
- The folder button at the top opens the recordings folder.

## The first time: the models

To transcribe, Brim needs the **speech model**, downloaded once (a banner in the list offers it). With **Recognize who speaks** on, it also downloads the small **voice models** (35 MB). For summaries, the **language model** is downloaded from the Summary tab the first time.

| For | Accurate (default) | Light |
|---|---|---|
| **Speech** (Whisper) | large-v3-turbo · 550 MB | small · 190 MB, for PCs without a good graphics card, a few more mistakes |
| **Who speaks** | pyannote + CAM++ · 35 MB | — |
| **Summaries** | Qwen3.5 9B · 6.2 GB, graphics card with 8 GB or more | Qwen3.5 4B · 2.8 GB, smaller graphics cards or the processor alone |

You choose them in the options (see below). With a graphics card, transcription and summaries are many times faster.

## Transcribing

- With **Transcribe new recordings automatically** (on by default), every new recording is transcribed as soon as it's saved.
- Otherwise, use the transcribe button on its row, or **Transcribe** in the transcript page.
- Transcriptions run **in the background, one at a time**: you can close the panel. Progress shows on the row and in the label next to the bar.
- **Language**: **Auto** recognizes it for each recording; or force **Italiano** / **English**.

## The transcript

- Each passage has its **time**: **click it to listen from there**. The passage being played is highlighted.
- **▶** plays / pauses, **copy** copies the text (`[1:23] Marco: …`), 📂 shows the file in its folder.
- **Click the title to give the call a name** (e.g. "Sprint review"): Enter saves, Esc cancels. If the calendar has an event at that time, its name is suggested. The name shows in the list and in the search results.
- **Esc** goes back to the list.

### Who speaks

With **Recognize who speaks** on, the transcript shows a **name above the passages** each time the speaker changes, in a different color for each voice.

- **You**: recognized from the separate tracks of the [Recorder](Recorder) — when your microphone is speaking and the call is quiet, it's you. This works even when you talk over the others.
- **Person 2, Person 3…**: the other voices, told apart by the voice models.
- **Click a name to rename it** (e.g. "Marco") for the whole recording: Enter saves, Esc cancels. Names show in search results and in the copied text too.
- Sometimes the voice models split **one person in two**. If you give a voice a name another voice already has, Brim asks whether they're the **same person**: **Same person: merge** joins their passages under one name and one color; **Two different people** keeps them apart.

> The best results come from calls recorded with **headphones**: with speakers, your microphone also hears the others.

### Summary

The **Summary** tab shows the summary of the conversation, in four parts: **Summary**, **Key points**, **Decisions**, **Action items**. It's written in the language of the conversation.

- With **Summarize new transcripts automatically** (on by default), it's made right after the transcription.
- Otherwise **Summarize** in the tab; **Summarize again** redoes it (for example after renaming the speakers).
- Long conversations are summarized in parts, then as a whole.
- **Copy** in this tab copies the summary (Markdown).

### Archive

Once a call is summarized, you may no longer need the audio, which takes most of the space (the text is a few KB). The **archive** button (🗄) at the top of the transcript:

1. asks for a **name** (the calendar event's, if there is one);
2. **Keep the transcript too** (on by default): you can still search it and summarize again. Off: only the summary stays;
3. **Archive**: the audio goes to the **Recycle Bin**; name, summary, who spoke and (if kept) the transcript stay in the Library.

Archived calls stay in the list, marked **Archived**, without the play button; their passages can be read and searched but not listened to.

To do it automatically: [Settings](Settings) → **Library** → **Archive summarized calls automatically**: after 7, 30 or 90 days (the transcript is kept). Only summarized calls are archived.

## Search

The search box looks inside **all transcripts**: words match as the beginning of a word, accents don't matter. Each result shows the recording, the time and the speaker; **click it to open the transcript and listen from that point**.

## Options

**Options…** at the bottom of the list opens the [Settings](Settings) on the **Library** page:

| Option | |
|---|---|
| **Transcribe new recordings automatically** | on by default |
| **Recognize who speaks** | on by default |
| **Summarize new transcripts automatically** | on by default |
| **Use the graphics card** | much faster; turn it off if transcriptions or summaries fail, or on a PC without a good graphics card |
| **Language** | Auto, Italiano, English |
| **Speech** | Accurate / Light |
| **Summaries** | Accurate / Light |
| **Archive summarized calls automatically** | Never (default), after 7, 30 or 90 days — see [Archive](#archive) |
| **Delete unused models (… GB)** | appears when there are downloaded models you no longer use; click twice to confirm |

## Where it's saved

- Recordings and their transcripts (`name.transcript.json`, with speakers and summary): `%LOCALAPPDATA%\Brim\Recordings`
- Models: `%LOCALAPPDATA%\Brim\Models`
