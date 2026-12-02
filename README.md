# Nanak Seth

AI engineer. I build AI systems end to end: retrieval with measured quality, multi-step agents with tools and approval gates, document and voice AI, and the queues, workers and deployments that keep them running.

## Projects

### Agents and voice AI
| Project | What it shows |
|---|---|
| [**ai-hiring-platform**](https://github.com/nkseth/ai-hiring-platform) | Production AI recruiting: LLM resume sourcing and job-fit scoring, **ElevenLabs voice screening agents**, AI interview reports from meeting recordings, auto-progression, BullMQ workers per stage. |
| [**agentic-os**](https://github.com/nkseth/agentic-os) | Agent OS on Claude Code: voice assistant with local STT/TTS, Composio tools, **approval gates on every write**, permissions, scheduled routines, per-run cost logs. |
| [**multi-agent-debate**](https://github.com/nkseth/multi-agent-debate) | Expert personas on different LLMs debate an idea, pause to ask the user questions, and produce a scored verdict. Typed turns, episode memory, resumable sessions. |
| [**explainer-video-factory**](https://github.com/nkseth/explainer-video-factory) | Agent pipeline built from Claude Code skills: topic → research → script → Manim scenes → ElevenLabs narration → Remotion captions. |

### Retrieval, multimodal and document AI
| Project | What it shows |
|---|---|
| [**hybrid-rag**](https://github.com/nkseth/hybrid-rag) | Vector + BM25 + knowledge-graph retrieval fused with weighted RRF, guardrails, tracing and an eval harness. Hybrid MRR **1.000** vs vector-only **0.944**. |
| [**reels-to-places**](https://github.com/nkseth/reels-to-places) | Multimodal **LangGraph** pipeline: Instagram reels → frames, transcription, vision OCR, LLM extraction → Google Places. Production on BullMQ, Postgres, Redis, Docker, nginx. |
| [**ai-course-generator**](https://github.com/nkseth/ai-course-generator) | PDF or topic → full course (lessons, quizzes, flashcards, exam) with Claude on AWS Bedrock and a Postgres job queue. |
| [**ai-career-backend**](https://github.com/nkseth/ai-career-backend) | Resume analysis, grounded rewrites, roadmaps and job matching; every LLM call circuit-broken and traced in **Langfuse**. |
| [**invoice-parser-api**](https://github.com/nkseth/invoice-parser-api) | LLM invoice extraction (Azure OpenAI + Unstructured) into Postgres via FastAPI. |
| [**docling-document-api**](https://github.com/nkseth/docling-document-api) | FastAPI service for text, tables, images and OCR from PDF, DOCX, PPTX and scans. |
| [**construction-ai-auditor**](https://github.com/nkseth/construction-ai-auditor) | AI auditor that verifies construction task progress and flags risks. |

### Tooling
- [**copilot-dev-skills**](https://github.com/nkseth/copilot-dev-skills): 66 GitHub Copilot CLI skills for full-stack development.

## Stack

LLMs: Vercel AI SDK · LangGraph · Claude Code · OpenRouter · Azure OpenAI · Gemini · Transformers.js
Observability: Langfuse · Sentry · tracing and eval harnesses\nVoice: ElevenLabs · Recall.ai · local STT/TTS (Parakeet, Kokoro)\nData: Postgres · libSQL/Turso · Redis · BullMQ · Prisma · Drizzle
Apps: Next.js · TypeScript · Python · FastAPI · Docker

## Contact

[LinkedIn](https://www.linkedin.com/in/nanak-seth-502b54133/) · nanaksethh@gmail.com
