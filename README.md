# Hi, I'm Adem Daghari 👋

I am a Full-Stack Engineer specializing in building robust, interactive web applications and scalable real-time systems. I work extensively with **TypeScript**, **Next.js**, **Node.js/Express**, **PostgreSQL**, and **WebRTC**. 

I focus on clean software architecture, performance optimization, and creating fluid, user-centric (UX) experiences using tools like **Three.js** and **GSAP**.

---

## 🏗️ Core Projects

### ⚡ [pg-local-sync](https://github.com/SonicTheHedghoge/pg-local-sync)
A lightweight local-first syncing engine for React that synchronizes client-side state (IndexedDB) with PostgreSQL via WebSockets.
- **Tech Stack**: TypeScript, React, Express, WebSockets, PostgreSQL (node-pg), IndexedDB.
- **Key Architectures**:
  - Developed optimistic UI updates on IndexedDB, storing offline actions in a local queue database.
  - Built an Express WebSocket gateway executing database updates inside a single PostgreSQL transaction.
  - Implemented version-check conflict resolution (optimistic concurrency control) reverting outdated client mutations with server records.

### 🎥 [Clipiha](https://github.com/SonicTheHedghoge/clipiha)
An automated full-stack AI video repurposing platform that extracts micro-clips from long-form video content.
- **Tech Stack**: Next.js 15, Tailwind CSS, Node.js, BullMQ, Redis, FFmpeg, MongoDB, OpenAI Whisper.
- **Key Architectures**:
  - Implemented a distributed queue pattern with **BullMQ** and **Redis** to run multi-threaded FFmpeg clipping workers asynchronously.
  - Developed active speaker detection and cropping to reframe 16:9 videos into 9:16 portrait files.
  - Integrated Whisper API for millisecond-level subtitle synchronization and custom caption styling.

### 🤟 [SignBridge](https://github.com/SonicTheHedghoge/signbridge)
A client-side translation application converting spoken voice inputs to American Sign Language (ASL) in real time.
- **Tech Stack**: Three.js, GSAP, HTML5 SpeechRecognition API, Vanilla CSS.
- **Key Architectures**:
  - Rigged a 3D avatar procedurally using WebGL primitives to eliminate heavy model asset loading overhead.
  - Created smooth joint interpolation pipelines using GreenSock (GSAP) to mimic natural hand kinematics.
  - Features real-time voice-to-text processing, adjustable playback speed, hand scaling, and face sync expressions.

### 📄 [CV-TN](https://github.com/SonicTheHedghoge/cv-tnn)
An AI-powered career assistant and custom resume builder with an integrated billing and back-office admin system.
- **Tech Stack**: React, Vite, Node.js, Express, Supabase (PostgreSQL), OpenRouter (Gemini & Claude).
- **Key Architectures**:
  - Designed row-level secured database schemas in **PostgreSQL** tracking resumes, letters, and sessions.
  - Built an interactive AI Mock Interview simulator that guides users through mock questions and grades answers.
  - Created a custom admin payment verification dashboard to support manual wire transfers in regional markets.

### 💬 [Chitchatterr](https://github.com/SonicTheHedghoge/chitchatterr)
An ephemeral, peer-to-peer chat application providing secure, end-to-end encrypted messaging and call streams.
- **Tech Stack**: React, TypeScript, Vite, Material UI (MUI), WebRTC, Trystero.
- **Key Architectures**:
  - Built direct peer-to-peer data channels using WebRTC, bypassing API servers for messaging and calls.
  - Developed end-to-end encrypted file transfer capabilities, streaming sliced file buffers directly into the receiver's memory.
  - Designed an embeddable Web Component SDK to allow instant chat integrations via a simple `<chat-room>` tag.

---

## 🛠️ Technology Stack

- **Languages**: TypeScript, JavaScript (ES6+), SQL, HTML5/CSS3, C.
- **Frontend**: React, Next.js (App Router), Redux, Tailwind CSS, Three.js, GSAP.
- **Backend & Database**: Node.js, Express, PostgreSQL, MongoDB, Redis, WebRTC.
- **Tools & Infra**: Git, Vite, Turborepo, FFmpeg, Vercel, Supabase.

---

## 🌍 Languages

- **Arabic**: Native
- **English**: Fluent (B2-C1)
- **French**: Fluent
- **Spanish**: Conversational (B2)

---

## 📫 Connect with me

- **LinkedIn**: [linkedin.com](https://linkedin.com)
- **GitHub**: [github.com/SonicTheHedghoge](https://github.com/SonicTheHedghoge)
- **Email**: [Daghariadem09@gmail.com](mailto:Daghariadem09@gmail.com)
