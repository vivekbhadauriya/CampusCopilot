# CampusCopilot (Frontend)

An AI-powered campus assistant web application built with **React 18, Vite, Tailwind CSS, and Framer Motion**, designed to help students manage academic reminders, query campus FAQs, discover nearby food spots, and converse with an LLM-backed assistant.

> Built for **HackIndia 2025** (Top 12 of 1,000+ teams).  
> Backend repository: [`CampusCopilotBackend`](https://github.com/vivekbhadauriya/CampusCopilotBackend)

## Features
- **Conversational Campus Assistant (`/chat`)**: Multi-turn chat interface backed by FastAPI + LangChain (`Mixtral-8x7B`) with local FAQ/food knowledge base fallback and browser voice-to-text input.
- **Reminders Manager (`/reminders`)**: Create, toggle completion, and delete task reminders persisted via async SQLAlchemy/SQLite.
- **Campus Food Finder (`/food`)**: Search nearby food options via backend Places/local data integration.

## Local Setup

```bash
cp .env.example .env
npm install
npm run dev
```

Set `VITE_API_URL` in `.env` to your running `CampusCopilotBackend` URL (default: `http://localhost:8000/api`).
