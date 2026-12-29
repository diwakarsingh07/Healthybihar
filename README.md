<p align="center">
  <img width="100%" alt="Healthy Bihar Banner" src="https://github.com/user-attachments/assets/e68f4de0-c47a-4de7-be0f-574cc89a6732" />
</p>

<h1 align="center">Healthy Bihar (Healthy Vihar) 🏥🇮🇳</h1>

<p align="center">
  <strong>An offline-first, multilingual AI healthcare & rural triage platform built especially for the villagers of Bihar.</strong>
</p>

<p align="center">
  <a href="https://starindustriestech.vercel.app/support.html">
    <img src="https://img.shields.io/badge/Sponsor-Support_This_Project-ff69b4?style=for-the-badge&logo=heart&logoColor=white" alt="Sponsor Button" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Web_%7C_PWA_%7C_Android_APK-059669?style=for-the-badge" alt="Platform" />
  <img src="https://img.shields.io/badge/Districts-38_Bihar_Districts-2563eb?style=for-the-badge" alt="38 Bihar Districts" />
  <img src="https://img.shields.io/badge/Security-Keys_Protected_%26_Private_Core-dc2626?style=for-the-badge" alt="Security Notice" />
</p>

---

> ### 🔒 Important Security Notice — Why the Original Source Code Is Hidden
>
> **I have intentionally kept the original, latest production source code private to keep my secret API keys, Firebase/Firestore credentials, Android signing keystores, and user-facing infrastructure completely safe.**
>
> Earlier during development, accidental exposure of configuration files taught a hard real-world lesson about credential security. Because Healthy Bihar integrates live AI inference APIs, Google Firebase Auth/Firestore, Android OAuth client configurations, and CI/CD release signing, **this public repository serves as a showcase/template snapshot only** — with sensitive keys, production builds, and live secret configs stripped or moved to encrypted private repositories and GitHub Actions Secrets (`ENV_FILE`, `GOOGLE_SERVICES_JSON`, `KEYSTORE_BASE64`).
>
> If you are a judge, mentor, or collaborator who needs a live demo or verified walkthrough, please reach out directly instead of expecting production keys in this repository.

---

## ❤️ Why I Made Healthy Bihar

I built **Healthy Bihar** after seeing the everyday reality of healthcare in rural Bihar — where getting even basic, reliable medical guidance can be painfully difficult:

1. **Distance & Delayed Care:** In many villages across districts like Arwal and beyond, the nearest doctor or Sadar Hospital can be far away. People often wait too long for serious symptoms (like snake bites, chest pain, high fever, or pregnancy complications) because they don't know how urgent the situation is.
2. **Language Barrier:** Almost every modern health app talks only in complex English. A villager who speaks **Hindi, Bhojpuri, or Magahi** cannot easily read or explain symptoms to an English-only app.
3. **Typing & Literacy Barrier:** Many rural citizens — especially elders — cannot comfortably type long descriptions on a tiny mobile keyboard. They need **voice** and **camera** options.
4. **Spotty 2G / 3G Internet:** Rural connectivity drops constantly. A health app that turns into a blank white screen offline is useless when someone actually needs a hospital phone number.
5. **Scattered Government Data:** Real hospital names and Civil Surgeon / PHC contact numbers exist across 38 different district NIC websites (`*.nic.in`), but they are buried in messy tables and pages no normal villager can navigate during an emergency.

**My goal is simple:** Put a fast, respectful, local-language health guide, verified Bihar hospital contact directory, emergency triage system, and direct doctor-connect bridge right inside a lightweight phone app — built from scratch as a student project to serve real people in Bihar.

---

## 📱 App Preview & Screenshots

### 🧠 Multilingual AI Triage Chat (with Camera, Gallery & Voice)
<p align="center">
  <img src="screenshots/01-ai-triage-chat.jpg" alt="Healthy Vihar AI Triage Chat" width="100%" />
  <br />
  <sub><em>Structured clinical assessment over a Bihar heritage backdrop — featuring Camera, Gallery upload, Voice input, Triage badge, and feedback controls.</em></sub>
