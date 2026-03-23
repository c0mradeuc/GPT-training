# CLAUDE.md

## Project Overview

AI-powered code generation system built with Next.js. Accepts natural language prompts (primarily in Spanish), uses OpenAI's GPT-3.5-turbo to decompose requirements into programming tasks, generates Node.js code for each task, and saves results to the `code/` directory.

**Stack:** Next.js 13, React 18, OpenAI API (v3.2.1), Node.js >=14.6.0

## Repository Structure

```
GPT-training/
├── pages/
│   ├── index.js                  # Main UI — form with role/content inputs, displays chat results
│   ├── index.module.css          # Component styles
│   └── api/
│       ├── generate.js           # Main API endpoint — orchestrates the full workflow
│       ├── openapi/
│       │   └── create-chat-completion.js  # OpenAI ChatCompletion wrapper (gpt-3.5-turbo, temp=0)
│       ├── plugins/
│       │   ├── code-developer.js   # Generates Node.js code per task (JSON response format)
│       │   ├── task-manager.js     # Extracts structured task list from GPT responses
│       │   └── plugin-selector.js  # Plugin routing (currently unused)
│       └── services/
│           ├── http-post.js        # Client-side HTTP POST utility
│           ├── append-file.js      # File append/create utility
│           ├── write-file.js       # File write utility
│           └── delete-files.js     # File deletion utility
├── code/                         # Output directory for generated code files
├── public/                       # Static assets (dog.png)
├── .github/ISSUE_TEMPLATE/       # Bug report and feature request templates
├── .env.example                  # Environment variable template
└── package.json                  # Dependencies and scripts
```

## Application Workflow

```
User Input (role, content)
  → Delete previous files in code/
  → Call OpenAI ChatCompletion with system prompt
  → Extract numbered tasks via task-manager plugin
  → Generate code for each task via code-developer plugin
  → Save generated files to code/
  → Return conversation message history
```

The main API endpoint is `POST /api/generate` accepting `{ role, content }`.

## Commands

```bash
npm install          # Install dependencies
npm run dev          # Start dev server at http://localhost:3000
npm run build        # Production build
npm run start        # Start production server
```

## Environment Setup

Copy `.env.example` to `.env` and set:

```
OPENAI_API_KEY=<your-openai-api-key>
```

The API key is required — the app will fail without it.

## Code Conventions

- **JavaScript only** — no TypeScript in this project
- **Next.js Pages Router** — file-based routing under `pages/`; API routes under `pages/api/`
- **System prompts are in Spanish** — the AI instructions and default UI content use Spanish
- **No linting or formatting tools** configured — no ESLint, Prettier, or similar
- **No tests** — no test runner or test files exist
- **No CI/CD pipelines** — only GitHub issue templates are configured
- **No Docker** — runs directly with Node.js

## Key Technical Notes

- OpenAI library version is v3.2.1 (legacy API format using `Configuration` and `OpenAIApi` classes, not the v4+ client)
- ChatCompletion calls use `gpt-3.5-turbo` with `temperature: 0` for deterministic output
- The `code/` directory is cleaned (all files deleted) at the start of each generation request
- Generated files are written to disk via `fs` in the API routes
- Some file paths in the services are hardcoded to a Windows path — these may need updating for other environments
