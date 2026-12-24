<p align="center"><a href="https://taleem-ai.vercel.app"><img src="assets/readme/hero.svg" width="100%" alt="Taleem AI: learn smarter, speak freely, in Urdu or English"/></a></p>

<p align="center">
  <a href="https://taleem-ai.vercel.app"><img src="assets/readme/b-demo.svg" width="23%" alt="Live demo"/></a>
</p>

<p align="center"><a href="https://taleem-ai.vercel.app"><img src="assets/readme/stats.svg" width="100%" alt="2 languages, 6 games, 15 AI flows, voice first"/></a></p>

<br/>

<h3><a href="#readme"><img src="assets/readme/s-overview.svg" width="100%" alt="Overview"/></a></h3>

Taleem AI is a study platform for Pakistani students. They can ask a question out loud in Urdu or English, upload their own material and turn it into notes, quizzes and flashcards. Answers are grounded in the uploaded documents.

<p align="center">
  <img src="resources/1%20(1).png" width="49%" alt="Landing page"/>
  <img src="resources/1%20(2).png" width="49%" alt="Dashboard"/>
</p>


<br/>

<h3><a href="#readme"><img src="assets/readme/s-features.svg" width="100%" alt="Features"/></a></h3>

| Feature | What it does |
|---|---|
| **AI tutor** | Text or voice chat that answers from your documents |
| **Study suite** | Notes, concept maps, quizzes, flashcards and slides from one upload |
| **Past papers** | Finds repeated questions and topic weightage |
| **YouTube summarizer** | Turns a lecture link into structured notes |
| **Progress** | XP, levels, streaks, badges and daily challenges |
| **Parent view** | A separate dashboard for parents |

<p align="center">
  <img src="resources/1%20(4).png" width="49%" alt="Voice interface"/>
  <img src="resources/1%20(6).png" width="49%" alt="Document-grounded tutor"/>
</p>

<p align="center">
  <img src="resources/1%20(8).png" width="49%" alt="Notes generator"/>
  <img src="resources/1%20(9).png" width="49%" alt="Quiz with scoring"/>
</p>


<br/>

<h3><a href="#readme"><img src="assets/readme/s-games.svg" width="100%" alt="Games"/></a></h3>

| Game | Trains |
|---|---|
| **Map Master** | Geography of Pakistan |
| **Subject Sprint** | Quick recall across subjects |
| **Vocabulary Voyage** | Words in context |
| **Timeline Tangle** | Order of historical events |
| **Urdu Haroof Hero** | Urdu letters |
| **Science Detective** | Scientific reasoning |

<p align="center">
  <img src="resources/1%20(21).png" width="32%" alt="Map Master"/>
  <img src="resources/1%20(22).png" width="32%" alt="Subject Sprint"/>
  <img src="resources/1%20(23).png" width="32%" alt="Vocabulary Voyage"/>
</p>

<p align="center">
  <img src="resources/1%20(24).png" width="32%" alt="Timeline Tangle"/>
  <img src="resources/1%20(25).png" width="32%" alt="Urdu Haroof Hero"/>
  <img src="resources/1%20(26).png" width="32%" alt="Science Detective"/>
</p>


<br/>

<h3><a href="#readme"><img src="assets/readme/s-flow.svg" width="100%" alt="RAG pipeline"/></a></h3>

<p align="center"><a href="#readme"><img src="assets/readme/flow.svg" width="100%" alt="Index: upload, chunk, embed, store. Ask: question, Whisper, retrieve, Llama 3.3, answer"/></a></p>

The tutor uses retrieval-augmented generation (RAG). Each document is split into 300-word chunks with a 50-word overlap and embedded with `nomic-embed-text-v1.5`. A question is matched against those chunks by cosine similarity, and the best passages go to the model as context.

Groq runs Whisper large v3 for speech and Llama 3.3 70B for text. Genkit with Gemini covers the Google AI flows. The code for all of this lives in `src/server/ai`.

<br/>

<h3><a href="#readme"><img src="assets/readme/s-stack.svg" width="100%" alt="Tech stack"/></a></h3>

<p align="center"><a href="#readme"><img src="assets/readme/stack.svg" width="100%" alt="Next.js 15, TypeScript, React, Tailwind, Firebase, Groq, Gemini, Vercel"/></a></p>

<br/>

<h3><a href="#readme"><img src="assets/readme/s-start.svg" width="100%" alt="Quick start"/></a></h3>

```bash
git clone https://github.com/codewithsalty/Taleem-AI.git
cd Taleem-AI
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000. Only `GROQ_API_KEY` is required for the AI features. `.env.example` explains the optional Firebase and Gemini keys.

<br/>

<h3><a href="#readme"><img src="assets/readme/s-gallery.svg" width="100%" alt="Gallery"/></a></h3>

<details>
<summary><b>Dashboard, tutor and generators</b></summary>
<br/>

<p align="center">
  <img src="resources/1%20(3).png" width="49%" alt="Platform interface"/>
  <img src="resources/1%20(5).png" width="49%" alt="Voice session"/>
</p>

<p align="center">
  <img src="resources/1%20(7).png" width="49%" alt="Tutor in dark mode"/>
  <img src="resources/1%20(10).png" width="49%" alt="Flashcards"/>
</p>

<p align="center">
  <img src="resources/1%20(11).png" width="49%" alt="Levels and achievements"/>
  <img src="resources/1%20(12).png" width="49%" alt="Progress view"/>
</p>

<p align="center">
  <img src="resources/1%20(13).png" width="49%" alt="Learning dashboard"/>
  <img src="resources/1%20(14).png" width="49%" alt="Subject breakdown"/>
</p>

<p align="center">
  <img src="resources/1%20(15).png" width="49%" alt="YouTube summarizer"/>
  <img src="resources/1%20(16).png" width="49%" alt="Video summary"/>
</p>

<p align="center">
  <img src="resources/1%20(17).png" width="49%" alt="Notes input"/>
  <img src="resources/1%20(18).png" width="49%" alt="Generated notes"/>
</p>

<p align="center">
  <img src="resources/1%20(19).png" width="49%" alt="Text tutor"/>
  <img src="resources/1%20(20).png" width="49%" alt="Voice tutor"/>
</p>


</details>


<br/>

<p align="center"><a href="https://github.com/codewithsalty"><img src="assets/readme/footer.svg" width="100%" alt="Built by Salman Khan"/></a></p>

<p align="center">
  <a href="https://github.com/codewithsalty">GitHub</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/s4lmankhan">LinkedIn</a> &nbsp;·&nbsp; <a href="https://salman-khan.dev">Portfolio</a> &nbsp;·&nbsp; <a href="mailto:codewithsalty@gmail.com">Email</a>
</p>