</p>

### 🏥 Core Healthcare Modules
<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/03-resource-locator.png" alt="Resource Locator" width="100%" />
      <br />
      <b>Resource Locator (38 Districts)</b>
      <br />
      <sub><em>Live-scraped Bihar hospitals showing doctors, support staff, clickable <code>tel:</code> staff numbers, and Google Maps directions.</em></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/04-ambulance-directory.png" alt="Ambulance Directory" width="100%" />
      <br />
      <b>Ambulance Directory (24×7)</b>
      <br />
      <sub><em>District-filtered emergency transport including 108 Govt Ambulance, Sadar Hospital Van, and Quick Response contacts.</em></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/05-video-consult.png" alt="Free Video Consultation" width="100%" />
      <br />
      <b>Live Free Video Consult</b>
      <br />
      <sub><em>Direct waiting room to connect rural patients with verified doctors across Bihar via encrypted Jitsi video calls.</em></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/06-eprescription.png" alt="Ask a Doctor e-Prescription" width="100%" />
      <br />
      <b>Ask a Doctor (e-Prescription)</b>
      <br />
      <sub><em>Submit symptoms in Hindi/English and track verified digital prescriptions backed by an AI Safety Supervisor.</em></sub>
    </td>
  </tr>
</table>

### 🪪 Digital Health Identity & Navigation
<table>
  <tr>
    <td width="65%" align="center" valign="top">
      <img src="screenshots/02-health-profile-id.jpg" alt="My Health Profile and Digital Health ID" width="100%" />
      <br />
      <b>My Health Profile & Digital Health ID</b>
      <br />
      <sub><em>QR-enabled Health ID card, ABHA number, Vitals & BMI dashboard, AI Health Score, and one-tap Emergency Contacts.</em></sub>
    </td>
    <td width="35%" align="center" valign="top">
      <img src="screenshots/07-navigation-sidebar.png" alt="Healthy Vihar AI Navigation Sidebar" width="100%" />
      <br />
      <b>Full Navigation Sidebar</b>
      <br />
      <sub><em>Instant access to all modules plus Light/Dark mode toggle.</em></sub>
    </td>
  </tr>
</table>

---

## 🚀 Full Feature Breakdown (What the App Actually Does)

### 1. 🧠 Multilingual AI Health Triage (No Language Mixing)
- Understands and replies in **English, Hindi, Magahi, and Bhojpuri** — strictly matching both the user's **language/dialect** and **script** (Devanagari or Latin/Hinglish).
- Powered by Groq's ultra-fast inference engine (`openai/gpt-oss-120b`) for near-instant responses even on low-end devices.
- Structured, empathetic clinical guidance with clear sections:
  - **Clinical Assessment** (what symptoms may indicate — never a definitive diagnosis)
  - **Immediate Home Care** (safe steps to take right away)
  - **Medication Advisory** (general guidance with strict doctor-consultation warning)
  - **Recommended Next Steps** (which specialist or PHC/Sadar Hospital to visit)
- Automatically classifies every consultation into a color-coded badge:
  - 🔵 **`Triage Level: General`**
  - 🟠 **`Triage Level: Urgent`**
  - 🔴 **`Triage Level: Emergency`**

### 2. 📸 Photo & Camera Inspection (Vision AI)
- Dedicated **Take Photo (Camera)** (`capture="environment"`) and **Upload Photo (Gallery)** buttons built right into the AI chat bar.
- Powered by Groq's active multimodal vision model **`qwen/qwen3.8-27b`**.
- Uses a dedicated **`VISION_SYSTEM_PROMPT`** that adapts automatically to what the user uploads:
  - **Skin, Rash, Wound, Swelling, or Eye Photos:** Carefully describes visible signs (color, redness, swelling, pattern, bleeding/pus), lists possible causes, gives safe first-aid steps (and what *not* to do), and tells you when to visit a PHC/Sadar Hospital.
  - **Prescriptions, Medicine Strips & Lab Reports:** Reads clearly visible medicine names, strengths, dosage/timing, expiry dates, and lab values; flags unclear handwriting honestly instead of guessing.
  - **Non-Medical Photos:** Skips canned medical empathy and directly describes what is in the image, politely prompting the user for a symptom, prescription, or report photo instead.
