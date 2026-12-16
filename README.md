# MetaClean 🛡️

### Your content. Your privacy. Your control.

**MetaClean** is a premium, offline-first Windows desktop application for inspecting and removing supported embedded video metadata.

> **Status:** v1.0.0 · Obsidian Emerald Edition · Pre-release / private beta preparation

![MetaClean Desktop Interface](MetaClean-App-Screenshot.png)

## ✨ Features

- **Video metadata inspection** — Examine embedded tags and technical video properties.
- **Metadata cleaning** — Remove supported metadata and compare before-and-after results.
- **Quality-conscious processing** — Copy compatible video and audio streams without re-encoding.
- **Batch processing** — Process multiple videos and export results as a ZIP archive.
- **Local history** — Review processing activity and manage saved outputs.
- **Storage controls** — Configure retention and preview cleanup operations.
- **Premium desktop experience** — Obsidian Emerald design, 3D Privacy Core, searchable documentation, and interactive guided tour.
- **Offline operation** — Media processing runs locally without uploading files to a cloud service.

## 🎬 Built for creators

MetaClean is designed for content creators, YouTubers, video editors, freelancers, agencies, and privacy-conscious users who want more control over embedded metadata before sharing or delivering their videos.

## 🛠️ Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Application state | Zustand |
| Backend | Python, FastAPI, Uvicorn |
| Media processing | FFmpeg, FFprobe |
| Desktop integration | pywebview |
| Packaging | PyInstaller, Inno Setup |
| Platform | Windows 10 x64 |

## ⚙️ How it works

1. **Select** a supported video.
2. **Inspect** embedded metadata and technical properties.
3. **Clean** supported metadata using local FFmpeg processing.
4. **Compare** the original and cleaned results.
5. **Save** the MP4 output or export batch results.

### Supported inputs

MP4 · MOV · M4V · MKV · WEBM

**Current input limit:** 500 MiB per video.

**Output:** MP4 when the input streams are compatible with the current stream-copy workflow.

## 🧪 Testing

Developer self-test for MetaClean v1.0.0:

- ✅ 16 checks passed
- ✅ 0 checks failed
- ⏳ 2 checks blocked pending independent installer validation

Automated backend tests and frontend lint/build checks have also passed during development.

## 🚧 Release status

MetaClean is currently a **pre-release project**.

The public installer is not available yet. Independent Windows installation testing, distribution compliance, and third-party licensing review remain in progress.

**No public download is provided by this repository.**

## 🔒 Privacy and limitations

MetaClean performs core video processing locally. It does not guarantee complete anonymity or removal of all technical or forensic metadata. It does not remove visible watermarks or guarantee increased reach on social media platforms.

## 🗺️ Roadmap

- [x] Metadata inspection and cleaning
- [x] Batch processing and ZIP export
- [x] Local history and storage controls
- [x] Premium desktop interface and guided onboarding
- [ ] Independent clean-machine installer testing
- [ ] Release compliance and distribution readiness
- [ ] Enhanced Privacy Command Center dashboard
- [ ] Future professional features

## 👨‍💻 Project

**Publisher:** Moussa Tech

**Contact:** Moussa-tech@proton.me

This repository currently serves as a public project showcase. Application source code and release binaries are not published here.

---

**MetaClean — Your content. Your privacy. Your control.**
