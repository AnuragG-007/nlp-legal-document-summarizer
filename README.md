<div align="center">

# ⚖️ LegalWork.AI

**AI-powered legal document summarization — from document upload to domain-specific transformer inference**

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-PEGASUS%20%2B%20LED-FFD21E)

[Live application](https://legalsum.vercel.app/) · [Inference backend](https://github.com/AnuragG-007/legal-doc-summarizer-backend) · [Quick start](#getting-started)

</div>

## Overview

LegalWork.AI helps users understand lengthy legislative bills and court judgments by generating shorter, domain-specific summaries. The application combines a Next.js document-processing interface with a separate FastAPI service serving domain-specialized PEGASUS and Longformer Encoder-Decoder (LED) checkpoints.

The core engineering problem is **long-document summarization under context and memory constraints**. Rather than forcing every document through one model, the backend selects a summarization pipeline using the document category and token count.

This repository contains the user-facing web application; the [backend repository](https://github.com/AnuragG-007/legal-doc-summarizer-backend) contains the model inference and extraction implementation.

## Features

- Choose between legislative bills and court judgments.
- Paste legal text or upload PDF, DOCX and TXT documents through a drag-and-drop interface.
- View abstractive summaries and the model used for generation.
- Explore a dedicated model information page explaining the available model families.
- Clear previous results when switching categories and show processing/error states.
- Responsive interface with reusable UI components and theme support.

The Other Documents category is currently a placeholder.

## System architecture

```mermaid
flowchart LR
    User["Document or pasted text"] --> UI["Next.js document workflow"]
    UI -->|"JSON or multipart"| API["FastAPI inference service"]
    API --> Extract["File text extraction"]
    API --> Router["Category and token routing"]
    Extract --> Router
    Router --> P["PEGASUS - bills"]
    Router --> B["LED - long bills"]
    Router --> J["LED - judgments"]
    P --> Response["Summary + model_used"]
    B --> Response
    J --> Response
    Response --> UI
```

## NLP engineering

| Model | Purpose | Checkpoint |
| --- | --- | --- |
| Legal PEGASUS | Shorter legislative bills; sentence-aware token chunks | [Hugging Face](https://huggingface.co/Anurag33Gaikwad/legal-pegasus-billsum-summarization) |
| Legal LED — Bills | Longer legislative documents; hierarchical summarization | [Hugging Face](https://huggingface.co/Anurag33Gaikwad/legal-led-billsum-summarization) |
| Legal LED — Judgments | Court judgments; global attention and multi-pass generation | [Hugging Face](https://huggingface.co/Anurag33Gaikwad/legal-led-judgment-summarizer-16384) |

The backend uses a 3,000-token threshold for bill routing. PEGASUS processes sentence-budgeted chunks; LED applies long-document chunking, global attention, ROUGE-L-based ranking of intermediate summaries, and a final consolidation pass. The actual generation limits and known truncation constraints are documented in the backend README.

The generated summaries are not guaranteed to preserve citations, reasoning or all relevant clauses. Model evaluation and factual verification are distinct from a successful inference request.

## Technology stack

| Layer | Tools |
| --- | --- |
| Frontend | Next.js App Router, React, TypeScript, Tailwind CSS |
| UI | Radix UI, reusable shadcn-style components, theme support |
| API | FastAPI, JSON and multipart file uploads |
| Document extraction | pdfplumber, python-docx |
| ML service | PyTorch, Hugging Face Transformers, PEGASUS, LED |
| Deployment | Vercel frontend, separate Docker-based backend |

## API integration

Set `NEXT_PUBLIC_API_URL` to the base URL of the backend. The frontend calls:

| Method | Endpoint | Request |
| --- | --- | --- |
| POST | `/summarize/led_billsum` | JSON: `{"text":"..."}` |
| POST | `/summarize/led_judgment` | JSON: `{"text":"..."}` |
| POST | `/summarize/file/bills` | Multipart field `file` |
| POST | `/summarize/file/judgements` | Multipart field `file` |

Expected JSON includes `summary` and `model_used`. Input is sent to the configured backend; the models do not run in the browser.

## Getting started

Prerequisites: Node.js compatible with Next.js 16 and a reachable LegalWork.AI backend.

```bash
git clone https://github.com/AnuragG-007/nlp-legal-document-summarizer.git
cd nlp-legal-document-summarizer
npm install
```

Create `.env.local`:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:7860
```

Follow the [backend setup instructions](https://github.com/AnuragG-007/legal-doc-summarizer-backend), then run:

```bash
npm run dev
```

Open `http://localhost:3000`. To create a production build, use `npm run build` and `npm start`.

## Repository structure

```text
app/
├── page.tsx                    # Landing page
├── summarize/page.tsx          # Document summarization workflow
├── models/page.tsx             # Model information
├── about/page.tsx              # Project overview
└── layout.tsx
components/
├── document-processing/
│   ├── category-selector.tsx
│   ├── document-input.tsx       # API integration and response state
│   ├── file-upload.tsx
│   └── text-input.tsx
├── header.tsx
└── ui/
package.json
```

## Project scope and roadmap

- Improve long-document coverage and compare output quality using ROUGE, BERTScore and factual consistency checks on held-out records.
- Add OCR for scans, citation-grounded outputs and more document categories.
- Improve client-side validation and error handling, and document the backend service availability expectations.
- Add upload limits, access controls, and privacy safeguards before processing confidential documents.

## License and disclaimer

See [LICENSE](LICENSE) for source-code terms. The project is for educational and research purposes, not legal advice. Summaries may omit or misinterpret significant provisions; consult the original document and a qualified professional when appropriate.