- Base64 image payloads are displayed inside the chat bubble for the user but intentionally **omitted** from Firestore writes to protect database storage and keep queries fast.

### 3. 💡 Rotating Bihar & Health Facts Loader
- Instead of staring at boring bouncing dots while waiting for an AI reply or photo analysis, the app displays a rotating **Bihar & Health Facts** card every 3.5 seconds covering:
  - `108` free ambulance access in Bihar
  - ORS hydration for diarrhea & heatstroke (*loo*)
  - Snake-bite safety (no cutting or *jhad-phoonk* — rush for anti-venom)
  - Jan Aushadhi affordable generic medicines (50–90% cheaper)
  - Ayushman Bharat ₹5 lakh free cashless treatment
  - Nalanda's ancient Ayurveda heritage, PMSMA maternal check-ups, handwashing, fever/malaria testing, and anemia-fighting nutrition.

### 4. 🚨 Instant Client-Side Emergency Interceptor
- Before even waiting on a cloud AI call, the app scans input locally for critical emergency keywords in English & Hinglish (`heart attack`, `dil ka daura`, `bleeding heavily`, `unconscious`, `behosh`, `seizure`, `chest pain`, `seena dard`, `breathing problem`, `poison`, `paralysis`, `lakwa`).
- Immediately triggers a red **Emergency Alert** advising the user to **dial 108** immediately and opens the doctor-connect flow.

### 5. 🕷️ Python Omni-Scraper (All 38 Districts of Bihar)
- Custom Python scraping pipeline (`scraper/run_all.py`) built with `requests` and `BeautifulSoup` to gather real public health data across **all 38 districts of Bihar**:
  - **District NIC Hospital Directories** (`/public-utility-category/hospitals/`) — parses `li.public-utlty-catg` cards for real hospital/PHC names, addresses, and phone numbers.
  - **District NIC Health Department Tables** (`/departments/health/`) — uses regex extraction to pull verified Civil Surgeon, ACMO, MOIC, and health staff phone numbers & emails while filtering out non-staff scheme rows.
  - **Multi-Portal Connectors** for SHSB (`shs.bihar.gov.in`), eSanjeevani (`esanjeevani.mohfw.gov.in`), and AYUSH Bihar (`ayush.bihar.gov.in`).
- Latest verified dataset: **361 records** (**288 with valid phone numbers**, including **130 hospital/PHC facilities** + district health officials) bundled locally into the frontend for instant offline access.
- Every facility card displays **Doctors**, **Support Staff**, **Get Directions (Google Maps)**, and a clickable **`Staff Contact` (`tel:`)** link.

### 6. 🎙️ Voice Accessibility
- Integrated browser **Speech-to-Text (`SpeechRecognition`)** with start/stop toggle so users can speak symptoms instead of typing.
- **Text-to-Speech (`speechSynthesis`)** reads AI responses out loud for users who struggle with reading small text.

### 7. 📹 Telemedicine, E-Consultation & AI Prescription Safety Supervisor
- **Live Video Consultation:** Embedded Jitsi Meet rooms connecting waiting patients directly with doctors.
- **E-Consultation Workflow:** Patients submit a problem description, complete the consultation request, and receive structured digital prescriptions (`medicines`, `dosage`, `timing`, `duration`, `precautions`).
- **AI Prescription Safety Check (`validatePrescription`):** In the Doctor/Admin dashboard, Groq reviews prescribed medicines against the patient's problem to flag dangerous overdoses, lethal drug combinations, or mismatches before final approval.

