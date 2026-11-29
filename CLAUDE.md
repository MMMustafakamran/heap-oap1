# heap-oap1: OpenAI Agents (Python) + react

<!-- GENERATED from registry.json by 2-shared/qa-kit/registry.py. Do not edit: change the registry entry. -->

Docs QA harness for CopilotKit + OpenAI Agents (Python) (react): https://docs.copilotkit.ai/openai-agents-python. One route per doc page, doc code verbatim, one clip per page. The goal is to show doc defects; fixes that hide one are banned. Overview: [README.md](README.md).

## Rules

`.qa/` is the vendored copy of the shared tooling and rules (written by the sync script; never edit it here). Only the core is always loaded; open the pack for the job at hand.

@.qa/rules/CORE.md

- Building or changing a page, probing, findings: [.qa/rules/packs/build.md](.qa/rules/packs/build.md)
- Recorder actions, evidence, Notepad note: [.qa/rules/packs/clip.md](.qa/rules/packs/clip.md)
- Narration: [.qa/rules/packs/voice.md](.qa/rules/packs/voice.md)
- Doc drift and versions: [.qa/rules/packs/drift.md](.qa/rules/packs/drift.md)
- Report rows: [.qa/rules/packs/report.md](.qa/rules/packs/report.md)
- Reviewing clips: [.qa/rules/packs/review.md](.qa/rules/packs/review.md)

## This repo

- GitHub: `MMMustafakamran/heap-oap1` (branch `main`), peer `copilotkit-openai-agents-python-react`.
- Ports (never 3000 / 8000):
  - **3090**: frontend (Next.js; Copilot Runtime at /api/copilotkit)
  - **8091**: quickstart agent (backend/main.py)
  - **8092**: page agents group A: chat, look and feel, threads, frontend tools
  - **8093**: page agents group B: generative UI
  - **8094**: page agents group C: shared state, HITL, WebMCP, sub-agents
- Keys: `OPENAI_API_KEY`, `CPK_INTELLIGENCE_API_KEY`. Names in `.env.example`; values in gitignored env files locally and GitHub secrets in CI. Never print or commit them.
- Guide pages' agent names are registered in `frontend/harness/agents-{a,b,c}.ts` (no doc step registers them).
- Env files: `backend/.env` (`OPENAI_API_KEY`), `frontend/.env.local` (`AGENT_URL`).
- `npm run dev` never type-checks: TS errors are build-only findings.
- The doc's port 8000 is overridden with `--port` and its own `AGENT_URL`.
- Start everything: `bash start-all.sh`. Recorder: `autorecorder/` (`npm run record -- --pages=<id>`, `doctor`); `autorecorder/core/` is generated, never edited here.
- `assignment.json` is the single record per page: status, findings, clip and Loom link, and for a finding clip its doc evidence, Notepad note and level (`finding`).
