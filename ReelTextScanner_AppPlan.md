# ReelTextScanner — Android App Plan

## The Problem

Instagram Reels (and TikToks, YouTube Shorts, etc.) frequently use a format where text items flash across the screen rapidly — book recommendations, product lists, travel tips, restaurant names, workout routines, etc. There's no way to capture all that text without pausing and screenshotting each frame manually. It's tedious, error-prone, and you inevitably miss items.

**ReelTextScanner** solves this by automatically extracting all on-screen text from a video and compiling it into a clean, copyable, saveable list.

---

## How It Works (User Flow)

1. **Share or paste a Reel** — User shares an Instagram Reel (or TikTok/YouTube Short) directly to the app via Android's share sheet, or pastes a URL, or selects a screen recording from their gallery.
2. **App downloads the video** — The backend fetches the video file from the URL (or uses the local file).
3. **Frame extraction + OCR** — The app samples video frames at a configurable interval, runs OCR on each frame, and identifies unique text blocks.
4. **Deduplication + ordering** — Identical or near-identical text across consecutive frames is merged. The final output is an ordered list of every distinct text item that appeared on screen.
5. **User reviews the list** — Clean UI shows the extracted list. User can edit, delete, reorder, copy, or export.

---

## Core Technical Architecture

### Platform & Language
- **Kotlin** (primary language)
- **Jetpack Compose** (UI)
- **Minimum SDK**: API 26 (Android 8.0) — covers ~95% of active devices
- **Architecture**: MVVM with Clean Architecture layers

### Key Components

#### 1. Video Acquisition Module

| Input Method | Implementation |
|---|---|
| **Share sheet** | Intent filter for `video/*` and URL text from Instagram/TikTok |
| **URL paste** | In-app text field accepting reel URLs |
| **Gallery pick** | Android photo picker for local screen recordings |
| **Screen recording** | Optional built-in screen capture via MediaProjection API |

**Video download** for URL-based input:
- Use **yt-dlp** (via a lightweight backend API or bundled binary) to resolve and download Instagram/TikTok video URLs
- Fallback: Instagram's `?__a=1` endpoint or oEmbed API for public reels
- Cache downloaded videos temporarily in app-specific storage

#### 2. Frame Extraction Engine

- Use **Android's MediaMetadataRetriever** or **FFmpeg (via mobile-ffmpeg)** to extract frames
- **Adaptive sampling strategy:**
  - Start at 2 frames/second (sufficient for most text-flash reels)
  - Detect scene changes using pixel-diff thresholds to increase sampling during rapid transitions
  - Skip frames with <5% pixel difference from the previous (no new content)
- Output: Series of bitmap images with timestamps

#### 3. OCR Pipeline

**Primary: Google ML Kit Text Recognition v2** (on-device)
- Free, no API key needed
- Supports Latin, Chinese, Japanese, Korean, Devanagari scripts
- Works offline after initial model download (~4MB per script)
- Processes individual frames and returns structured text blocks with bounding boxes and confidence scores

**Fallback/Enhancement: Google Cloud Vision API** (cloud-based)
- Higher accuracy for stylized/decorative fonts common in Reels
- Costs $1.50 per 1,000 images (first 1,000/month free)
- Requires network connectivity

**Processing per frame:**
```
Frame → Preprocessing (grayscale, contrast boost, noise reduction)
      → Text region detection (bounding boxes)
      → Character recognition
      → Structured text output with position + confidence
```

#### 4. Text Deduplication & List Assembly

This is the secret sauce — raw OCR output from 60 frames of a 30-second video will contain massive redundancy. The dedup engine:

1. **Fuzzy matching** — Use Levenshtein distance (threshold ~85% similarity) to group text that's essentially the same across frames but may have minor OCR variations
2. **Positional tracking** — Track where text appears on screen. Text in the same position across consecutive frames = same item. New position = new item.
3. **Temporal ordering** — Items are ordered by first appearance timestamp
4. **Confidence scoring** — Each unique item gets a confidence score based on how many frames confirmed it and the average OCR confidence
5. **Category detection** (stretch goal) — Use simple heuristics or an LLM call to detect whether extracted text is a list item vs. UI text, watermarks, or captions ("Follow for more", usernames, etc.) and auto-filter noise

#### 5. User Interface

**Screens:**

- **Home** — Quick actions: paste URL, open gallery, recent scans
- **Processing** — Progress indicator showing frame extraction → OCR → assembly
- **Results** — The extracted list with:
  - Each item shown as an editable card
  - Thumbnail of the frame where each item appeared
  - Swipe to delete false positives
  - Drag to reorder
  - "Copy All" and "Export" buttons
- **History** — Past scans with searchable list names
- **Settings** — OCR language, sampling rate, cloud vs. on-device toggle

**Design language:** Material Design 3 with dynamic color theming.

---

## Data Model

