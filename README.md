# SiteSaathi - Offline AI Inspection Assistant for Site Engineers

> **Point, speak, done.** Turn on-site photos and voice notes into structured inspection reports, fully on the phone, even with no network.

**Team:** Mission: Im-Prompt-u · **Track:** Productivity · **iQOO Builders Cup - India Edition**

---

## 1. The problem

Site engineers, inspectors and supervisors across India (construction, utilities, facility maintenance) document their work as:
- paper notes and measurement books,
- WhatsApp photos with no context,
- voice memos in mixed Hindi / Telugu / English.

Every evening they **retype all of it** into Daily Progress Reports (DPRs) and snag lists. On site:
- **connectivity is weak or absent**, so cloud AI tools fail;
- **speech is code-mixed** ("3rd floor slab mein 2mm crack, contractor ko bolo");
- **photos lose context**: which floor, what defect, who owns the fix, by when.

The result: hours lost to paperwork, missed defects, and no reliable record when disputes over quality or payments come up.

## 2. Who it's for

**Primary user: Ravi, 27, site engineer on a mid-rise residential project**
- Walks the site for 6+ hours a day, phone in one hand
- Reports to a project manager and coordinates 4-6 subcontractors
- Spends his evenings compiling the DPR from photos and memory

**Also:** quality inspectors, electricity linemen, insurance surveyors, facility auditors.

## 3. The solution

SiteSaathi turns the phone into a **hands-free, fully offline inspection assistant**.

| Phone capability | What SiteSaathi does with it |
|---|---|
| **Camera** | Whiteboard/document capture with perspective correction; defect photos; on-device OCR of drawings, measurement books and site boards |
| **Microphone** | On-device speech recognition for code-mixed Indian speech |
| **GPS / barometer\*** | Auto-tags location and floor level on every entry |
| **Accelerometer / gyroscope** | Detects a steady frame for auto-capture; less blur, one-handed use |
| **On-device LLM (NPU)** | Fuses photo + OCR + transcript into a structured record and writes the report |
| **Local storage + share sheet** | PDF reports and WhatsApp-ready summaries; sync only when the user chooses |

\*where the device supports it

### Example flow
1. Engineer points the camera at a cracked slab and says: *"3rd floor slab mein 2mm crack, contractor ko bolo, kal tak fix."*
2. SiteSaathi captures the photo, transcribes the speech, and tags GPS, floor and time.
3. The on-device LLM produces:
   ```json
   {
     "issue": "Crack in slab, approx. 2 mm",
     "location": "Block A, Floor 3",
     "severity": "Medium",
     "owner": "Civil contractor",
     "due": "Tomorrow",
     "evidence": ["IMG_0412.jpg", "voice_0412.m4a"]
   }
   ```
4. At the end of the day: **one tap -> DPR + snag list PDF**, plus a short WhatsApp summary for the project manager.

## 4. Architecture (on-device first)

```mermaid
flowchart LR
    A[Camera] --> B[Doc scan + perspective fix]
    B --> C[On-device OCR]
    D[Microphone] --> E[On-device ASR<br/>code-mixed Indic]
    F[GPS / Barometer / IMU] --> G[Context tagger<br/>location, floor, time]
    C --> H[Quantised on-device LLM<br/>NPU / GPU]
    E --> H
    G --> H
    H --> I[(Local encrypted DB)]
    I --> J[DPR / Snag list PDF]
    I --> K[WhatsApp summary]
    I -. optional, user-triggered .-> L[Cloud sync]
```

### Planned stack
| Layer | Candidate choice |
|---|---|
| App | Android (Kotlin, Jetpack Compose) |
| Document capture | Google ML Kit Document Scanner |
| OCR | ML Kit Text Recognition v2 (Latin + Devanagari) |
| Speech-to-text | Whisper-class model (tiny/small, quantised) or Indic fine-tunes, via whisper.cpp |
| LLM | 1-3B instruction model, 4-bit quantised, via llama.cpp or MediaPipe LLM Inference |
| Storage | Room / SQLite, encrypted on device |
| Output | Android PDF API + share intents |

Final model choices will be made by benchmarking on the device (accuracy vs. latency vs. memory).

## 5. Built for the phone, not just running on it

- **Event-driven AI:** models load only when the user captures something; no always-on inference.
- **Right-sized models:** small quantised models, running on the NPU/GPU where possible.
- **Profiled on the device:** we track latency, battery drain, temperature and memory per capture, so the app stays usable through a full working day on site.
- **Private by default:** no data leaves the phone unless the user shares or syncs it.

## 6. Impact

- **Time:** end-of-day reporting goes from hours to minutes.
- **Quality:** fewer missed defects; every issue has an owner and a due date.
- **Accountability:** geo-tagged, timestamped evidence for client sign-offs and payment disputes.
- **Reach:** the same capture -> structure -> report pipeline works for utilities, insurance surveys and facility audits.

## 7. Business model

- **Free:** individual engineers, with a limited number of reports per month
- **Team plan:** per-seat subscription for contractors and inspection firms (shared projects, dashboards, templates)
- **Enterprise:** custom report formats and integration with existing project-management tools

## 8. Roadmap

| Phase | Goal |
|---|---|
| **Round 1 (idea)** | Problem, users, architecture |
| **Round 2 (prototype, Dec 16-20)** | Android app: capture -> on-device ASR + OCR -> LLM -> structured record -> PDF |
| **Finale (iQOO 16)** | Optimise for the iQOO 16 NPU, multilingual voice, full DPR generation, live demo on site-style scenarios |

## 9. Team

**Mission: Im-Prompt-u**
- Sai Teja Boini - Team Lead
- Pranathi

---
*Work is original and built for the iQOO Builders Cup - India Edition.*
