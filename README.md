# FlagShip 2.0

**🔗 Live app: [flagship-2-0-886464197309.us-west1.run.app](https://flagship-2-0-886464197309.us-west1.run.app/)**

**An AI-powered job application toolkit — optimise your CV, prep for interviews, review your portfolio, and track every application in one place.**

FlagShip 2.0 is the evolution of the Flagship Chart career navigator. Where v1 helped you discover where to go, v2 helps you get there — giving job seekers a full suite of AI tools to compete at every stage of the hiring process.

---

## Features

### 🎯 ATS Optimiser
Paste your CV and a job description to get an instant fit score and full analysis:
- **Keyword matching** — see exactly which terms from the JD appear in your CV and which are missing
- **Skill gap analysis** — per-skill breakdown of what's in your CV vs. what the role requires
- **Tone analysis** — feedback on writing style with specific improvement suggestions
- **Radar chart** — visual breakdown of your match across multiple dimensions
- **Candidate & company extraction** — automatically identifies your name, the role title, and the company

### 🗂️ Application Tracker
A Kanban-style board to track every role you've applied for:
- Statuses: **Applied → Interview → Offer → Rejected**
- Applications saved locally so your data persists across sessions
- Launch directly into Interview Coach from any tracked application
- Fit score and CV version saved alongside each application

### 🎤 AI Interview Coach
Prepare for any interview with AI-generated questions and real-time feedback:
- Questions tailored to your target role
- **STAR method checker** — evaluates Situation, Task, Action, and Result in every answer
- **AI-specific feedback** — assesses conceptual clarity, strategic thinking, and ethical awareness for tech/AI roles
- Per-answer scores with positive points and areas for improvement

### 🖼️ Portfolio Reviewer
Submit your portfolio URL or description alongside a job description and receive:
- Overall portfolio score
- First impression summary
- Strengths and areas for improvement
- Alignment score against the target role
- Presentation clarity and impact/results scores
- Suggested project ideas to close gaps

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript |
| Build Tool | Vite |
| AI / LLM | Google Gemini API (`@google/genai`) |
| Charts | Recharts (radar chart for ATS scoring) |
| PDF Support | jsPDF (export), pdfjs-dist (read PDF CVs) |
| Word Doc Support | Mammoth (read .docx CVs) |
| Backend | Firebase Cloud Functions |
| Styling | Tailwind CSS, light/dark theme |
| Storage | localStorage (applications, theme, onboarding), sessionStorage (CV) |

---

## Project Structure

```
flagship-2.0/
├── components/
│   ├── ats/                # ATS Optimiser — CV vs. JD analysis
│   ├── interview/          # AI Interview Coach — question generation & feedback
│   ├── tracker/            # Application Tracker — Kanban board
│   ├── portfolio/          # Portfolio Reviewer — scoring & project suggestions
│   └── common/             # Shared components
│       ├── SplashScreen    # Animated intro on load
│       ├── Logo            # FlagShip logo mark
│       ├── ThemeToggle     # Light/dark mode toggle (fixed bottom-right)
│       └── OnboardingTour  # First-visit guided walkthrough
├── functions/
│   └── src/                # Firebase Cloud Functions (server-side Gemini API calls)
├── services/               # Client-side Gemini API service layer
├── App.tsx                 # Root component — view routing, global state, theme, persistence
├── types.ts                # Shared TypeScript interfaces and enums
├── constants.tsx            # Nav icons and app-wide constants
├── index.tsx               # App entry point
└── vite.config.ts          # Vite configuration
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)
- [Firebase CLI](https://firebase.google.com/docs/cli) (only required for deployment)

### Installation

1. Clone the repository:

```bash
git clone https://github.com/TheFlyBoat/flagship-2.0.git
cd flagship-2.0
```

2. Install frontend dependencies:

```bash
npm install
```

3. Install Cloud Functions dependencies:

```bash
cd functions && npm install && cd ..
```

4. Create a `.env.local` file in the project root with your Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
```

5. Start the development server:

```bash
npm run dev
```

The app will be available at `http://localhost:3000`.

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the local development server |
| `npm run build` | Compile the app for production into `dist/` |
| `npm run preview` | Serve the production build locally for testing |

---

## How Each Tool Works

### ATS Optimiser
The user pastes (or uploads) their CV — supported formats are plain text, PDF (via pdfjs-dist), and Word documents (via Mammoth). They paste a job description alongside it. The Gemini API analyses both and returns a structured `ATSReport`:

```ts
interface ATSReport {
  fitScore: number;               // 0–100 overall match
  summary: string;
  matchingKeywords: string[];
  missingKeywords: string[];
  skillGapAnalysis: SkillGap[];  // per-skill: inCv, inJd
  toneAnalysis: ToneAnalysis;    // feedback + suggestion
  radarChartData: RadarChartData[];
  companyName: string;
  roleTitle: string;
  candidateName: string;
}
```

The fit score and CV are saved so the user can add the application to their tracker in one click.

### Interview Coach
The user enters a target role (or launches directly from a tracked application). Gemini generates relevant interview questions. For each answer the user submits, it returns `InterviewFeedback`:

```ts
interface InterviewFeedback {
  positivePoints: string[];
  areasForImprovement: string[];
  starMethodCheck?: StarMethodCheck;        // Situation / Task / Action / Result
  nonCodingAiFeedbackCheck?: NonCodingAiFeedbackCheck; // For AI/tech roles
  overallScore: number;
}
```

### Application Tracker
Applications are stored in `localStorage` as `Application` objects with an `ApplicationStatus` enum (`Applied | Interview | Offer | Rejected`). State is managed in `App.tsx` and persisted on every change via `useEffect`.

### Portfolio Reviewer
The user provides their portfolio and an optional target job description. Gemini returns a `PortfolioReviewReport` with numeric scores for presentation clarity and impact, plus a list of suggested project ideas to close skill gaps.

---

## Architecture: Why Firebase Cloud Functions?

Unlike Flagship Chart (v1), which called the Gemini API directly from the browser, Flagship 2.0 routes AI requests through **Firebase Cloud Functions**. This keeps the API key off the client, allows rate limiting and request validation server-side, and makes it easier to add authentication or usage controls in the future.

The `functions/src/` directory contains the server-side handlers. The frontend `services/` layer calls these endpoints rather than the Gemini SDK directly.

---

## Deployment

The app is configured for Firebase Hosting + Cloud Functions.

1. Build the frontend:

```bash
npm run build
```

2. Set your Gemini API key as a Firebase secret:

```bash
firebase functions:secrets:set GEMINI_API_KEY
```

3. Deploy everything:

```bash
firebase deploy
```

> **Note:** The `GEMINI_API_KEY` should be configured as a Firebase secret for production — never hardcoded or committed to version control.

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Yes | Your Google Gemini API key from [AI Studio](https://aistudio.google.com/app/apikey) |

---

## Relationship to Flagship Chart

| | Flagship Chart (v1) | FlagShip 2.0 |
|---|---|---|
| **Goal** | Discover potential career paths | Apply successfully for specific roles |
| **AI input** | Work history, skills, interests | CV, job descriptions, interview answers |
| **Visualisation** | D3.js career path chart | Recharts radar chart |
| **API location** | Client-side | Server-side (Firebase Functions) |
| **Persistence** | None (session only) | localStorage + sessionStorage |
| **Theme** | Dark only | Light + Dark toggle |

---

## Contributing

Contributions are welcome. To get started:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes and commit: `git commit -m "Add your feature"`
4. Push to your fork: `git push origin feature/your-feature-name`
5. Open a pull request

---

## License

This project is private and not currently licensed for public distribution. Contact the repository owner for usage inquiries.
