# ReelTextScanner

Android app that extracts flashing on-screen text from Instagram Reels, TikToks, and YouTube Shorts into clean, copyable lists.

## Project Overview

ReelTextScanner solves the problem of capturing rapidly flashing text in short-form social media videos (book lists, product recommendations, travel tips, etc.) by automatically extracting, deduplicating, and presenting all on-screen text.

## Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose + Material Design 3
- **Architecture:** MVVM + Clean Architecture
- **OCR (on-device):** Google ML Kit Text Recognition v2
- **OCR (cloud, optional):** Google Cloud Vision API
- **Video processing:** MediaMetadataRetriever + mobile-ffmpeg
- **Image preprocessing:** OpenCV for Android (optional) or Android Bitmap APIs
- **Networking:** Retrofit + OkHttp
- **Database:** Room
- **Preferences:** Jetpack DataStore
- **DI:** Hilt
- **Video download:** yt-dlp backend service
- **Background work:** Kotlin Coroutines + WorkManager
- **Min SDK:** API 26 (Android 8.0)

## Core Pipeline

```
Video Input → Frame Extraction (adaptive sampling) → Image Preprocessing → OCR → Fuzzy Deduplication → Ordered List Output
```

## Key Modules

1. **Video Acquisition** - Share sheet, URL paste, gallery picker, screen recording
2. **Frame Extraction Engine** - Adaptive sampling at ~2fps with scene-change detection
3. **OCR Pipeline** - ML Kit on-device with optional Cloud Vision fallback
4. **Text Deduplication** - Levenshtein fuzzy matching (~85% threshold), positional tracking, temporal ordering
5. **UI** - Home, Processing, Results, History, Settings screens

## Development Phases

- **Phase 1 (MVP):** Local video → frame extraction → OCR → dedup → results list
- **Phase 2:** URL support via share sheet + yt-dlp backend
- **Phase 3:** Adaptive sampling, positional tracking, noise filtering
- **Phase 4:** Export options, cloud OCR premium, batch processing, monetization

## Data Model

- `Scan` — represents a single video processing job (id, source, items, timestamp)
- `ExtractedItem` — individual text item (text, confidence, timestamp, bounding box, thumbnail)

## Build & Run

```bash
# Standard Android Gradle build
./gradlew assembleDebug

# Run tests
./gradlew test

# Lint
./gradlew lint
```

## Code Conventions

- Follow Kotlin coding conventions and Android best practices
- Use Kotlin Coroutines for async work (not RxJava)
- Compose UI with state hoisting pattern
- Repository pattern for data layer
- Use cases in domain layer
- ViewModels expose UI state via StateFlow