```
Scan {
    id: UUID
    sourceUrl: String?
    sourceType: Enum (SHARE, URL, GALLERY, RECORDING)
    videoPath: String
    createdAt: Timestamp
    title: String (user-editable, auto-generated from first item)
    items: List<ExtractedItem>
}

ExtractedItem {
    id: UUID
    text: String
    confidence: Float (0.0 - 1.0)
    firstSeenTimestamp: Float (seconds into video)
    frameThumbPath: String?
    boundingBox: Rect?
    isFiltered: Boolean (user deleted or auto-filtered)
    order: Int
}
```

**Storage:** Room database for persistence, with DataStore for preferences.

---

## Tech Stack Summary

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose + Material 3 |
| Architecture | MVVM + Clean Architecture |
| OCR (on-device) | Google ML Kit Text Recognition v2 |
| OCR (cloud) | Google Cloud Vision API (optional) |
| Video processing | MediaMetadataRetriever + mobile-ffmpeg |
| Image preprocessing | OpenCV for Android (optional) or Android Bitmap APIs |
| Networking | Retrofit + OkHttp |
| Local database | Room |
| Preferences | Jetpack DataStore |
| Dependency injection | Hilt |
| Video download | yt-dlp backend service or embedded library |
| Background processing | Kotlin Coroutines + WorkManager |

---

## Development Phases

### Phase 1 — MVP (4-6 weeks)
**Goal:** Working end-to-end for local videos (screen recordings of reels)

- Gallery picker for video files
- Frame extraction at fixed 2fps interval
- On-device ML Kit OCR
- Basic dedup (exact + Levenshtein matching)
- Results screen with copy-all functionality
- Room database for history

### Phase 2 — URL Support (2-3 weeks)
**Goal:** Accept Instagram/TikTok URLs directly

- Share sheet integration (receive URLs from other apps)
- Backend microservice for video URL resolution + download (yt-dlp)
- In-app URL paste field
- Loading/progress states for download + processing

### Phase 3 — Intelligence (2-3 weeks)
**Goal:** Smarter extraction and filtering

- Adaptive frame sampling (scene-change detection)
- Positional text tracking across frames
- Auto-filtering of UI noise (usernames, watermarks, "Follow for more")
- Confidence indicators on results
- Frame thumbnails alongside each extracted item

### Phase 4 — Polish & Monetization (2-3 weeks)
**Goal:** Production-ready with revenue model

- Export options: plain text, numbered list, CSV, share to Notes/Keep
- Cloud OCR toggle for higher accuracy (premium)
- Batch processing (multiple reels)
- Onboarding flow
- Analytics (Firebase)
- Subscription or per-scan pricing for cloud features

---

## Key Technical Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| **Stylized/decorative fonts** in Reels reduce OCR accuracy | Medium — some items extracted incorrectly | Image preprocessing (contrast, binarization); cloud Vision API fallback; user editing of results |
| **Instagram blocks video downloads** from URLs | High — core feature broken | Support gallery/screen recording as primary input; rotate user agents; use multiple download strategies |
| **Text overlapping backgrounds** (busy video behind text) | Medium — OCR misreads | Detect text regions and apply local contrast enhancement; use ML Kit's confidence scores to flag uncertain items |
| **Performance on low-end devices** | Medium — slow processing | Offload OCR to background thread; show progressive results; cap frame count; offer cloud processing |
| **Rapid text transitions** (text visible <0.5s) | Medium — missed items | Increase sampling rate for short videos; scene-change detection triggers extra frame grabs |
| **Non-Latin scripts** | Low — limited audience initially | ML Kit v2 supports major scripts; add language selection in settings |

---

## Competitive Landscape

| Existing Solution | Limitation ReelTextScanner Solves |
|---|---|
| **Google Lens** | Single frame only — can't process an entire video automatically |
| **ScreenApp Video OCR** | Web-based, $19/month, not optimized for short-form social content |
| **Manual screenshotting** | Tedious, slow, error-prone, misses items |
| **Tesseract-based tools** | Require technical setup, no mobile UX, poor on stylized fonts |

**Positioning:** The only mobile-native app purpose-built for extracting flash-text lists from social media short-form video.

---

## Monetization Options

1. **Freemium** — 5 free scans/month, unlimited with subscription ($2.99/month or $19.99/year)
2. **Per-scan credits** — Free tier gets 3/day, purchase packs of 50 for $4.99
3. **Premium features** — Cloud OCR (higher accuracy), batch processing, export formats, ad-free
4. **One-time purchase** — $6.99 lifetime (simpler but less recurring revenue)

**Recommended:** Freemium with 5 free scans/month. Cloud OCR and batch processing as premium upsells.

---

## Next Steps

1. Build a quick proof-of-concept: single Kotlin script that takes a video file → extracts frames → runs ML Kit OCR → prints deduplicated text list
2. Validate OCR accuracy on 10-15 sample reels with flashing text
3. Test deduplication logic quality — this is the make-or-break feature
4. Design Figma mockups for the core flow (3 screens)
5. Set up the Android project with Hilt, Compose, Room boilerplate
6. Begin Phase 1 development
