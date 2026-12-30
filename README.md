<p align="center">
  <img src="screenshots/logo.png" alt="MeetKeep" width="96" height="96"/>
</p>

<h1 align="center">MeetKeep</h1>

<p align="center">
  <strong>When the meeting's over, you're done.</strong><br/>
  A local AI meeting notetaker for Apple Silicon Macs. It records, transcribes, separates speakers, and turns calls into structured notes — while your audio never leaves your Mac.
</p>

<p align="center">
  <a href="https://meetkeep.app"><strong>meetkeep.app</strong></a>
  ·
  <a href="https://meetkeep.app/pricing/">Pricing</a>
  ·
  <a href="https://meetkeep.app/use-cases/">Use cases</a>
  ·
  <a href="https://meetkeep.app/benchmarks/">Benchmarks</a>
  ·
  <a href="https://meetkeep.app/compare/">Compare</a>
  ·
  <a href="https://meetkeep.app/changelog/">Changelog</a>
  ·
  <a href="https://github.com/xlsama/meetkeep/issues">Issues</a>
  ·
  <a href="./README.zh-CN.md">中文</a>
</p>

---

<img src="screenshots/en-hero.webp" alt="MeetKeep meeting view: word-level transcript on the left, AI notes on the right" width="100%"/>

## Features

* **One-click recording** — Notices when you join a call and offers to record. It stops about 10 seconds after the call ends and transcribes on its own. No bot ever joins your meeting.
* **On-device transcription** — Runs fully offline on Apple Silicon. Supports English, Chinese, mixed Chinese and English, plus Japanese, Korean, Vietnamese, German, French, Spanish, Italian, Portuguese, Dutch, Polish, and Greek, with word-level timestamps synced to the audio.
* **Notes worth reading** — Captures decisions, owners, due dates, and open questions. Click any line to jump to that exact moment in the recording, or share a one-page visual summary in chat or status updates.
* **Speaker recognition** — Separates speakers automatically, even for in-person meetings recorded on a single mic. Label someone's voice once, and MeetKeep recognizes them in every future meeting.
* **Flexible capture** — Record from your mic, your mic + the meeting app, or your mic + system audio — or drop in existing audio and video files.
* **Dictate anywhere** — Hold the right `⌘` key to dictate in any text field. Locks onto your voice to filter out nearby speakers, picks up names and terms from your meetings, with optional AI polish.
* **Built for AI agents** — Ships with the `meetkeep` CLI and an agent skill — one-click install for Claude Code and Codex, so your agents can search past meetings.
* **Search & export** — Full-text search across every meeting. Export to Markdown, TXT, or audio.
* **Native macOS** — Written in Swift and AppKit for Apple Silicon.

## Works with

<table>
  <tr>
    <td align="center" width="128"><img src="screenshots/platforms/zoom.svg" width="28" height="28" alt="Zoom"/><br/><small>Zoom</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/teams.svg" width="28" height="28" alt="Microsoft Teams"/><br/><small>Microsoft&nbsp;Teams</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/meet.svg" width="28" height="28" alt="Google Meet"/><br/><small>Google&nbsp;Meet</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/slack.svg" width="28" height="28" alt="Slack Huddles"/><br/><small>Slack&nbsp;Huddles</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/tencent.svg" width="28" height="28" alt="Tencent Meeting"/><br/><small>Tencent&nbsp;Meeting</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/feishu.svg" width="28" height="28" alt="Lark"/><br/><small>Lark</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/dingtalk.svg" width="28" height="28" alt="DingTalk"/><br/><small>DingTalk</small></td>
  </tr>
</table>

Detected when you join. Any other app, browser call, or in-person meeting works too via system audio and mic.

## Benchmarks

Tested on public datasets with human transcripts, on one Mac (Apple M1 Max, 32 GB). Lower error rates are better, and the weak results are listed too.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bench/charts/transcription-en-dark.svg"/>
  <img src="bench/charts/transcription-en-light.svg" alt="Error rate by scenario, MeetKeep and Whisper large-v3" width="840"/>
</picture>

<!-- bench:summary -->

| What | Result | Tested on |
| --- | --- | --- |
| English meetings | **7.0%** word error rate on own mics, 18.5% on one room mic | [AMI](https://groups.inf.ed.ac.uk/ami/corpus/) |
| Chinese meetings | **3.4%** character error rate on own mics, 9.3% on one room mic | [AliMeeting](https://www.openslr.org/119/), [AISHELL-4](https://www.openslr.org/111/) |
| Mixed Chinese and English | **11.0%** mixed error rate | [ASCEND](https://huggingface.co/datasets/CAiRE/ASCEND) |
| Who said what | **98.6%** of sentences credited to the right person | [AliMeeting](https://www.openslr.org/119/), [AISHELL-4](https://www.openslr.org/111/), [AMI](https://groups.inf.ed.ac.uk/ami/corpus/): 45 meetings, 16,720 sentences |
| Voiceprints | **0.0309%** of different-person pairs wrongly matched in Chinese, 0.0012% in English | [CN-Celeb](https://www.openslr.org/82/), [VoxCeleb1](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox1.html) |
| Dictation | **89.6%** of names, links, commands, and numbers written correctly | [VoiceCodeBench](https://huggingface.co/datasets/besimple-ai/voice-code-bench) |

<!-- /bench -->

We ran Whisper large-v3 ourselves on the same audio with the same scoring. This is not an industry ranking; public leaderboards have lower error rates.

Full tables, method, and the list of sampled sentences: [bench/](./bench/README.md) · [meetkeep.app/benchmarks](https://meetkeep.app/benchmarks/)

## Privacy

Recording, transcription, and speaker recognition run entirely on your Mac. Audio is never uploaded, and no bot ever joins your calls. MeetKeep only connects to the internet for five things:

1. **Licensing** — Activation, renewal, and deactivation
2. **Updates** — Checking for new versions
3. **Speech models** — One-time download from our own servers in the US or Asia-Pacific
4. **Anonymous usage statistics** — Feature counts and success/failure rates only, never audio, transcripts, or file names; turn it off anytime in *Settings › Privacy & Data*
5. **Your AI provider** — Optional; once you connect one, text goes straight from your Mac to them for notes and dictation polish, never through our servers

Read the [full privacy policy](https://meetkeep.app/privacy/).

## Download & Pricing

* **[Download for Mac](https://meetkeep.app)** — Requires macOS 15+ and Apple Silicon.
* **7-day free trial** with no account or card required, then **[$59 one-time](https://meetkeep.app/pricing/)** — good for 2 Macs, lifetime free updates, no subscription. AI notes use your own API key, and the app opens the right page to create one.

## Issues & Feedback

This repository is for [bug reports and questions](https://github.com/xlsama/meetkeep/issues).

When reporting a bug, it helps to include:

* MeetKeep version (*Settings › General*) and macOS version
* What you did, what you expected, and what happened
* A diagnostics bundle (*Settings › Privacy & Data › Export Diagnostics…*)
* For transcription or note issues: meeting language and approximate length

---

Want reliable meeting notes and transcripts without uploading your audio to the cloud? [Try MeetKeep free for 7 days](https://meetkeep.app) — no account, no card. Buy once if it earns a spot on your Mac.
