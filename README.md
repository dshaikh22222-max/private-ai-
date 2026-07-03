# Automy — Fully Offline On-Device AI Assistant

> Your AI. Your phone. No cloud. No tracking. No subscription.

**Stack:** Flutter → Riverpod → MethodChannel + EventChannel → Kotlin Coroutines → JNI → llama.cpp C++ → GGUF model

---

## What's new: In-App Model Download Manager

The app now has a **Models** tab — the single biggest factor in whether
people actually use this app after installing it.

**Before:** user had to manually find a `.gguf` file, transfer it via USB,
then use a file picker. ~80% of users never get past this step.

**Now:** open the **Models** tab → tap **Download** → progress bar with
speed + ETA → tap **Load Model** → done. Zero file managers, zero USB.

```
Models tab
 ├── 5 curated models (Gemma 3, Llama 3.2, Qwen 2.5 ×2, Phi-3)
 ├── Resumable downloads (pause/resume, survives app restart)
 ├── Live speed + ETA display
 ├── One-tap "Load Model" → starts llama.cpp inference
 ├── Delete to free storage
 └── Storage usage shown in app bar
```

### How downloads work

- Files come from `huggingface.co/bartowski` over plain HTTPS `GET`
  with `Range` header support for resume.
- Saved to `<app_documents>/models/<filename>`.
- While downloading, a `.part` file is used; renamed to the final
  name on completion + verification.
- `DownloadService` (`lib/services/download_service.dart`) is a
  singleton — progress streams survive navigation between tabs.

### Why INTERNET permission now exists

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.INTERNET"/>
```

This is used **only** for the user-initiated model download. Once a
model is on disk, chat / OCR / PDF / inference never touch the network
again — this is enforced by the architecture itself (llama.cpp has no
network code path), not just a promise. Settings shows:

```
Your data uploaded     0 bytes
Chats sent to cloud    0
```

---

## Architecture

```
Flutter UI  (Dart)
    │  Riverpod state management
    │
LlamaService  ─── MethodChannel ──► loadModel / freeModel / abort
              ─── EventChannel  ──► token stream (real-time)
DownloadService ─ http (streamed) ─► .gguf files from Hugging Face
                                        │
                               MainActivity.kt  (Kotlin)
                               Coroutines + EventSink
                                        │
                               LlamaBridge.kt  (JNI object)
                               System.loadLibrary("llama_bridge")
                                        │
                               llama_bridge.cpp  (C++ / JNI)
                               Full token generation loop
                               Flash Attention + ARM NEON SIMD
                                        │
                               llama.cpp  (native engine)
                                        │
                               GGUF model file  (~400 MB – 2.4 GB)
