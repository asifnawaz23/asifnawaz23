<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Muhammad Asif Nawaz, software engineer in Karachi. Applied AI engineer, full-stack developer and real-time systems builder. AI/ML intern at SafeX, Front-End AI intern at FlyRank, BS Software Engineering at SSUET. Open to opportunities." />
</p>

<p align="center">
  <a href="https://portfolio-r7ng.vercel.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-5EE7FF?style=for-the-badge&logo=vercel&logoColor=070A14" /></a>
  <a href="https://www.linkedin.com/in/muhammad-asif-nawaz-"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-9B8CFF?style=for-the-badge&logo=linkedin&logoColor=070A14" /></a>
  <a href="mailto:masifnawaz815@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-5CF2B0?style=for-the-badge&logo=gmail&logoColor=070A14" /></a>
</p>

<p align="center">
  <a href="#-featured-work"><b>Work</b></a> &nbsp;·&nbsp;
  <a href="#-experience"><b>Experience</b></a> &nbsp;·&nbsp;
  <a href="#-journey"><b>Journey</b></a> &nbsp;·&nbsp;
  <a href="#-toolkit"><b>Toolkit</b></a> &nbsp;·&nbsp;
  <a href="#-activity"><b>Activity</b></a> &nbsp;·&nbsp;
  <a href="#-say-hello"><b>Contact</b></a>
</p>

---

### 👋 Hi, I'm Asif

I'm a Software Engineering student at **SSUET** who ships whole products: React and Next.js interfaces, Node and Python services, SQL data layers, and AI features that **show how they reached a result**. Recently that meant scam detection, NLP feedback analytics, live fleet tracking, streaming LLM chat, and a NASA Space Apps crop-planning tool.

<table>
  <tr>
    <td width="25%" align="center"><b>4</b><br/><sub>live deployments</sub></td>
    <td width="25%" align="center"><b>100+</b><br/><sub>automated tests across my AI projects</sub></td>
    <td width="25%" align="center"><b>2</b><br/><sub>AI engineering internships</sub></td>
    <td width="25%" align="center"><b>1</b><br/><sub>NASA Space Apps team build</sub></td>
  </tr>
</table>

## ✦ Featured work

<p align="center">
  <a href="https://github.com/asifnawaz23/ScamShield-AI"><img src="./assets/card-scamshield.svg" width="49%" alt="ScamShield AI: evidence-first scam and phishing analysis. Live, 89 automated tests." /></a>
  <a href="https://github.com/asifnawaz23/nasa_agroshift_AI"><img src="./assets/card-agroshift.svg" width="49%" alt="AgroShift AI: crop-rotation planning from NASA climate data. NASA Space Apps 2026, live." /></a>
</p>
<p align="center">
  <a href="https://github.com/asifnawaz23/safex-ai-ml-internship/tree/main/WEEK%203/DentalSense-AI"><img src="./assets/card-dentalsense.svg" width="49%" alt="DentalSense AI: clinic feedback intelligence with local DistilBERT inference." /></a>
  <a href="https://github.com/asifnawaz23/decodelabs-fullstack/tree/main/week%203%20proj"><img src="./assets/card-fleetpulse.svg" width="49%" alt="FleetPulse: live fleet tracking with Socket.IO and MapLibre." /></a>
</p>
<p align="center">
  <a href="https://github.com/asifnawaz23/Stream-ai-ChatBot"><img src="./assets/card-streamai.svg" width="49%" alt="STREAMAI: real-time streaming chat across multiple AI models. Live." /></a>
  <a href="https://github.com/asifnawaz23/PrimeApp"><img src="./assets/card-primeapp.svg" width="49%" alt="Prime App: Next.js platform with a WebGL hero and JWT-protected admin CMS. Live on Vercel." /></a>
</p>

<details>
<summary><b>01 · ScamShield AI</b> &nbsp;·&nbsp; <a href="https://myscamshield-ai.netlify.app/">Live ↗</a> · <a href="https://github.com/asifnawaz23/ScamShield-AI">Source ↗</a></summary>
<br/>

Scam and phishing analysis for Pakistan. Paste a message, link or screenshot and get back a report that explains its verdict.

- **Problem:** spam filters say "likely spam" and stop there. Users can't see why, and filters guess even when evidence is thin.
- **Approach:** a deterministic signal engine scores the input first: 16 signal classes, Roman Urdu support, URL typosquat and homoglyph checks, and reputation APIs. The AI only explains that evidence. It never produces the verdict, and returns "Unknown" when evidence is thin.
- **Proof:** 89 automated tests covering detection, IDOR protection, JWT and OAuth state handling, and the email-verification token lifecycle. Deployed on Netlify with Turso.

