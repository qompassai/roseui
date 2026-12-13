# CLAUDE.md — roseui

Read `AGENTS.md` first: it is the primary instruction file for this
repo. Do not assume another instruction file was auto-loaded. If
anything here conflicts with `AGENTS.md`, surface the conflict instead
of silently weakening the repo rules in `AGENTS.md`.

## What this repo is (from the evidence)

roseui is the Open WebUI tree carried in this estate: an extensible,
self-hosted AI platform designed to operate entirely offline,
supporting LLM runners such as Ollama and OpenAI-compatible APIs with
a built-in inference engine for RAG (README). The frontend is a
SvelteKit/Vite app (`package.json`, name `open-webui`, version
0.5.20); the backend is Python (`pyproject.toml`, name `open-webui`,
FastAPI/uvicorn among its dependencies) under `backend/`.

## Claude Code notes

- Skills discovery: Claude Code skills, if added for this repo, live
  under `.claude/skills/`. The evidence pack shows no skills directory
  for this repo, so do not assume repo-local skills exist.
- Memory: the evidence shows memory at `.ai/memory/current.md`. It
  states this is a mirror repository (qompassai hygiene program): a
  mirror of upstream, not actively developed, synced periodically, and
  that code changes are not pushed without the Owner's explicit
  direction — mirrors track upstream. Surface any conflict between
  that standing rule and a task before acting.
- Entry points shown by `package.json` scripts: `dev`
  (`npm run pyodide:fetch && vite dev --host`), `build`
  (`npm run pyodide:fetch && vite build`), `check` (svelte-kit sync +
  svelte-check), `lint` (frontend, types, and backend pylint), and
  `test:frontend` (`vitest --passWithNoTests`). The `Makefile` also
  carries docker-compose targets (install, remove, start, startAndBuild,
  stop, update). Prefer the `package.json` scripts for verification of
  frontend changes.
- License note from the memory file: Apache-2.0 (SPDX), with the
  `LICENSE` file byte-identical to the canonical text except the
  filled copyright line.