```

---

## Quick Start

### Step 1 — Clone llama.cpp

```bash
cd android/app/src/main/cpp
git clone https://github.com/ggerganov/llama.cpp
```

### Step 2 — Add fonts

Download and place in `assets/fonts/`:

| Font | URL |
|------|-----|
| GeistMono-Regular.ttf | https://github.com/vercel/geist-font/releases |
| GeistMono-Medium.ttf  | same |
| GeistMono-Bold.ttf    | same |
| Inter-Regular.ttf     | https://rsms.me/inter/ |
| Inter-Medium.ttf      | same |
| Inter-SemiBold.ttf    | same |
| Inter-Bold.ttf        | same |

> **Tip:** To skip custom fonts temporarily, change
> `GeistMono` → `monospace` and `Inter` → `sans-serif` in
> `lib/theme/theme.dart`. The app will run with system fonts.

### Step 3 — Install NDK in Android Studio

SDK Manager → SDK Tools → NDK (Side by side) → `27.0.12077973`

### Step 4 — Flutter packages

```bash
flutter pub get
```

### Step 5 — Build (always release for real AI speed)

```bash
flutter run --release
```

### Step 6 — Get a model (now in-app!)

1. Open the **Models** tab
2. Tap **Download** on "Gemma 3 1B Instruct" (recommended, ~800 MB)
3. Wait for the progress bar (works on Wi-Fi or mobile data)
4. Tap **Load Model** → green dot appears in Chat
5. Start chatting — fully offline from this point on

---

## Models in the Catalog (OnePlus 11R — Snapdragon 8+ Gen 1, 12 GB RAM)

| Model | Size | RAM | Speed | Best for |
|-------|------|-----|-------|----------|
| **Gemma 3 1B** ⭐ | 800 MB | 4–6 GB | ~12 t/s | General chat (recommended) |
| Llama 3.2 1B | 808 MB | 4–6 GB | ~14 t/s | Fastest replies |
| Qwen 2.5 1.5B | 986 MB | 4–6 GB | ~11 t/s | Coding & reasoning |
| Phi-3 Mini | 2.4 GB | 6–8 GB | ~7 t/s | Highest quality |
| Qwen 2.5 0.5B | 420 MB | 2–4 GB | ~20 t/s | Older/low-RAM phones |

All sourced from `huggingface.co/bartowski` — public, no auth required.

---

## Performance Tuning

**Flash Attention** — already enabled in `llama_bridge.cpp`:
```cpp
cp.flash_attn = true;  // halves KV-cache RAM
```

**More threads** — try 6 threads on Snapdragon 8+ Gen 1:
```
Settings → CPU Threads → 6
```

**KV cache quantization** (saves ~300 MB RAM — add to llama_bridge.cpp):
```cpp
cp.cache_type_k = GGML_TYPE_Q8_0;
cp.cache_type_v = GGML_TYPE_Q8_0;
```

**Vulkan GPU** (experimental — uncomment in llama_bridge.cpp):
```cpp
mp.n_gpu_layers = 99;  // offload all layers to GPU
```

---

## File Structure

```
pai/
├── pubspec.yaml
├── lib/
│   ├── main.dart                    ← App entry + 3-tab nav
│   ├── theme/theme.dart             ← Colors, typography, gradients
│   ├── models/
│   │   ├── models.dart              ← Message, Conversation, AppSettings
│   │   ├── llama_family.dart        ← ModelFamily enum (shared)
│   │   └── model_catalog.dart       ← Curated downloadable models
│   ├── providers/providers.dart     ← All Riverpod providers
│   ├── services/
│   │   ├── llama_service.dart       ← Flutter ↔ native bridge
│   │   ├── download_service.dart    ← Resumable model downloads
│   │   ├── db_service.dart          ← SQLite conversation memory
│   │   └── ocr_service.dart         ← ML Kit OCR + PDF extraction
│   ├── screens/
│   │   ├── chat_screen.dart         ← Streaming chat UI
│   │   ├── models_screen.dart       ← Browse/download/load models
│   │   └── settings_screen.dart     ← Inference params + preferences
│   └── widgets/widgets.dart         ← All shared UI widgets
│
├── android/app/src/main/
│   ├── AndroidManifest.xml          ← INTERNET (downloads only) + others
│   ├── cpp/
│   │   ├── CMakeLists.txt           ← NDK build (ARM64 NEON)
│   │   ├── llama_bridge.cpp         ← JNI bridge (full token loop)
│   │   └── llama.cpp/               ← ← ← GIT CLONE HERE
│   └── kotlin/com/privateai/app/
│       ├── LlamaBridge.kt           ← JNI object declarations
│       └── MainActivity.kt          ← MethodChannel + EventChannel
│
└── assets/
    ├── fonts/                       ← ← ← ADD FONTS HERE
    └── models/                      ← (empty — models download at runtime)
```

---

## V2 Features (already wired in services — just needs UI)

- `ocr_service.dart` → Screenshot + image analysis (ML Kit)
- `ocr_service.dart` → PDF text extraction (Syncfusion)
- `flutter_tts` → Voice responses (toggle in Settings)
- `speech_to_text` → Voice input (already in chat UI)