```mermaid
flowchart LR
    IN["Message / URL"] --> V["Validate & sanitize"]
    SS["Screenshot"] --> OCR["Vision OCR"] --> V
    V --> SIG["Signal engine<br/>16 classes · Roman Urdu"]
    SIG --> URL["URL structure<br/>typosquat · @-trick · punycode"]
    URL --> REP["Reputation<br/>VirusTotal · Safe Browsing · AbuseIPDB"]
    REP --> SCORE["Weighted score 0–98<br/>traceable per signal"]
    SCORE --> AI["AI explanation<br/>bound to evidence"]
    AI --> OUT["Report · attack chain<br/>safe reply · limitations"]
```

</details>

<details>
<summary><b>02 · AgroShift AI</b> &nbsp;·&nbsp; <a href="https://fieldshift-virid.vercel.app/">Live ↗</a> · <a href="https://github.com/asifnawaz23/nasa_agroshift_AI">Source ↗</a></summary>
<br/>

A six-person build for **NASA Space Apps Challenge 2026** ("Field Shift"). A farmer clicks a field on the map and gets three crop-rotation strategies scored on six factors, early-warning alerts, and What-If climate sliders, with explanations in English or Urdu.

- **My part:** the climate engine. It turns 20 years of daily NASA POWER data into monthly indicators (FAO-56 evapotranspiration, heat, frost, dry spells), runs the What-If temperature and rainfall scenarios, and raises severity-graded alerts with a trigger and a preventive action.
- **Design rule:** every number comes from the engine. The LLM (Gemini) only rewrites those numbers in plain language, and template text takes over if it is down.
- **Proof:** 153 backend tests pass. Live on Vercel + Render + Neon.

</details>

<details>
<summary><b>03 · DentalSense AI</b> &nbsp;·&nbsp; <a href="https://github.com/asifnawaz23/safex-ai-ml-internship/tree/main/WEEK%203/DentalSense-AI">Source ↗</a></summary>
<br/>

Turns unstructured clinic feedback into sentiment, themes and trends. Built during the SafeX internship.

- **Approach:** sentiment comes from a real transformer (DistilBERT SST-2) running locally on CPU. Themes come from explainable rules, so a clinic manager knows exactly why a review was tagged "Pricing". Generated insights only make claims backed by computed statistics.
- **Proof:** pytest suite, model card and architecture docs. Synthetic data only, no clinical claims.

```mermaid
flowchart LR
    ONE["Single review"] --> API["FastAPI service"]
    CSV["CSV batch"] --> VAL["Schema, size & duplicate-ID checks"] --> API
    API --> SENT["DistilBERT SST-2<br/>local CPU inference"]
    API --> THEME["Rule-based themes<br/>9 categories"]
    SENT --> AGG["Analytics<br/>rates · confidence · monthly series"]
    THEME --> AGG
    AGG --> UI["React dashboard"]
```

</details>

<details>
<summary><b>04 · FleetPulse</b> &nbsp;·&nbsp; <a href="https://github.com/asifnawaz23/decodelabs-fullstack/tree/main/week%203%20proj">Source ↗</a></summary>
<br/>

Real-time fleet management: live vehicle tracking, trips, fuel, maintenance and alerts, with separate admin and driver portals.

- **Approach:** a telemetry simulator emits GPS updates every 4 seconds on 5 Karachi routes. Socket.IO pushes them to every open dashboard, where MapLibre renders live markers. The server raises alerts for speeding, low fuel, harsh braking and geofence violations.
- **Proof:** TypeScript end to end, JWT role-based auth (ADMIN / DRIVER), bcrypt hashing, express-validator on every mutation, and trip replay with timeline scrubbing.

</details>

<details>
<summary><b>05 · STREAMAI</b> &nbsp;·&nbsp; <a href="https://stream-ai-chat.vercel.app">Live ↗</a> · <a href="https://github.com/asifnawaz23/Stream-ai-ChatBot">Source ↗</a></summary>
<br/>

Streaming chat across multiple AI models, with a live 3D hologram in the interface. Tokens stream as they are generated through a server-only Next.js route. If a provider key is invalid or out of quota, the handler retries with the next key. Users switch between Gemini and OpenRouter (Nemotron). Strict TypeScript with no `any`; API keys never reach the client bundle.

</details>

<details>
<summary><b>06 · Prime App</b> &nbsp;·&nbsp; <a href="https://prime-app-xi.vercel.app">Live ↗</a> · <a href="https://github.com/asifnawaz23/PrimeApp">Source ↗</a></summary>
<br/>

