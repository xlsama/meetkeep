<p align="center">
  <img src="screenshots/logo.png" alt="MeetKeep" width="96" height="96"/>
</p>

<h1 align="center">MeetKeep</h1>

<p align="center">
  <strong>When the meeting's over, you're done.</strong><br/>
  A local AI meeting notetaker for Apple Silicon Macs. It records, transcribes, separates speakers, and writes notes on-device — your audio never leaves your Mac.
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

* **Hands-free recording** — Automatically detects calls when you join, then stops and starts transcribing about 10 seconds after the last person leaves. No bot joins your meeting.
* **On-device transcription** — Runs offline on Apple Silicon, supporting Chinese, English, mixed Chinese-English, and 25 European languages, with word-level timestamps synced directly to the audio.
* **Notes worth reading** — Captures decisions, owners, due dates, and open questions. Click any line to jump to that exact moment in the recording, or share a one-page visual summary in chat or status updates.
* **Speaker recognition** — Separates speakers automatically, even in mic-only in-person recordings. Enroll a voice once and the name carries over to future meetings.
* **Flexible capture** — Record from mic only, mic + the meeting app, or mic + system audio. You can also drop in existing audio and video files.
* **Global voice dictation** — Hold the right `⌘` key in any text field to dictate, reusing names and terms learned from your meetings, with optional AI polish.
* **Built for AI agents** — Ships with the `meetkeep` CLI and an agent skill with one-click install for Claude Code and Codex, so your agents can query past meetings.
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

Recording, transcription, and speaker recognition run entirely on your Mac. Audio is never uploaded, and no bot joins your calls. MeetKeep only touches the network in five cases:

1. **Licensing** — Activation, renewal, and deactivation
2. **Updates** — Checking for new versions
3. **Speech models** — One-time download from HuggingFace or a mirror
4. **Anonymous usage statistics** — Feature counts and success/failure rates only, never audio, transcripts, or file names; can be turned off anytime in *Settings › Privacy & Data*
5. **Your AI provider** — Optional; sends only text to the provider you configure, with your approval

Read the [full privacy policy](https://meetkeep.app/privacy/).

## Download & Pricing

* **[Download for Mac](https://meetkeep.app)** — Requires macOS 15+ and Apple Silicon.
* **7-day free trial** with no account or card required, then **$59 one-time** for 2 Macs with free lifetime updates and no subscription.

## Issues & Feedback

This repository is for [bug reports and questions](https://github.com/xlsama/meetkeep/issues).

When reporting a bug, it helps to include:

* MeetKeep version (*Settings › General*) and macOS version
* What you did, what you expected, and what happened
* A diagnostics bundle (*Settings › Privacy & Data › Export Diagnostics…*)
* For transcription or note issues: meeting language and approximate length

---

Want reliable meeting notes and transcripts without uploading your audio to the cloud? [Try MeetKeep free for 7 days](https://meetkeep.app) — no account, no card. Buy once if it earns a spot on your Mac.