### 8. 📶 Offline-First PWA & Android APK
- **Progressive Web App (`vite-plugin-pwa`):** Caches app assets with Workbox for fast repeat loads on weak 2G/3G networks.
- **Firestore Multi-Tab Offline Cache:** Uses `persistentLocalCache` + `persistentMultipleTabManager` so records stay readable across disconnects.
- **Capacitor 8 Android App:** Packaged into a signed Android APK with native Google Sign-In (`@capacitor-firebase/authentication`), camera, and microphone permissions.
- **Automated CI/CD:** GitHub Actions workflow builds & signs the APK entirely from encrypted GitHub Secrets (`ENV_FILE`, `GOOGLE_SERVICES_JSON`, `KEYSTORE_BASE64`, `KEY_ALIAS`, `KEY_PASSWORD`).

### 9. 🔐 Auth, Profile & Admin Dashboard
- **Multi-Step `AuthWizard`:** Phone OTP login (Firebase `RecaptchaVerifier` + `signInWithPhoneNumber`), Email/Password auth, and Web + Native Capacitor Google Sign-In.
- **Digital Health Profile:** ABHA ID, blood group, weight/BMI, vitals, and emergency contact management.
- **Standalone Doctor/Admin Portal (`/admin.html`):** Real-time triage queue, live telemed room acceptance, district staffing distribution charts (`Recharts`), and AI-supervised prescription builder.
- **Dark Mode & Responsive UI:** Clean Tailwind v4 interface with light/dark theme toggle and custom splash screen.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    U["Villager (Web / PWA / Android APK)"] --> UI["React + Vite + Tailwind UI"]
    UI --> INT["Client-Side Emergency Keyword Interceptor"]
    UI --> AI["Groq API (openai/gpt-oss-120b)"]
    UI --> VIS["Groq Vision (qwen/qwen3.8-27b)"]
    UI --> FB["Firebase Auth & Cloud Firestore (Offline Cache)"]
    UI --> JIT["Jitsi Meet Live Video Rooms"]
    UI --> DATA["Bundled Offline JSON (361 Bihar Records)"]
    PY["Python Omni-Scraper (38 Bihar NIC Portals)"] --> DATA
    ADM["Doctor / Admin Portal (/admin.html)"] --> FB
    ADM --> AI
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite 6, Tailwind CSS v4, Lucide Icons, Recharts, React Markdown |
| **AI & Vision** | Groq API (`openai/gpt-oss-120b` for fast text/triage/JSON, `qwen/qwen3.8-27b` for vision/photo analysis) |
| **Backend & Data** | Node.js, Express (`server.ts`), Cloud Firestore (with multi-tab offline persistence), Nodemailer |
| **Auth** | Firebase Authentication (Google Sign-In, Phone OTP, Email/Password), Capacitor Firebase Auth |
| **Mobile & Offline** | Capacitor 8 (Android APK), `vite-plugin-pwa` (Workbox Service Worker) |
| **Data Scraping** | Python 3, `requests`, `BeautifulSoup4` (all 38 Bihar NIC district portals) |
| **Telemedicine** | Jitsi Meet embedded rooms |
| **CI/CD & Security** | GitHub Actions, Encrypted GitHub Secrets, strict `.gitignore`, Firestore Security Rules |

---

## 🔐 How Keys & Secrets Are Protected

To prevent accidental leaks:
- All real API keys (`VITE_GROQ_API_KEY`, `VITE_FIREBASE_*`, `GOOGLE_SERVICES_JSON`, signing keystores) are **never committed to Git**.
- In this public snapshot, `firebase-applet-config.json` contains **only empty placeholder values (`""`)** so the file schema stays clear with zero credentials exposed.
- In the **private production repository**, `.gitignore` blocks `.env*`, `google-services.json`, `firebase-applet-config.json`, `*.keystore`, `keystore_base64.txt`, `dist/`, `scraper/venv/`, and `__pycache__/`.
- The Android CI/CD workflow reads credentials strictly from **GitHub Actions Secrets** (`ENV_FILE`, `GOOGLE_SERVICES_JSON`, `KEYSTORE_BASE64`, `KEY_ALIAS`, `KEY_PASSWORD`).
- Missing optional local config files are handled safely via Vite's `import.meta.glob` so cloud builds succeed without exposing credentials.

