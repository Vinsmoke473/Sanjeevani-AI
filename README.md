# Sanjeevani AI – AI Powered First Aid Emergency Guide

## Introduction & Objectives
**Sanjeevani AI** is an offline-capable Android application built with Kotlin, Firebase, and Google Gemini API to provide rapid, medically guided first-aid for rural and low-connectivity communities. It targets critical scenarios—such as snake bites, burns, choking, and heart attacks—during the vital first few minutes of an emergency. 

## Key Features
* **Emergency Categories & UI:** Large, high-visibility tiles on a red-and-white theme allow quick selection of conditions like fractures, bleeding, or electric shocks.
* **Step-by-Step Guidance:** Offers symptom breakdowns, dos and don'ts, and safety precautions.
* **Text-to-Speech (TTS) Audio Mode:** Reads instructions aloud so users can keep their hands and focus on the patient.
* **Offline Functionality:** Stores essential guides, images, and illustrations locally.
* **Hospital Finder:** Simulated local directory providing nearby facility names, contact numbers, and distances.
* **Gemini AI Integration:** Simplifies complex medical jargon (e.g., translating *"Immobilize the affected limb"* to *"Do not move the injured body part"*).

## Tech Stack & Architecture
* **Language & IDE:** Kotlin, Android Studio (XML Layouts, RecyclerView, ViewPager2)
* **Backend:** Firebase Authentication & Firestore
* **AI & Voice:** Google Gemini API, Android Text-to-Speech API
* **Version Control:** GitHub

### Project Structure
```text
Sanjeevani-AI/
 ├── app/src/{java, res/drawable, res/layout, AndroidManifest.xml, google-services.json}
 ├── gradle/
 ├── build.gradle.kts
 ├── settings.gradle.kts
 └── README.md
```

## Setup Instructions
1. **Firebase:** Create a project, enable Email/Password auth and Firestore, and place your `google-services.json` inside `app/`.
2. **Gemini API:** Insert your key into the configuration file:
   ```kotlin
   GeminiService("YOUR_GEMINI_API_KEY_HERE")
   ```

## Impact & Roadmap
* **Target Audience:** Villages, schools, local clinics, parents, and community health workers.
* **Future Goals:** Real GPS integration, live ambulance tracking, video tutorials, multilingual support, and SOS cloud sync.

## Developed For
MindMatrix VTU Internship Program  
*Android App Development using GenAI*

## Author
**K L Nithin**
