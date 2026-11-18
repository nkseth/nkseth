# Nanak Seth

AI engineer. I build AI systems end to end: retrieval with measured quality, multi-step agents with tools and approval gates, document and voice AI, and the queues, workers and deployments that keep them running.

## Public projects

| Project | What it shows |
|---|---|
| [**hybrid-rag**](https://github.com/nkseth/hybrid-rag) | Vector + BM25 + knowledge-graph retrieval fused with weighted RRF, input/output guardrails, per-request tracing and an eval harness. Hybrid MRR **1.000** vs vector-only **0.944** on the bundled golden set. |
| [**explainer-video-factory**](https://github.com/nkseth/explainer-video-factory) | Agent pipeline built from Claude Code skills: topic → research → script → Manim scenes → ElevenLabs narration → Remotion captions. |
| [**docling-document-api**](https://github.com/nkseth/docling-document-api) | FastAPI service for text, tables, images and OCR from PDF, DOCX, PPTX and scans, packaged with Docker. |
| [**copilot-dev-skills**](https://github.com/nkseth/copilot-dev-skills) | 66 GitHub Copilot CLI skills for full-stack development. |

## Also built (private, walkthroughs on request)

- **Multimodal LangGraph pipeline** that turns Instagram travel reels into real places: frame extraction, transcription, vision OCR, chunked LLM extraction, then Google Places enrichment. Runs in production on BullMQ, Postgres and Redis with Docker, nginx and CI/CD.
- **Agentic OS**: a voice assistant with local speech-to-text and text-to-speech, Composio app tools, approval gates on every write, a permission model and per-run cost logs.
- **Voice sales agent** on ElevenLabs with tool calls for booking meetings and capturing leads, plus prompt guardrails.
- **Document AI services**: LLM invoice extraction to Postgres with cost tracking, resume parsing, structured job-description generation, and a PDF citation viewer.

## Stack

LLMs: Vercel AI SDK · LangGraph · Claude Code · OpenRouter · Azure OpenAI · Gemini · Transformers.js
Data: Postgres · libSQL/Turso · Redis · BullMQ · Prisma · Drizzle
Apps: Next.js · TypeScript · Python · FastAPI · Docker

## Contact

[LinkedIn](https://www.linkedin.com/in/nanak-seth-502b54133/) · nanaksethh@gmail.com
