# Sanjeevani AI

An Android first-aid guide for medical emergencies, built for quick use
under stress: large, high-visibility tiles, step-by-step instructions,
and text-to-speech so the guidance can be listened to hands-free.

The app covers **9+ emergency scenarios**, including snake bite, choking, burns,
heart attack, fracture, electric shock, severe bleeding, high fever,
heat stroke, and poisoning — with content in **English and Kannada**,
aimed at rural and low-connectivity communities where the first few
minutes matter and help may be far away.

> This app provides general first-aid information only. It is not a
> substitute for professional medical care — in an emergency, call your
> local emergency number.

## Features

- Emergency category tiles for fast selection
- Step-by-step guidance per scenario, with do's and don'ts
- Bilingual content: English and Kannada
- Text-to-speech playback of instructions (Android TTS)
- Works fully offline — all guidance is stored in the app; no account,
  no network needed

## Tech stack

- **Language/UI:** Kotlin, Jetpack Compose, Material 3
- **Voice:** Android Text-to-Speech API
- **Data:** Local repository (`EmergencyRepository`) with structured
  models (`EmergencyModels`) — no backend

## Project structure

The Android project lives in the `Pratham-Chikitse-2.0-main/` folder.

```text
Pratham-Chikitse-2.0-main/app/src/main/java/com/example/pratham_chikitse/
├── MainActivity.kt
├── data/        # EmergencyModels, EmergencyRepository (emergency scenarios)
├── tts/         # TTSManager — text-to-speech wrapper
└── ui/          # EmergencyScreens, theme
```

## Running it

1. Open `Pratham-Chikitse-2.0-main/` in Android Studio.
2. Run on an emulator or device. No API keys or backend setup needed.

## Honest limitations

- Guidance content is static and written for general first aid; it has
  not been clinically reviewed.
- No hospital finder, GPS, or ambulance integration — those are future
  ideas, not built features.
- Only template tests are included so far.

## Background

Built during the MindMatrix VTU Internship Program
(Android App Development using Generative AI).

## Author

K L Nithin — [github.com/Vinsmoke473](https://github.com/Vinsmoke473)
