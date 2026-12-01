# Recorder

Records your **microphone** and, at the same time, the **sound of your PC** — the other people in a call, a video, a webinar — and saves everything as one `.m4a` file.

## Recording

- Open **Recorder** from the bar and press **Record**, or press **Win+Alt+R** from any app.
- **Pause** / resume, and **Stop and save**.
- While recording, the **label next to the bar** shows a red dot and the time, even when the bar is hidden. Clicking it opens the recorder (a stray click never stops it).
- The panel shows the **level** of the microphone.

**Win+Alt+R** starts and stops from anywhere. If another app already uses it (often the Xbox Game Bar), the panel tells you.

## What it records

You choose it in [Settings](Settings) → **Recorder** (the ⚙ in the Recorder panel), or quickly from the microphone button in the panel. Changes apply from the next recording.

- **Choose the microphone**.
- **Also record system audio (calls, videos)** — on by default. What your PC plays goes on a second track and is mixed in at the end.
- **Also the devices other apps use (e.g. Discord)** — on by default. Brim records **every** microphone and **every** output on separate tracks. At the end it keeps all the outputs, and only the microphones another app was actually using (checked every 2 seconds).

  This is what makes **Discord** (or Teams, Zoom…) work even when it uses a headset that isn't Windows' default device: you get the call and your voice, without doubling your voice through another microphone. If no app was using a microphone, the chosen one is used.

## After recording

- When you stop, the tracks are mixed and compressed to **`.m4a`** (AAC); the temporary WAV files are deleted.
- **Last recording**: play it, show it in its folder, or move it to the **Recycle Bin**.
- All recordings are in the [Library](Library-and-transcripts), which can also **transcribe** them automatically.

## If Brim or the PC closes suddenly

While recording, Brim writes WAV files that are kept valid every few seconds. At the next start it finds them, mixes them and saves the recording: you lose at most the last seconds.

## Clear messages

The panel tells you when something's wrong: the microphone is **blocked by Windows privacy**, there's **no microphone**, it was **unplugged**, or **only silence** is coming in ("is the microphone on and not muted?").

> Microphone blocked? **Settings → Privacy & security → Microphone** → turn on **"Let desktop apps access your microphone"**.

## Where recordings are saved

In `%LOCALAPPDATA%\Brim\Recordings` (the 📂 button opens it). Next to each recording, Brim may keep small files with the same name: the transcript (`.transcript.json`) and the voice levels used to tell who speaks (`.voices.json`).
