## Hi, I'm Jainder 👋

**I build products people want, then I make people want them.** Third-year Computer Science student at John Abbott College (Montréal), and a 2x hackathon winner: **📣 Build in Public winner at HackAI Toronto @ Stan** and **🥇 1st place at HackDécouverte II**.

I'm an engineer with a marketer's brain. I care about who the product is for, how it feels the first time you open it, and the story that gets someone to try it. I ship working apps across web, desktop, iOS and Android, build with AI agents every day, and film and edit my own content.

---

### 📣 Build in Public Winner: HackAI Toronto @ Stan (Dec 2026)

<img src="assets/hackai-toronto-team.jpg" alt="Jainder, Nathan Kim and Aaron Chin with a HackAI Toronto judge, holding the $5k CAD Build in Public Winner cheque" width="380" align="right">

We documented the whole weekend, six-hour road trip included, and won **$5k CAD** against teams with 300k+ combined followers.

- 🤝 **Strangers into teammates:** I met Nathan Kim and Aaron Chin the week of the hackathon
- 📈 **People followed along:** one build-in-public post about HackAI reached 36,000 people

<br clear="right"/>

---

### 🏆 1st Place: HackDécouverte II (HackConcordia, Nov 2026)

<img src="assets/hackdecouverte-scream.jpg" alt="Jainder screaming as Hey Jenna is announced 1st place at HackDécouverte II" width="380" align="right">

**[Hey Jenna](https://github.com/JainderBal/heyJenna)**: *big ideas for every little space.*
Students moving closer to campus get an empty apartment and a tight budget. Upload a **floor plan** and a **moodboard**, and Hey Jenna furnishes every room in 3D with **real IKEA furniture** that matches your style and fits your budget.

- 📐 **Floor plan → 3D room:** Claude reads real plans (mixed units, bilingual labels, open walls); our code converts dimensions and repairs missing walls
- 🎨 **Moodboard → style:** colour palette (60/30/10) plus style profile
- 🛋️ **Real products:** IKEA search filtered by size, colour, material and per-room budget
- 🧩 **Layout engine:** Python service tests arrangements against interior-design rules (clear paths, focal points, balance)
- 🖱️ **Live 3D editing** in three.js, photoreal renders from a Blender worker

`React` `Electron` `NestJS` `PostgreSQL` `Prisma` `Python` `Blender` `three.js` `Claude`

Built in one day with Christopher Cardoza and Fanuel Wara, out of 63 projects · [Devpost](https://devpost.com/software/hey-jenna)

<br clear="right"/>

---

### 📣 Beyond the code: product, brand & content

- **Brand first, features second.** Hey Jenna had a name, a voice and a landing page (*"Every room starts as a feeling."*) before the judges saw a line of code. Our takeaway from the win: a clear brand identity makes everything else easier to build *and* to sell.
- **Start from a real customer.** We built Hey Jenna for one specific person: an incoming Concordia student trading a long commute for a small, empty apartment on a student budget.
- **Growth, automated.** I built an outreach tool for my college's internship program that finds Montréal tech companies and open roles, enriches contacts, and tracks every conversation so nobody gets double-contacted or dropped.
- **I make the content too.** I film on my own camera, colour-grade and cut short-form video, and write the hooks and captions. My hackathon win is currently being edited into a LinkedIn video.
- **Pitching is part of building.** I'll test an idea on mentors, strangers and other teams before writing the code, then present the demo myself.

---

### 🚀 Other things I've shipped

| Project | What it does | Interesting part |
|---|---|---|
| **[reality-cam](https://github.com/JainderBal/reality-cam)** | An AI camera crew for unscripted shows: the camera follows whoever is talking, labels each conversation live, cuts the clips and links them into storylines | Drives a DJI Osmo Pocket 3 over USB with custom control code (it has no SDK); on-device face and speech models; Claude only for judgement calls. Swift, FastAPI, Postgres, MCP |
| **[Posture Coach](https://github.com/JainderBal/Posture)** | Desktop app that watches your posture through the webcam and nudges you only when you slouch | On-device pose + face tracking (MediaPipe, WASM), personal calibration, zero network calls. Downloadable installer |
| **[Secure AI Assistant](https://github.com/JainderBal/secure-ai-assistant)** | Local AI assistant for a security class, with a vulnerable mode and attack scripts to show each defense working and failing | Network segmentation in Docker: only the TLS proxy is published, while the API and the local models (Ollama, Chroma) sit on internal networks with no internet access. Plus role-based RAG, input/output guardrails and a tamper-evident audit log |
| **[multiagent](https://github.com/JainderBal/multiagent)** | Runs several Claude Code agents in parallel on one repo | Prevents merge conflicts *before* agents start by generating and freezing a shared interface layer |

---

### 🤝 At a hackathon, I'm the one who…

- Turns the idea into a **working demo** end to end: front end, API, data and the weird integration nobody else wants
- Owns the **story**: the name, the pitch, the demo video and the Devpost write-up
- Plans before typing: the problem, the user and the demo first, then the build
- Ships cross-platform when needed: **web, desktop (Electron), iOS (Swift), Android (Kotlin)**
- Uses **AI agents** as a force multiplier, and builds tools for them (see *multiagent*)

---

### 💻 Tech

**Languages:** TypeScript · JavaScript · Python · C# · Swift · Kotlin · SQL · HTML/CSS
**Frameworks & tools:** React · NestJS · Node.js · Electron · three.js · .NET / EF Core · UIKit · Prisma · PostgreSQL · Docker · Blender · Git

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/python-%233776AB.svg?style=for-the-badge&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white&style=for-the-badge)
![Swift](https://img.shields.io/badge/swift-F54A2A?style=for-the-badge&logo=swift&logoColor=white)
![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-191970?style=for-the-badge&logo=Electron&logoColor=white)
![Three.js](https://img.shields.io/badge/threejs-black?style=for-the-badge&logo=three.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Blender](https://img.shields.io/badge/blender-%23F5792A.svg?style=for-the-badge&logo=blender&logoColor=white)

---

### 🌱 Learning right now
Game programming in JavaScript 👾 · building with AI agents 🤖 · Android with Kotlin 📱
