# 🌾 Raithu Mitra (రైతు మిత్ర) — Voice-First Assistant for Small Farmers

**Hackathon Theme:** Livelihoods and Small Business  
**Target Users:** Small & marginal farmers in Andhra Pradesh (ages 25–65) with low English/typing literacy who speak regional Telugu (Coastal Andhra, Rayalaseema, Telangana border) mixed with everyday English words (*price, mandi, rain, pesticide*).

---

## ✨ Key Features Built in This Prototype

1. **Zero-Typing, Voice-First Interface:** High-contrast green & white UI with giant touch targets and oversized Telugu + English text.
2. **First-Open Language Detection:** Speaks *"Namaskaram, ikkada matladandi"*, detects Telugu (`te-IN`), Hindi (`hi-IN`), or Tamil (`ta-IN`), and confirms with a large visual checkmark.
3. **Interactive Explainer Video Guide:** 3-part animated walkthrough with subtitles, play/pause/replay controls, and voice triggers (*"malli chupinchu"*, *"help"*).
4. **End-to-End Voice Flow (3 Core Intents):**
   - **Crop Price (`పంట ధర`):** Understands *"Ee roju pathi dhara entha?"* or *"Mirchi price"* and replies using local mandi JSON data (*"Guntur mandi lo pathi kwintal ku 7,200 rupayalu"*). Asks *"Em panta?"* if the crop is omitted.
   - **Weather Forecast (`వాతావరణం`):** Understands *"Repu vaana paduthunda?"* and advises on spraying/harvesting.
   - **Pest Advice (`పురుగు మందు`):** Understands *"Pathi lo purugu pattindi"* and gives actionable treatment advice.
5. **Graceful Error Handling & Tactile Fallback:**
   - Repeats prompt up to 2 times on background noise (*"Naaku sariga vinipinchaledu, malli cheppandi"*).
   - Automatically surfaces **3 large icon buttons** (Crop Price, Weather, Pest Advice) after 2 failures or on devices without a microphone.
6. **Live Accuracy & Telemetry Log:** Displays every recognized utterance, detected language, matched intent, and response for evaluation.

---

## 🚀 How to Run Locally (No API Keys Required)

This prototype uses the native **Web Speech API** (`SpeechRecognition` & `speechSynthesis`) and local mock JSON data (`src/data/mockAgroData.json`), so it runs immediately with **zero secret keys**.

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm run dev
```

Open the local URL (usually `http://localhost:5173`) in **Google Chrome** or **Microsoft Edge** and allow microphone access.

---

## 🐳 Docker Support (Optional)

```bash
docker build -t raithu-mitra .
docker run -p 5173:5173 raithu-mitra
```
