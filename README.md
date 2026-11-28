<p align="center">
  <img src="assets/vocal8-icon.png" width="128" alt="Vocal8 icon">
</p>

<h1 align="center">Vocal8</h1>

<p align="center">
  Hold a key, talk, and your words show up wherever you're typing.<br>
  Private dictation for your Mac. Your voice never leaves it.
</p>

<p align="center">
  <a href="https://github.com/Dukeio/vocal8-releases/releases/latest"><b>Download the latest version</b></a>
</p>

---

## What it does

Vocal8 sits in your menu bar. Hold **Fn**, say what you want to type, let go, and the text lands at your cursor. It works in pretty much any app you can paste into: Slack, Gmail, Notion, ChatGPT, VS Code, Terminal, your browser.

Your speech is turned into text on your Mac using Whisper, so it works without the internet and nothing gets recorded or uploaded.

## Features

- **Works offline.** Speech-to-text runs on your Mac.
- **Tidies up as you go.** Adds punctuation and capitals, removes "um" and "uh", and turns "number one... number two..." into a proper list. Long dictations get split into paragraphs.
- **Learned Words.** If Vocal8 keeps mishearing a name or term, teach it once (for example "jason" → "JSON") and it's fixed from then on.
- **Hands-free mode.** Hold the key for 2 seconds and it keeps recording after you let go. Stop it with another hold or a phrase like "that's it". Off by default.
- **Say "paste".** Ending a sentence with "paste" drops in whatever's on your clipboard.
- **Your clipboard is safe.** Vocal8 puts back whatever you'd copied once your text is in. If something goes wrong, your dictation is still one click away under **Paste Last Dictation**.

## Privacy

- Your audio never leaves your Mac.
- No tracking and no analytics.
- Cloud tidy-up (Groq or Gemini, using your own key) is **off** unless you turn it on. When it's on, names and emails are hidden before anything is sent.
- A history of your dictations is kept on your Mac for 3 days to help fix mistakes, then deleted. You can switch it off in Settings.

## Install

1. Download the `.dmg` from the [latest release](https://github.com/Dukeio/vocal8-releases/releases/latest) and drag Vocal8 into Applications.
2. The first time only, right-click Vocal8 and choose **Open**, then **Open** again. Vocal8 isn't notarised by Apple yet, so macOS asks once.
3. Allow **Microphone** and **Accessibility** when asked. Accessibility is what lets Vocal8 paste for you.
4. The setup downloads the speech model (up to 1.6 GB, once).
5. Hold Fn in any text box and start talking.

## Requirements

- macOS 13 Ventura or later
- Apple Silicon or Intel Mac
- On-Mac tidy-up needs Apple Silicon with more than 8 GB of memory, plus a one-off 480 MB download from **Settings → Model**. Without it Vocal8 still tidies punctuation and filler words using simple rules.

## Credits

Vocal8 is built on some great open-source work:

- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) for speech-to-text (MIT)
- [llama.cpp](https://github.com/ggml-org/llama.cpp) for running the tidy-up model (MIT)
- **S1-mini** by **Superwhisper**, the tidy-up model (Apache 2.0)
- [Silero VAD](https://github.com/snakers4/silero-vad) for detecting speech (MIT)
- [Sparkle](https://sparkle-project.org) for updates (MIT)

## About

Vocal8 is made by Duke. It's free to use. This repo holds the downloads and update feed; the source code is private for now.
