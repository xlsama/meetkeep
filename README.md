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

* **Hands-free recording** — Starts recording as soon as you join a call, wraps up about 10 seconds after everyone leaves, and transcribes automatically. No bot ever joins your meeting.
* **On-device transcription** — Runs fully offline on Apple Silicon. Supports English, Chinese, mixed English-Chinese, and 25 European languages, with word-level timestamps synced to the audio.
* **Notes worth reading** — Captures decisions, owners, due dates, and open questions. Click any line to jump to that exact moment in the recording, or share a one-page visual summary in chat or status updates.
* **Speaker recognition** — Separates speakers automatically, even for in-person meetings recorded on a single mic. Label someone's voice once, and MeetKeep recognizes them in every future meeting.
* **Flexible capture** — Record from your mic, your mic + the meeting app, or your mic + system audio — or drop in existing audio and video files.
* **Dictate anywhere** — Hold the right `⌘` key to dictate in any text field. It picks up names and terms from your meetings, with optional AI polish.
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

Auto-detected when you join. Any other app, browser call, or in-person meeting works too via system audio and mic.

## Privacy

Recording, transcription, and speaker recognition run entirely on your Mac. Audio is never uploaded, and no bot ever joins your calls. MeetKeep only connects to the internet for five things:

1. **Licensing** — Activation, renewal, and deactivation
2. **Updates** — Checking for new versions
3. **Speech models** — One-time download from Hugging Face or a mirror
4. **Anonymous usage statistics** — Feature counts and success/failure rates only, never audio, transcripts, or file names; turn it off anytime in *Settings › Privacy & Data*
5. **Your AI provider** — Optional; only sends text to the provider you choose, and only after you approve

Read the [full privacy policy](https://meetkeep.app/privacy/).

## Download & Pricing

* **[Download for Mac](https://meetkeep.app)** — Requires macOS 15+ and Apple Silicon.
* **7-day free trial** with no account or card required, then **$59 one-time** — good for 2 Macs, lifetime free updates, no subscription.

## Issues & Feedback

This repository is for [bug reports and questions](https://github.com/xlsama/meetkeep/issues).

When reporting a bug, it helps to include:

* MeetKeep version (*Settings › General*) and macOS version
* What you did, what you expected, and what happened
* A diagnostics bundle (*Settings › Privacy & Data › Export Diagnostics…*)
* For transcription or note issues: meeting language and approximate length

---

Want reliable meeting notes and transcripts without uploading your audio to the cloud? [Try MeetKeep free for 7 days](https://meetkeep.app) — no account, no card. Buy once if it earns a spot on your Mac.
