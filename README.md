# Voicify

A Flutter app that turns speech into text. Record live or upload an audio file, get a transcript, then save, export or share it.

*Built in 2024.*

## Features

- **Live transcription** from the microphone, with language selection
- **Audio file upload** transcribed through the AssemblyAI API
- **Library** of saved transcripts
- Export a transcript to **PDF**, download it, or share it
- Sign in with email, Google or Facebook; password reset
- Arabic / English interface

## Stack

| Area | Choice |
|---|---|
| State | Bloc / Cubit |
| Speech | `speech_to_text` on device, AssemblyAI for uploaded files |
| Networking | Dio with an `ApiConsumer` abstraction and interceptors |
| Auth and data | Firebase Auth, Cloud Firestore |
| Audio | FFmpeg Kit for conversion |
| Output | `pdf`, `share_plus` |
| Localization | `easy_localization` |

## Running it

```bash
flutter pub get
flutter run
```

You need your own Firebase project (`flutterfire configure`) and an AssemblyAI API key.
