# Architecture: SAMANVAYA: Offline Accessibility Copilot

## Overview

Most assistive camera apps need the internet. They fail in rural clinics and basements, which is where a wrong medicine is most dangerous. Point a phone at an object and hear what it is, without an internet connection.

## Diagram

```mermaid
flowchart LR
  n0["Phone camera<br/><small>Android app</small>"]
  n1["Vision model<br/><small>Stub in this build</small>"]
  n2["Local search<br/><small>FAISS and MiniLM</small>"]
  n3["Answer rules<br/><small>Warning level, speech</small>"]
  n4["Dashboard<br/><small>Live WebSocket feed</small>"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| Backend | `backend/main.py` | Search, simulation and live feed |
| Dashboard | `dashboard/index.html` | Companion view |
| Android app | `android/app/` | Kotlin source |
| Knowledge base | `data/` | Medicines, hazards, navigation |
| Checks | `scripts/verify_offline_copilot.py` | Verification script |

## Data flow

1. The phone captures an image
2. A vision model names the object (simulated here)
3. The name is searched in the local knowledge base
4. Rules choose the warning level and wording
5. The phone speaks, and the dashboard shows the event

## Key design decisions

- Local knowledge files mean no upload of what the user sees
- A keyword search takes over if the vector model is missing
- Warning levels are rules, not model guesses

## Limitations and current status

**Status:** Demo mode - search is real, camera recognition is simulated

- The Android vision engine is a stub (StubVisionEngine): recognition is simulated
- Latency and confidence on the dashboard are simulated values
- Not medical advice and not reviewed by a clinician
- The stub vision engine never looks at the picture: it reads the words of the question, and answers 'Paracetamol 500mg (Dolo 650)' with 94% for anything it does not know. Never use it with real medicines
- Dolo 650 contains 650 mg, but the stub calls it 500 mg
- The 'network isolation' check only looks at two settings files; it does not prove that the app works offline
- Vector search always returns three results, even when nothing fits
