# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AVA (AI Virtual Avatar) — a training-oriented repository for building a full-stack AI Agent system with real-time voice/video digital human interaction. Currently in the planning/documentation phase.

## Repository Structure

- `docs/` — Architecture design documents and learning roadmap (written in Chinese)
  - `README.md` — Master index with phase overview and tech stack reference
  - `01` through `05` — Five-part technical design covering architecture, implementation phases, ecosystem analysis, core principles, and advanced design patterns

## Planned Tech Stack

- Backend: Node.js + Express/Fastify (TypeScript)
- Frontend: React + TypeScript
- LLM: Claude API (primary), GPT/DeepSeek (fallback)
- Agent orchestration: Raw implementation first, then LangGraph.js
- Vector DB: Qdrant (production), Chroma (development)
- ASR: Whisper / Deepgram
- TTS: Fish Speech / CosyVoice 2
- Digital human: Live2D (lightweight) / MuseTalk (realistic)
- Real-time communication: SSE → WebSocket → WebRTC (progressive)

## Language

All documentation and user-facing content should be in Chinese (简体中文).
