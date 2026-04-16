# CLAUDE.md

## Project Overview

Kokoro TTS Flutter is a Flutter package providing text-to-speech synthesis powered by ONNX Runtime and the Kokoro-TTS neural model. It converts text to phonemes (via the `malsami` G2P engine) and runs ONNX model inference to produce audio. The package is published on pub.dev as `kokoro_tts_flutter`.

**Current version:** 0.2.0  
**Dart SDK:** >=3.0.0 <4.0.0  
**Flutter SDK:** >=3.10.0  
**License:** MIT

## Repository Structure

```
lib/
  kokoro_tts_flutter.dart    # Public API exports
  main.dart                  # Default Flutter counter app (not part of library)
  src/
    kokoro.dart              # Core TTS engine - orchestrates the full pipeline
    tokenizer.dart           # Text normalization, phonemization, tokenization
    onnx_model_runner.dart   # ONNX Runtime session management and inference
    audio_utils.dart         # Silence trimming, RMS, audio concatenation
    config.dart              # KokoroConfig, TokenizerConfig, constants
    models/
      voice.dart             # Voice with style vectors and dimension handling
      tts_result.dart        # TtsResult container with PCM conversion
assets/
  af_heart.json              # Pre-converted voice embeddings (example voice)
  lexicon.json               # Custom word-to-phoneme overrides
  tokenizer_vocab.json       # Phoneme character to token ID mapping
  us_gold.json               # CMU dict gold pronunciations (for malsami)
  us_silver.json             # CMU dict silver pronunciations (for malsami)
test/
  tokenizer_test.dart        # Phonemization unit tests (~128 assertions)
  tts_audio_test.dart        # Full TTS pipeline test with WAV generation
  widget_test.dart           # Basic widget smoke test
integration_test/
  tts_audio_test.dart        # End-to-end TTS with audio playback
  tts_audio_test_int8.dart   # Int8 quantized model integration tests
  driver.dart                # Test driver
example/                     # Git submodule -> Flutter-Kokoro-TTS-Example repo
ios/                         # iOS platform config (min iOS 16.0, CocoaPods)
```

## Key Dependencies

| Package | Purpose |
|---|---|
| `flutter_onnxruntime` | ONNX model inference (wraps native ORT) |
| `malsami` | Grapheme-to-phoneme conversion (English) |
| `just_audio` | Audio playback |
| `path_provider` | Temp directory access for model file workaround |
| `ffi` | Foreign function interface |
| `flutter_lints` | Linting (dev) |

## Architecture

The TTS pipeline flows: **Text -> Tokenizer (phonemize) -> Tokenizer (tokenize) -> OnnxModelRunner (inference) -> AudioUtils (trim/concat) -> TtsResult**

### Core Classes

- **`Kokoro`** (`lib/src/kokoro.dart`): Main entry point. Lazy-initialized via `initialize()` / `ensureInitialized()`. Loads voices from JSON, resolves voice by string ID or `Voice` object, runs inference, trims silence, returns `TtsResult`. Supports both batch (`createTTS`) and streaming (`createTTSStream`) modes.

- **`Tokenizer`** (`lib/src/tokenizer.dart`): Handles text-to-phoneme conversion with a multi-level fallback chain: (1) custom lexicon lookup, (2) malsami G2P engine, (3) rule-based grapheme-to-phoneme, (4) letter-by-letter spell-out. Uses `_advancedSplit()` to separate words/punctuation/whitespace and preserve formatting. The `tokenize()` method converts phoneme strings to integer token IDs via vocabulary lookup.

- **`OnnxModelRunner`** (`lib/src/onnx_model_runner.dart`): Wraps `flutter_onnxruntime`. Loads ONNX models from assets (via temp file workaround) or file paths. Pads tokens with start/end zeros to match the Python kokoro-onnx implementation. Supports both `input_ids` (newer) and positional (older) model input formats. Uses `Int64List` for token IDs and `Float32List` for style vectors.

- **`Voice`** (`lib/src/models/voice.dart`): Holds style vectors indexed by token length. `getStyleVectorForTokens()` selects the appropriate vector and pads/truncates to 256 dimensions.

