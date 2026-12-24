# Demo script: SAMANVAYA: Offline Accessibility Copilot

Video: [watch the video](https://sreechakra180.github.io/project-videos/samanvaya-iqoo-hackathon-demo/) (3:30, 1080p)

| Time | On screen | Narration |
|---|---|---|
| 0:00 | It says paracetamol. It never looked | This prototype should tell a blind person what the camera sees. Today it ignores the picture, and still reports ninety four percent confidence. |
| 0:09 | The problem, on the live dashboard | Many camera helpers for blind people need the internet. They fail in a basement, or in a village clinic. |
| 0:16 | The problem, on the live dashboard | Samanvaya should work offline. This dashboard shows what the phone reports. I trigger a simulated medicine scan. |
| 0:25 | The problem, on the live dashboard | A danger sign gives a stronger warning, and an obstacle gives a direction. |
| 0:30 | The part that is real | The search in the local files is real. I ask about paracetamol, and the right entries come back. |
| 0:37 | What it can do | These are the main features. Local knowledge base for medicines and hazards. Offline search with a keyword fallback. Spoken answer with a warning level. |
| 0:48 | What it can do | Also: live companion dashboard over WebSocket. Android app source. |
| 0:55 | Architecture | The plan: the phone takes a picture, and a model names the object. |
| 1:00 | Architecture | A local search finds what is known about it, and rules set the warning level. |
| 1:04 | Architecture | The dashboard shows each event to a helper. |
| 1:08 | One run, step by step | Here is one run, step by step. The phone captures an image. A vision model names the object. The name is searched in the local knowledge base. |
| 1:19 | One run, step by step | Then: rules choose the warning level and wording. The phone speaks, and the dashboard shows the event. |
| 1:27 | How the code is organised | The code has 5 main parts: backend, dashboard, android app, knowledge base and checks. |
| 1:34 | How the code is organised | The best place to start reading is the first one. Its job: search, simulation and live feed. |
| 1:41 | Search without internet | The search compares meaning, if the libraries are there. If not, it counts matching words. |
| 1:48 | Search without internet | So the server starts on any laptop. |
| 1:52 | The project's own check | I run the project's own check. Twenty one entries are found, and each search takes under one millisecond. |
| 1:59 | The project's own check | But this line promises too much. The script only reads two settings files. It never tests the app without a network. |
| 2:08 | The camera is not real yet | Now the most important file. This vision engine never looks at the picture. It only reads the words of the question. |
| 2:17 | The camera is not real yet | And if it does not know the words, it says paracetamol, with ninety four percent confidence. |
| 2:23 | Design choices | Why is it built this way? Local knowledge files mean no upload of what the user sees. |
| 2:30 | Design choices | Another choice: a keyword search takes over if the vector model is missing. |
| 2:35 | Design choices | And one more: warning levels are rules, not model guesses. |
| 2:40 | Size and tools | It is built with Kotlin, Android, FastAPI, WebSocket and FAISS. |
| 2:46 | Size and tools | In total, it has about 4,155 lines of code in 36 files. There are no automated tests yet. |
| 2:55 | What a reviewer should know | For a person who cannot see the box, that answer could be dangerous. It must say: I do not know. |
| 3:03 | What a reviewer should know | The delays and the confidence on the dashboard are typed in as well. |
| 3:07 | What a reviewer should know | The medicine texts need a check by a pharmacist. |
| 3:11 | Run it yourself | To run it yourself, there are three commands. You find them in the README. |
| 3:17 | Run it yourself | Its status today: demo mode, search is real, camera recognition is simulated. |
| 3:23 | Closing card | Next: one real, small vision model, and an honest answer when it is not sure. |

<!-- detailed-video:end -->
