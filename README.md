# EvalStudio — AI Output Evaluation Platform

A human-in-the-loop dashboard for reviewing AI-generated answers with structured quality rubrics, reviewer notes, and CSV reporting.

> Portfolio project built with React, TypeScript, and Vite. This repository is a frontend prototype; see **Limitations** before describing its capabilities.

## Features

- Evaluation queue with search and status filters
- Prompt, model response, and reference-answer review
- 1–5 scoring for accuracy, relevance, completeness, and clarity
- Reviewer feedback notes and review status
- Create and delete evaluation samples
- Export review results as CSV
- Responsive dashboard layout

## Tech stack

- React
- TypeScript
- Vite
- Lucide React icons
- CSS

## Getting started

### Prerequisites

- Node.js 18+
- npm

### Install and run

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

### Production build

```bash
npm run build
npm run preview
```

## Project structure

```text
src/
  App.tsx       # Main application and interactions
  main.tsx      # React entry point
  style.css     # Responsive application styling
index.html      # Vite HTML entry point
vite.config.ts
tsconfig*.json
```

## Limitations

- Scores are entered by a human reviewer; no automated fact-checking or hallucination detection is claimed.
- Data is held in local React state and resets on refresh.
- No backend, authentication, or AI model integration is included.

## Roadmap

- [ ] Persist evaluations in a database
- [ ] Add reviewer authentication and audit history
- [ ] Allow configurable evaluation rubrics
- [ ] Add secure backend integration for model-assisted suggestions
- [ ] Add unit and component tests

## Security and privacy

- Do not commit API keys, access tokens, passwords, or private user data.
- Keep future third-party API credentials on a backend; do not expose secrets in browser code.
- Use least-privilege permissions for any future workspace integrations.

## License

MIT. See [LICENSE](LICENSE).

## Portfolio note

This project demonstrates frontend implementation and workflow design. Be transparent about which features are implemented locally and which integrations remain future work.