A deployed Next.js platform with a WebGL hero, a JWT-protected admin CMS, and Prisma/PostgreSQL persistence.

</details>

<sub>Also: <a href="https://github.com/asifnawaz23/decodelabs-fullstack/tree/main/Week%202%20proj"><b>Nexora Inventory</b></a> (React + Express REST inventory system with a 3D dashboard) · <a href="https://github.com/asifnawaz23/PhoenixGrid"><b>PhoenixGrid</b></a> (emergency-response platform with Leaflet incident mapping and MSSQL) · <a href="https://github.com/asifnawaz23/Flyrank-AI-Internship"><b>Accessible UI primitives</b></a> (Modal, Tabs, Disclosure to WAI-ARIA APG)</sub>

## ◆ Experience

<table>
  <tr>
    <td width="50%" valign="top">
      <b>AI/ML Intern</b> · <b>SafeX</b><br/><sub>2026</sub><br/><br/>
      Built <b>DentalSense AI</b> (local DistilBERT sentiment behind FastAPI, rule-based themes, React dashboard, model card, pytest) and an <b>AI-assisted vulnerability triage tool</b> (zero-shot DeBERTa-v3 NLI plus a deterministic validation layer; passes 10 of 10 controlled scenarios).<br/><br/>
      <a href="https://github.com/asifnawaz23/safex-ai-ml-internship">Repository ↗</a>
    </td>
    <td width="50%" valign="top">
      <b>Front-End AI Engineering Intern</b> · <b>FlyRank</b><br/><sub>2026</sub><br/><br/>
      Built accessible <b>Modal, Tabs and Disclosure</b> components from scratch to the WAI-ARIA Authoring Practices: focus trapping and restoration, keyboard navigation, Escape handling, no component-library dependencies. Wrote a gap analysis against Radix UI / shadcn.<br/><br/>
      <a href="https://github.com/asifnawaz23/Flyrank-AI-Internship">Repository ↗</a>
    </td>
  </tr>
</table>

## ◇ Journey

<p align="center">
  <img src="./assets/journey.svg" width="100%" alt="Isometric staircase timeline. 2024: foundations with JS and TS command-line tools. 2025: first web apps with Flask. July 2026: spatial systems (PhoenixGrid, Leaflet, MSSQL). August 2026: shipped products (STREAMAI, FleetPulse, FlyRank internship). September 2026: applied AI (ScamShield, SafeX internship). November 2026: NASA Space Apps, AgroShift AI climate engine." />
</p>

## ⬡ Toolkit

<p align="center">
  <img src="./assets/stack.svg" width="100%" alt="Toolkit. Interface: TypeScript, React 19, Next.js 15, Three.js and React Three Fiber, Tailwind CSS, WAI-ARIA. Services: Node.js, Express, Python, FastAPI, Django REST, Socket.IO. Intelligence: PyTorch, Hugging Face, DistilBERT and DeBERTa, Gemini, Vercel AI SDK, OpenRouter. Data and shipping: PostgreSQL, Prisma, SQLite and Turso, MSSQL, pytest, Vercel, Netlify and Render." />
</p>

## ▲ Activity

<p align="center">
  <img src="./assets/activity-3d.svg" width="100%" alt="3D skyline of daily GitHub contributions over the last 12 months, one tower per day, with monthly bars, total contributions, active days, longest streak and busiest month." />
</p>

<p align="center">
  <img src="./assets/code-composition.svg" width="100%" alt="Isometric bar chart of programming language share across my own public repositories, generated from the GitHub API." />
</p>

<sub>Both charts are rebuilt from live GitHub data every Monday by <a href="./scripts/generate-stats.mjs"><code>scripts/generate-stats.mjs</code></a> and GitHub Actions. The language chart leaves out markup, styles, notebooks, committed dependency folders and team repositories, so it reflects code I wrote.</sub>

## ✧ How I work

- **AI should show its evidence.** Scores trace back to signals, uncertainty is stated openly, and the system says "Unknown" instead of guessing.
- **Security is part of the first version.** Ownership checks, server-only secrets and input validation go in from the start.
- **The interface is engineering work.** Accessibility, keyboard support and real-time feedback get the same care as the API.

## ✉ Say hello

<p align="center">
  <a href="mailto:masifnawaz815@gmail.com"><b>masifnawaz815@gmail.com</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/muhammad-asif-nawaz-"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://portfolio-r7ng.vercel.app/"><b>Portfolio</b></a>
</p>

<p align="center">
  <img src="./assets/footer.svg" width="100%" alt="Thanks for stopping by." />
</p>
