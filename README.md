# Network Mastery Lab (`CN-Website`)

Interactive web platform for learning **Computer Networks** from first principles — built with React 19, TypeScript, Vite 8, and Tailwind CSS v4.

## Modules Included

Located under `src/components/`:

- **`dashboard/`** — Progress overview and topic roadmap
- **`simulators/`** — Interactive packet and protocol visualizers / calculators
- **`wireshark/`** — Packet inspection learning views
- **`troubleshooting/`** — Guided network debugging scenarios
- **`reader/`** & **`notebook/`** — Structured study notes and reading views
- **`quiz/`** — Knowledge checks and practice quizzes
- **`navigation/`** — Sidebar and quick topic navigation

## Tech Stack

- React 19 · TypeScript · Vite 8 · Tailwind CSS v4
- Motion · Lucide React · Express · `@google/genai`

## Local Development

```bash
# 1. Install dependencies
npm install

# 2. Copy environment template and add your Gemini API key if using AI features
cp .env.example .env

# 3. Start dev server (http://localhost:3000)
npm run dev
```

Other scripts:

```bash
npm run lint     # Type-check with tsc --noEmit
npm run build    # Production build
npm run preview  # Preview production build
```

## License

Released under the [MIT License](LICENSE).
