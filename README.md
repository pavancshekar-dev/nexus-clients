# Nexus Client Apps

Pre-built client apps for [QpiAI Nexus](https://github.com/qpiai/nexus) — the open-source edge intelligence platform.

This repo holds **release binaries only**. The source code for each client lives in the main Nexus repo:

- 🤖 **Android** — `nexus-android-v7/` (Kotlin · llama.cpp JNI · TFLite)
- 📱 **iOS / macOS** — `nexus-ios/` (Swift 6 · MLX)
- 💻 **Desktop** — `nexus-desktop-v2/` (Electron · node-llama-cpp)
- 🎯 **Flutter** — `nexus_mobile/` (Riverpod · Hive)

## Downloads

Grab the latest builds from the **[Releases page](https://github.com/pavancshekar-dev/nexus-clients/releases)**.

## Why a separate repo?

Source code stays small and clones fast. Binary artifacts (~600 MB – 1 GB per release) live here, served free via GitHub Releases CDN — unlimited bandwidth, 2 GB per file.

## License

Apache 2.0 — same as the main Nexus repo.