- **`AudioUtils`** (`lib/src/audio_utils.dart`): Static utilities for RMS-based silence trimming (ported from kokoro-onnx Python), amplitude-to-dB conversion, and audio buffer concatenation. Handles both `Float32List` and `Int8List`.

- **`TtsResult`** (`lib/src/models/tts_result.dart`): Immutable result container with audio samples, sample rate (24000 Hz), duration, and phonemes. Provides `toPcm()` and `toInt16PCM()` conversion methods.

## Important Constants

- `maxPhonemeLength = 510` - Max phoneme string length before tokenization fails
- `sampleRate = 24000` - Audio output sample rate in Hz
- Style vector dimension: 256 (padded/truncated in `Voice._ensureCorrectDimensions`)

## Build & Run Commands

```bash
# Get dependencies
flutter pub get

# Run static analysis
flutter analyze

# Run unit tests (requires Flutter test environment with asset bundling)
flutter test

# Run a specific test file
flutter test test/tokenizer_test.dart

# Run integration tests (requires a connected device/emulator + model files)
flutter test integration_test/tts_audio_test.dart
```

## Testing Notes

- Tests require `TestWidgetsFlutterBinding.ensureInitialized()` for `rootBundle` asset access.
- Unit tests in `test/tokenizer_test.dart` cover phonemization extensively with expected outputs from the Python malsami reference implementation.
- `test/tts_audio_test.dart` runs the full TTS pipeline and generates a WAV file - requires the ONNX model file (`kokoro-v1.0.onnx`) and voice file in assets.
- Integration tests require a physical device or emulator with model files deployed.
- The tokenizer test suite initializes once in `setUpAll` and reuses the instance.

## Model Files

Model files are **not** version-controlled (listed in `.gitignore`). They must be downloaded separately:

- `kokoro-v1.0.onnx` - Main ONNX TTS model (from [kokoro-onnx releases](https://github.com/thewh1teagle/kokoro-onnx/releases))
- `voices-v1.0.bin` / `voices.json` - Voice embeddings (same source, convert `.bin` to JSON for Flutter)
- Optional: `kokoro-v1.0-int8.onnx` - Int8 quantized model for smaller footprint

## Code Style & Conventions

- **Linting:** Uses `package:flutter_lints/flutter.yaml` (standard Flutter recommended rules)
- **Naming:** Classes in PascalCase, private members prefixed with `_`, constants in camelCase (`maxPhonemeLength`, `sampleRate`)
- **Documentation:** Public APIs use `///` doc comments
- **Error handling:** Throws `ArgumentError` for invalid inputs, `StateError` for uninitialized access, `Exception` for runtime failures
- **Logging:** Uses `debugPrint` (kokoro.dart, onnx_model_runner.dart) and `developer.log` with named loggers (tokenizer.dart)
- **Null safety:** Fully null-safe (Dart 3.0+)

## Platform Support

- **iOS:** Configured (minimum iOS 16.0, CocoaPods with `onnxruntime-objc 1.21.0`)
- **Android/Web/Desktop:** Not configured in this repository - consumers must set up platform-specific ONNX Runtime dependencies per [flutter_onnxruntime troubleshooting docs](https://github.com/masicai/flutter_onnxruntime/blob/main/doc/troubleshooting.md)

## Known Workarounds & TODOs

- **Asset loading workaround** (`onnx_model_runner.dart:40-48`): ONNX models loaded from assets are written to a temp file first because `createSessionFromAsset` has issues in package integration tests.
- **Malsami asset loading hack** (`tokenizer.dart:59-68`): The malsami package doesn't correctly load its bundled assets when used as a dependency in tests, so dictionaries are manually loaded from `packages/malsami/assets/`.
- **Phoneme batching** (`kokoro.dart:234-241`): Currently returns single batch. TODO noted for proper batching of very long phoneme strings.
- **GPU support** (`onnx_model_runner.dart:64`): Only CPU provider is used. TODO for GPU when flutter_onnxruntime supports provider selection.

## Git Submodule

The `example/` directory is a git submodule pointing to `https://github.com/yansigit/Flutter-Kokoro-TTS-Example`. After cloning, run:

```bash
git submodule update --init
```
