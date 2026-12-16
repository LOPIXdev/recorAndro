<p align="center">
  <img src="https://github.com/user-attachments/assets/370caac8-e316-4fa6-bee0-6a5765e95f06" width="180" alt="RecorAndro logo">
</p>

<h1 align="center">RecorAndro</h1>
<p align="center"><strong>From long recordings to transcription-ready packages.</strong></p>
<p align="center">Android Companion · Local-first audio engineering · A LOPIX project</p>
<p align="center">
  <a href="#android-companion">Android app</a> ·
  <a href="#how-it-works">Workflow</a> ·
  <a href="#getting-started">Get started</a> ·
  <a href="#engineering-and-validation">Engineering</a>
</p>

---

## A better starting point for transcription

A lecture, meeting or workshop may end with an hour of audio, several photos of slides or whiteboards, and a collection of files that still need to be prepared before transcription can begin. RecorAndro turns that unstructured recording into a consistent, organized set of inputs for the next stage of the workflow.

Built for **authorized recordings in lecture halls, meetings and study sessions**, RecorAndro processes existing audio locally, normalizes levels when needed, splits long recordings into manageable segments, and exports verified ZIP packages with audio and readable metadata. Optional photographs preserve additional context from the same session without complicating the audio-only export workflow.

The project brings a Python/FFmpeg processing engine into an installable Android companion, rather than requiring a desktop editing session for every recording. Its goal is to reduce repetitive preparation before human or AI-assisted transcription — while keeping the original recording intact and media processing on the device. RecorAndro prepares the inputs; it does not generate the transcript itself.

**Current product:** signed Android Companion `v0.2.0-android-rc1`, powered by the local Termux runtime and Python engine `0.1.0`. The Processing Deck is also available through a local browser interface for demonstration and fallback use. The companion requires manual Termux startup and pairing; a standalone Android runtime is a future direction.

## Android Companion

The Android application is the primary product interface. Select an existing recording, optionally attach relevant images, follow verified processing milestones, and access the resulting packages — through three focused screens.

<table>
  <tr>
    <th width="33%">01 · New run</th>
    <th width="33%">02 · Processing</th>
    <th width="33%">03 · Export</th>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/61ee0333-bc12-45af-9ca5-ef37c7167897" width="230" alt="Android companion New run screen on a Redmi Note 10 Pro"></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/f8d1849c-943f-4a81-9921-61a4ec2ad22b" width="230" alt="Android companion showing an active run and its last verified milestone"></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/c042a9e2-f7ab-400b-9f31-67744723aba9" width="230" alt="Android companion offering native Save As and Share for a verified ZIP"></td>
  </tr>
  <tr>
    <td>Choose audio and optional photos.</td>
    <td>Track the actual processing state.</td>
    <td>Save or share verified packages.</td>
  </tr>
</table>

<sub>Development captures: New run on a physical Redmi Note 10 Pro; Processing and native ZIP actions on an Android 12 emulator. These are functional captures, not conceptual mockups.</sub>

## How it works

```text
Authorized recording + optional photos
                |
                v
     Import & preserve original
                |
                v
   Inspect -> Normalize -> Segment
                |
                v
      Verify audio and manifests
                |
                v
     Part ZIPs + optional archive
                |
                v
   Human or AI-assisted transcription
           (external tools)
```

- **Audio preparation:** FFmpeg/ffprobe inspection, Auto/Force/Off normalization, deterministic segmentation and independent audio-part verification. Long recordings target roughly 25-minute segments with a five-second end overlap, avoiding gaps and unnecessarily short tails.
- **Structured context:** JSON and Markdown manifests describe the recording, part boundaries and source-relative timing. Optional images retain available metadata and an indexed session association; camera timestamps are treated as hints, not exact audio synchronization or semantic image analysis.
- **Reliable delivery:** Each part ZIP contains its audio and two manifests. A separate, optional Full Archive can preserve applicable originals, photo context and generated documents. The default is audio-part packaging without Full Archive.
- **Recovery and privacy:** Managed originals remain immutable, output integrity is checked with hashes, and recoverable sessions resume from verified milestones. Processing is local; sharing with a transcription service is a separate, deliberate user action.

## Engineering and validation

