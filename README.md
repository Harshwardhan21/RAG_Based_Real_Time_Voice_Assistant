# RAG-Based Real-Time Voice Assistant

A real-time multilingual RAG (Retrieval-Augmented Generation) voice assistant and admin management dashboard built with a **Node.js + Express** backend and a **React + Vite** frontend.

## Features

- **Real-Time Voice & Text Pipeline:** Supports bi-directional WebSocket streaming (`Socket.IO`) and HTTP REST endpoints (`POST /api/voice/process`, `POST /api/voice/text`).
- **Speech-to-Text (STT):** Powered by Groq Whisper (`whisper-large-v3`) for fast multilingual transcription.
- **Vector RAG Engine:** Uses Cohere embeddings, MongoDB document storage, and a vector similarity store (`backend/data/rag.index`) seeded from `backend/data/vitPuneData.json`.
- **LLM & Text-to-Speech (TTS):** Generates grounded responses with Groq / Gemini LLMs and synthesizes speech using ElevenLabs.
- **Admin Management Panel:** React 19 + Vite + Material UI + Tailwind CSS interface for managing departments, faculty, courses, hostels, notices, FAQs, uploaded documents (`.pdf`, `.docx`), and index rebuilding.

## Project Structure

```text
.
├── backend/   # Node.js + Express API, Socket.IO voice pipeline, RAG & admin services
└── front/     # React + Vite voice assistant UI and admin dashboard
```

## Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **MongoDB** running locally (`mongodb://localhost:27017/`) or a remote MongoDB URI
- API keys for **Groq**, **Cohere**, **ElevenLabs**, and **Gemini**

## Setup

### 1. Install Dependencies

```bash
# Backend
cd backend
npm install

# Frontend
cd ../front
npm install
```

### 2. Configure Environment Variables

Copy `backend/.env.example` to `backend/.env` and fill in your credentials:

```bash
cd backend
cp .env.example .env
```

Required variables in `backend/.env`:

- `ADMIN_USERNAME`, `ADMIN_PASSWORD` — Admin panel login credentials (server will fail to start if unset)
- `GEMINI_API_KEY` — Google Gemini API key
- `GROQ_API_KEY` — Groq API key (Whisper STT & LLM)
- `ELEVENLABS_API_KEY` — ElevenLabs API key (TTS)
- `COHERE_API_KEY` — Cohere API key (embeddings)
- `MONGODB_URI`, `MONGODB_DB_NAME` — MongoDB connection string and database name
- `PORT`, `CORS_ORIGIN` — Server port (`3000`) and allowed frontend origin (`http://localhost:5173`)

### 3. Regenerating `backend/data/rag.index`

`backend/data/rag.index` is a generated vector index artifact and is excluded from Git (while the source dataset `backend/data/vitPuneData.json` is tracked). To regenerate the index from scratch:

```bash
cd backend

# 1. Seed MongoDB with the dataset
node scripts/populateRealVITPuneData.js

# 2. Generate embeddings and rebuild backend/data/rag.index
node scripts/indexAllDataToRAG.js
```

You can also trigger a full re-index from the Admin Panel or via `POST /api/admin/system/full-reindex` once the server is running.

## Running the Application

Start the backend and frontend in separate terminals:

```bash
# Terminal 1 - Backend (http://localhost:3000)
cd backend
npm run dev
```

```bash
# Terminal 2 - Frontend (http://localhost:5173)
cd front
npm run dev
```

To run the backend smoke tests:

```bash
cd backend
npm test
```