---

## 🔨 How I Built This (My Work vs. Initial Template)

GitHub displays *"Generated from `google-gemini/aistudio-repository-template`"* because the initial starter project was scaffolded in Google AI Studio. Here is the transparent breakdown of what was scaffolded vs. what I engineered and built myself:

### Scaffolded Starter (Google AI Studio Template)
- Basic Vite + React + TypeScript + Tailwind project structure (`index.html`, `tsconfig.json`, `vite.config.ts` boilerplate).
- Initial Firebase/Express starter wiring and early UI prototype layout.

### Built & Engineered by Me
- **38-District Bihar Python Omni-Scraper (`scraper/`):** Wrote and upgraded the Python scraping pipeline using `requests` & `BeautifulSoup4` to crawl `/public-utility-category/hospitals/` and `/departments/health/` across all 38 Bihar NIC district portals — adding regex phone/email extraction, deduplication, non-staff scheme row filtering, and facility-level doctor/staff count inference (**361 records, 288 with verified contact numbers**).
- **Groq AI & Multimodal Vision Engine (`src/groqClient.ts`):** Migrated away from the starter Gemini setup to Groq's active models (`openai/gpt-oss-120b` for fast multilingual text/triage and `qwen/qwen3.8-27b` for photo analysis), implemented SSE stream line buffering, added the dedicated **`VISION_SYSTEM_PROMPT`** (skin/wound, prescription/lab report, and non-medical photo handling), and built the `validatePrescription` safety supervisor.
- **Rural-First Safety & UX Architecture:** Implemented the client-side **Emergency Keyword Interceptor** (instant `108` alert without waiting on the cloud), **Camera + Gallery photo upload** wired end-to-end into triage, **rotating Bihar & Health Facts loader**, **browser Speech-to-Text / Text-to-Speech**, clickable `tel:` hospital staff contacts, and strict Hindi/Bhojpuri/Magahi/English no-language-mixing prompting.
- **Android APK, Offline PWA & CI/CD Security:** Packaged the web app with Capacitor 8 (`healthy.vihar`), configured offline-first PWA caching + Firestore multi-tab persistence, added `firestore.rules` protections, and built the GitHub Actions release-signing workflow reading strictly from encrypted GitHub Secrets (`ENV_FILE`, `GOOGLE_SERVICES_JSON`, `KEYSTORE_BASE64`, `KEY_ALIAS`, `KEY_PASSWORD`).

---

## 🗺️ Rural-First Roadmap (What's Coming Next)

- **Groq Whisper Voice Input (`whisper-large-v3-turbo`)** for accurate Hindi, Bhojpuri, and Magahi dictation inside the Android APK.
- **Big-Icon Symptom Picker** so non-readers can tap visual cards instead of reading text menus.
- **100% Offline First-Aid Guide** (snake bite, heatstroke/*loo*, diarrhea/ORS, burns, dog bite).
- **Jan Aushadhi & Ayushman Bharat Helper** for affordable generic medicine lookups and ₹5 lakh eligibility guidance.
- **Family Profiles on One Shared Phone** (child, adult, elderly, pregnant care modes).
- **Full Hindi / English UI Toggle** + **2G Low-Data Mode**.

---

## ⚠️ Medical Disclaimer

Healthy Bihar is an educational and preliminary triage assistance tool built to help rural citizens understand urgency and find nearby public healthcare facilities faster. **It is not a licensed medical professional and does not provide definitive diagnoses or replace a doctor.**  
In any severe emergency, **dial `108` immediately** or visit the nearest Primary Health Centre (PHC) or Sadar Hospital.

---

## 🔗 Links & Support

- **Live Prototype (AI Studio):** https://healthy-bihar.vercel.app/
- **Support This Project:** https://starindustriestech.vercel.app/support.html

<p align="center">
  Built with care for Bihar 🇮🇳 • <em>Because every villager deserves fast, understandable healthcare guidance.</em>
</p>
