<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Roijuyy/meeting-scribe"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Roijuyy/meeting-scribe/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Roijuyy/meeting-scribe/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Roijuyy/meeting-scribe star, fork and clone history" src="https://opensourceads.com/api/widget/Roijuyy/meeting-scribe/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Roijuyy/meeting-scribe"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Roijuyy/meeting-scribe/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Roijuyy/meeting-scribe/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Roijuyy/meeting-scribe sponsor" src="https://opensourceads.com/api/widget/Roijuyy/meeting-scribe/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Roijuyy/meeting-scribe/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Roijuyy/meeting-scribe/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Roijuyy/meeting-scribe/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">Meeting Scribe</h1>

<p align="center">
  <img src="https://img.shields.io/github/stars/Roijuyy/meeting-scribe?style=social" alt="GitHub stars" />
  <img src="https://img.shields.io/github/last-commit/Roijuyy/meeting-scribe" alt="Last commit" />
  <img src="https://img.shields.io/github/issues/Roijuyy/meeting-scribe" alt="Open issues" />
  <img src="https://img.shields.io/github/languages/top/Roijuyy/meeting-scribe" alt="Top language" />
</p>

<p align="center">A free, private meeting transcription app for macOS that runs entirely on your Mac.</p>

---

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

Meeting Scribe is a macOS meeting recorder that turns recorded meetings into speaker-labeled transcripts and summaries. It is a mirror of [scosman/Biscotti](https://github.com/scosman/Biscotti), which describes itself as a private and free meeting recorder. Recording, transcription, and AI processing all happen on your Mac: no cloud service, no bot joining your call, and no subscription.

The app is written in Swift and organized as a SwiftUI application backed by local Swift packages for audio capture and shared app logic.

## What it does

1. **Record.** The app captures your microphone and your Mac's system audio from meeting apps, or you can import an existing audio or video file.
2. **Transcribe.** On-device speech recognition produces a transcript split by speaker.
3. **Understand.** A local language model writes a summary, pulls out action items, and works out who is speaking.

Audio and transcripts stay on your Mac.

## Features

- **Private by design.** Recording, transcription, and AI run on your Mac, and your data stays local.
- **Free.** No account, no subscription.
- **Local AI summaries.** Summaries, action items, meeting titles, and speaker names are generated locally.
- **Multiple transcription engines.** Cohere Transcribe, NVIDIA Parakeet, Whisper, and Apple Speech are supported.
- **Works with any app.** Meetings in Zoom, Teams, Meet, FaceTime, Slack huddles, or in-person conversations can be recorded without joining the call.
- **Speaker identification.** Transcripts are split by speaker and tagged with speaker names.
- **Calendar awareness.** Upcoming meetings from connected calendars can trigger start prompts and enrich summaries.
- **MCP integration.** Meeting notes can be queried from MCP-capable apps such as Claude Desktop or LM Studio.
- **Auto-stop.** The app detects when a call ends and stops recording.
- **Custom vocabulary.** Uncommon names and jargon can be added for engines that support it (Whisper and Parakeet).
- **Separate audio channels.** Microphone and other participants are captured as separate tracks.
- **Markdown notes.** Notes are written in Markdown and linked to the point in the meeting where they were taken.
- **Send to notes apps.** A summary can be sent to the clipboard, Obsidian, Bear, or Apple Notes.
- **Import and export.** Audio files can be imported, and meetings can be exported to CSV.

### Transcription engines

| Engine | Notes |
|---|---|
| Cohere Transcribe 2.0 Nano | Highest accuracy according to upstream testing; runs via FluidAudio |
| NVIDIA Parakeet TDT | Faster than Whisper; supports custom vocabulary; runs via FluidAudio |
| Apple Speech | Built into macOS 26 and later; fastest but least accurate |
| Whisper V3 Turbo | Widest language coverage; supports custom vocabulary; runs via WhisperKit |

Speaker identification uses Pyannote through SpeakerKit. Summaries use Google Gemma 4 models through llama.cpp.

## Quick start / Installation

### Requirements

- A Mac with Apple Silicon (M1 or later)
- macOS 15 (Sequoia) or later
- 16 GB of RAM recommended

### Option 1: Direct download

1. Download `Biscotti.dmg` from the latest release of the upstream project.
2. Open the disk image and copy **Biscotti.app** to your Applications folder.
3. Open Biscotti and follow the setup flow to grant microphone, system audio, and calendar permissions.

### Option 2: Homebrew

```bash
brew install biscotti
```

Then open Biscotti and follow the same setup steps as above.

## Usage

Once installed, typical use looks like this:

- **Record a meeting:** start recording from the app, or accept a prompt when a meeting app becomes active.
- **Import a recording:** drag an audio or video file into the window, or choose **File → Import Audio File…**.
- **Send notes elsewhere:** use the send action on a meeting to copy the summary or push it to a supported notes app.
- **Connect an AI client:** point an MCP-capable app at the local MCP server to query your meeting notes. Setup notes are in [`App/ConnectingMCP.md`](App/ConnectingMCP.md).

Import and export behavior is described in [`App/ImportingExporting.md`](App/ImportingExporting.md), and URL scheme behavior is described in [`App/deeplinks.md`](App/deeplinks.md).

## Configuration

Settings are changed inside the app:

- **Transcription engine:** the app recommends one based on your Mac, and you can change it in Settings.
- **Ignored apps:** apps can be added to an ignore list in Settings so they do not trigger meeting prompts.
- **Calendars:** calendars synced to the macOS Calendar app can be used for meeting start notifications and speaker matching.

No configuration files are required for normal use.

## Project structure

```text
.
├── App/                     # macOS app target (entitlements, resources, sources)
├── ManualTestApp/           # Companion app for manual test scenarios
├── Packages/
│   ├── AudioCapture/        # Swift package: microphone and system audio capture
│   └── BiscottiKit/         # Swift package: data store, intelligence, UI modules
├── .github/workflows/       # CI and release checks
├── .githooks/               # Git hooks (pre-commit)
├── Brewfile                 # Homebrew dependencies
├── Makefile                 # Build and project helper targets
├── CLAUDE.md                # Notes for AI coding assistants
└── LICENSE.md               # License text
```

<details>
<summary>Selected modules in <code>Packages/BiscottiKit/Sources</code></summary>

- `AppCore`: application state, scheduling, and post-processing queue
- `AudioImport`: converting and classifying imported files
- `Calendar`: calendar access and event matching
- `DataStore`: persistent models, migrations, search index, and voiceprints
- `DesignSystem`: shared SwiftUI components, fonts, and icons
- `Intelligence`: model management, prompts, and meeting analysis
- `MCPServer`: local MCP server and meeting tools
- `MeetingDetection`: detection of active meeting audio apps
- `Notifications`, `OnboardingUI`, `MeetingListUI`, `MeetingDetailUI`, `MenuBarUI`, and related UI modules

</details>

## Development

The repository contains two local Swift packages with test targets. From a clone, you can run their tests with SwiftPM:

```bash
cd Packages/AudioCapture
swift test
```

```bash
cd Packages/BiscottiKit
swift test
```

Other development setup is driven by the repository's `Makefile`, `Brewfile`, and the `project.yml` files in `App/` and `ManualTestApp/`. Check those files for the current build targets and dependencies. The `.githooks/pre-commit` hook and the workflows in `.github/workflows/` show the checks the project runs.

To use the repository's Git hooks, point Git at the bundled hooks directory:

```bash
git config core.hooksPath .githooks
```

## Contributing

Contributions are welcome. A typical workflow:

```bash
git clone https://github.com/Roijuyy/meeting-scribe.git
cd meeting-scribe
git checkout -b my-change
# make your changes, then run the package tests
(cd Packages/AudioCapture && swift test)
(cd Packages/BiscottiKit && swift test)
git commit -am "Describe your change"
git push -u origin my-change
```

Then open a pull request against this repository. Keep changes focused, and include or update tests where behavior changes.

## License

This project is licensed under the **PolyForm Perimeter License 1.0.1**. See [LICENSE.md](LICENSE.md) for the full text.

## Provenance and credits

This repository mirrors [scosman/Biscotti](https://github.com/scosman/Biscotti), a private meeting transcription app for macOS by Steve Coseman. The application design, features, and code originate from that project and remain under its license terms.

The commit history in this repository has been re-authored to this repository's owner, so it does not reflect the original upstream authors' commits. Refer to the upstream project for its complete history and authorship.

Upstream also credits these projects:

- [WhisperKit and SpeakerKit](https://github.com/argmaxinc/argmax-oss-swift) from Argmax
- [FluidAudio](https://github.com/FluidInference/FluidAudio) from Fluid Inference
- [llama.cpp](https://github.com/ggml-org/llama.cpp) for local language models

<details>
<summary>Third-party licenses</summary>

The app bundles licence texts for its dependencies under `Packages/BiscottiKit/Sources/LicenceData/Resources/`, including llama.cpp, swift-nio, swift-log, swift-collections, and the MCP Swift SDK. Review those files for the full set of third-party notices.

</details>
