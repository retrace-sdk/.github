<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/retrace-sdk/retrace/main/assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/retrace-sdk/retrace/main/assets/logo-light.svg">
    <img alt="Retrace — Mobile Flight Recorder" src="https://raw.githubusercontent.com/retrace-sdk/retrace/main/assets/logo-light.svg" width="340">
  </picture>

  <p><strong>Zero-infrastructure Flight Recorder for Android &amp; iOS — powered by Rust.</strong><br/>
  Turn vague mobile bug reports into 26 KB MP4 or 39 KB WebP crash replays delivered straight to Email, Slack, Discord, Jira, or S3.</p>

  <p>
    <img alt="Zero Network" src="https://img.shields.io/badge/Network-0%20Lines%20%2F%200%20Permissions-10B981?style=flat-square">
    <a href="https://central.sonatype.com/artifact/io.github.retrace-sdk/retrace-android"><img alt="Maven Central" src="https://img.shields.io/maven-central/v/io.github.retrace-sdk/retrace-android?style=flat-square&label=Maven%20Central&color=3DDC84&logo=android&logoColor=white"></a>
    <img alt="Android" src="https://img.shields.io/badge/Android-API%2021%2B%20(16KB%20ELF)-3DDC84?style=flat-square&logo=android&logoColor=white">
    <img alt="iOS" src="https://img.shields.io/badge/iOS-13%2B%20SwiftPM-000000?style=flat-square&logo=apple">
    <img alt="License" src="https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-blue?style=flat-square">
  </p>
</div>

---

## Repositories

| Repository | Description | Platform |
| :--- | :--- | :--- |
| **[`retrace-sdk/retrace`](https://github.com/retrace-sdk/retrace)** | Main monorepo: shared Rust core (`retrace-core`), JNI, C-ABI FFI, Android SDK, iOS SDK, CLI, and docs | Rust · Android · iOS |
| **[`retrace-sdk/retrace-ios`](https://github.com/retrace-sdk/retrace-ios)** | Lightweight Swift Package Manager distribution repo (pre-built SLSA-attested `RetraceFFI.xcframework`) | iOS 13+ · macOS 13+ |

## Why Teams Choose Retrace

- **0.88 ms/frame hot path** with zero `MediaCodec` conflicts and zero per-frame allocations
- **2-segment rotating `mmap` + CRC32** survives crashes, OOM, `SIGSEGV`, and Android LMK kills
- **In-RAM PII redaction** (`retraceMask()`, automatic password masking, opt-in `maskAllText` GDPR/Fintech mode)
- **Silent auto crash reporting + zero-backend delivery**: 3-line `onCrashReplay` auto-delivery on crash restart (0 user taps → Slack/Discord/Server/Sentry) plus built-in 1-line Email & OS Share Sheet reports
- **Verifiable Supply Chain**: Zero-permission Android SDK, Apple `PrivacyInfo.xcprivacy`, and SLSA Build Provenance attestations on every release