RecorAndro is an end-to-end Android and media-processing engineering project: an installable application, a local processing pipeline, persistent session state, and a verified export contract. The mobile companion was developed in Java around the existing Processing Deck instead of duplicating the audio engine.

| Layer | Implementation |
| --- | --- |
| Android application | Java, Android SDK, WebView, Android document picker, native ZIP Save As/Share |
| Local interface | Responsive HTML, CSS and vanilla JavaScript; authenticated HTTP loopback |
| Processing engine | Python 3.10+, FFmpeg, ffprobe; Termux on Android |
| Reliability | Immutable imports, storage preflight, SHA-256, artifact registry, atomic publication, resume/retry |
| Build & verification | Gradle, JVM unit tests, Python unittest, Android emulator and physical-device checks |

### Evidence from development

| Result | Recorded evidence |
| --- | --- |
| **295/295** | Historical Android core acceptance tests passed, including the optional attachment subsystem. |
| **~61.5 minutes → 3 ZIPs** | A real long-form M4A completed on a physical Redmi Note 10 Pro through the browser Processing Deck. The managed original passed a separate read-only integrity comparison. |
| **Native export & recovery** | Android 12 emulator tests verified Save As and Share receiver hashes, cancellation, and interrupted M4A recovery under the same session ID. |
| **Signed Android RC1** | Release APK built and signature verified; nine focused JVM tests passed in the final-icon build. |

The physical Redmi A4 companion build completed audio processing and displayed verified exports. Full physical-device acceptance of the final signed RC1, including native Save As, Share and interrupted recovery, remains incomplete in the recorded release evidence. These results are not claims of universal Android compatibility or a measured transcription-speed improvement.

### Development milestones

| Phase | Milestone |
| --- | --- |
| Audio foundation | Android/Termux compatibility, immutable import, inspection and normalization |
| Processing engine | Segmentation, overlapping exports, persistent state and recovery |
| Package workflow | Deterministic manifests, verified ZIPs, optional photo attachments and full archive |
| Mobile product | Processing Deck, Android companion, native file selection, export and signed release candidate |

## Getting started

**Android companion requirements:** Android 12 or newer (minimum API 31), Termux, Python 3.10+, FFmpeg and ffprobe. The APK is a companion to the local runtime, not a standalone installer for the processing engine.

From the reviewed source checkout in Termux, start the Processing Deck:

```sh
export RECORANDRO_DATA_ROOT="$HOME/recorandro-data"
python -m recorandro.mobile_ui --port 8765
```

Open the companion and pair using the current private launch code printed by Termux. Alternatively, open the complete private URL in a browser on the same device. Select a recording, process it and export the verified result. Raw AAC can be rejected when safe duration verification is unavailable; M4A, MP3 and WAV are the preferred inputs.

The final signed Android RC1 has been built; GitHub Release publication is pending. Follow the [Android installation and release guide](docs/ANDROID_COMPANION_RELEASE_EVIDENCE.md) for the reviewed artifact and device instructions.

## Technical documentation

| Topic | Reference |
| --- | --- |
| Product scope and quick start | [Core technical freeze](docs/V0_1_FREEZE.md) · [CLI workflow](docs/PROCESS_AUDIO.md) |
| Android architecture | [Companion architecture](docs/ANDROID_COMPANION_ARCHITECTURE.md) · [Mobile UI](docs/MOBILE_UI_PROTOTYPE.md) |
| Audio and context | [Media contract](docs/MEDIA_CONTRACT.md) · [Manifests](docs/MANIFEST_SCHEMA.md) · [Visual attachments](docs/VISUAL_ATTACHMENTS.md) |
| Integrity and recovery | [Session recovery](docs/SESSION_RECOVERY.md) · [Packaging](docs/PACKAGE_AND_ARCHIVE.md) |
| Release evidence | [Core acceptance](docs/V0_1_RELEASE_EVIDENCE.md) · [Android RC1 evidence](docs/ANDROID_COMPANION_RELEASE_EVIDENCE.md) |

## Looking ahead

The next product direction is a self-contained Android runtime that removes the manual Termux setup, with broader device qualification and easier handoff to external transcription workflows. A dedicated portfolio showcase can present the recording-to-package journey without adding complexity to the application itself.

---

<p align="center"><sub>Developed by LOPIX · Android audio processing & transcription preparation</sub></p>
