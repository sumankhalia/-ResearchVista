# ResearchVista (aka AIVista) — End-to-End Build Blueprint

## 1) Platform Overview

**Vision:** A cyberpunk-style, AI-native research intelligence platform that turns open-access papers into:

1. **Scrollytelling explainers** (animated + interactive)
2. **Zoomable knowledge graphs** (concepts, dependencies, use cases)
3. **Industry simulations** (from paper insight to practical scenarios)
4. **Autonomous blog + roadmap generation** (current + historical + future)

**Core principles:**
- Free/open-source stack for all infrastructure and libraries
- Zero-cost data sources (arXiv, CORE, DOAJ, PMC, CrossRef, Zenodo, Library of Congress)
- OpenAI API as the primary paid/AI intelligence layer
- Agentic orchestration for continuous content generation and publication

---

## 2) High-Level Architecture (Text Diagram)

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                               NEXT.JS FRONTEND                             │
│  Home / Upload / Scrollytelling / Graph Explorer / Blogs / Roadmaps        │
│  Tailwind + Framer Motion + Three.js + React Flow/Cytoscape               │
└───────────────┬───────────────────────────────┬─────────────────────────────┘
                │                               │
                ▼                               ▼
     ┌───────────────────────┐       ┌───────────────────────────┐
     │ API Gateway (FastAPI) │       │ WebSocket/Event Stream    │
     │ Auth, rate limits,    │       │ Real-time pipeline status │
     │ ingestion endpoints   │       │ agent progress updates     │
     └──────────┬────────────┘       └──────────────┬────────────┘
                │                                    │
                ▼                                    ▼
 ┌──────────────────────────────┐     ┌──────────────────────────────────────┐
 │      ORCHESTRATION LAYER     │     │            QUEUE/BATCH LAYER         │
 │ LangChain multi-agent graph  │<--->│ Celery/RQ + Redis (or simple cron)   │
 │ Tool calling + memory store  │     │ retries, scheduled ingestion, jobs    │
 └──────────────┬───────────────┘     └──────────────────────────────────────┘
                │
                ├──────────────────────┬───────────────────────────┬──────────┐
                ▼                      ▼                           ▼          ▼
  ┌─────────────────────┐   ┌───────────────────────┐   ┌──────────────────────┐
  │ Paper Fetch Agent   │   │ PDF Parse Agent       │   │ Research Decode Agent │
  │ arXiv/CORE/DOAJ/etc │   │ Docling + fallbacks   │   │ GPT-4o concept/usecase│
  └─────────┬───────────┘   └──────────┬────────────┘   └──────────┬───────────┘
            │                          │                           │
            ▼                          ▼                           ▼
  ┌───────────────────────────────────────────────────────────────────────────┐
  │                         DATA + ARTIFACT STORE                             │
  │ MongoDB (papers, chunks, entities, blogs, roadmap, users, jobs)         │
  │ S3-compatible blob store (pdfs, json, images, videos, graph snapshots)  │
  └───────────────────────────────────────────────────────────────────────────┘
            ▲                          ▲                           ▲
            │                          │                           │
  ┌─────────┴───────────┐   ┌──────────┴────────────┐   ┌──────────┴───────────┐
  │ Visual Builder Agent│   │ Video Builder Agent    │   │ Blogger/Roadmap Agent│
  │ Graph JSON + layout │   │ Manim scripts/renders  │   │ Posts + timelines     │
  └─────────────────────┘   └───────────────────────┘   └──────────────────────┘
```

---

## 3) Component Specs (Modular)

## 3.1 Frontend (Next.js + Tailwind + Framer Motion + Three.js)

### Routes
- `/` Home dashboard
- `/upload` Upload or paste open-access link
- `/paper/[id]` Scrollytelling explainer page
- `/paper/[id]/graph` Node graph explorer (zoom/pan/drill)
- `/blogs` AI-generated blog list
- `/blogs/[slug]` Blog details + roadmap
- `/roadmaps/[id]` Timeline + historical/future views

### UI/UX Direction (Futuristic)
- Dark gradient base: `#05070f` → `#0b1020`
- Neon accents: cyan/purple/pink glows
- Glassmorphism cards + holographic overlays
- Subtle particle system in hero sections (Three.js)
- Scroll-triggered section reveals with Framer Motion
- “Agent at work” live console stream on ingestion page

### Visualization UX
- Use `reactflow` or `cytoscape.js` for 2D graph view:
  - Mouse wheel zoom, trackpad pinch, pan drag
  - Expand/collapse child nodes
  - Mini-map + level-of-detail rendering
- Optional 3D mode with Three.js Force Graph:
  - Orbit controls
  - Node clustering toggles
  - Semantic color coding by section/entity type

---

## 3.2 Backend API (FastAPI recommended)

### Core Endpoints
- `POST /api/papers/ingest`
  - input: `{sourceType: 'pdf' | 'arxiv' | 'core' | 'url', value}`
  - validates open-access status
  - starts async pipeline job
- `GET /api/jobs/{job_id}`
  - pipeline status, phase logs, % progress
- `GET /api/papers/{paper_id}`
  - metadata + summary + key findings
- `GET /api/papers/{paper_id}/graph`
  - graph nodes/edges + group clusters
- `GET /api/papers/{paper_id}/scrolly`
  - section-wise visual narrative payload
- `POST /api/papers/{paper_id}/simulate`
  - returns simulation script/data for selected industry
- `GET /api/blogs` / `GET /api/blogs/{slug}`
- `POST /api/agents/run-daily` (cron hook)

### Services
- `paper_fetch_service.py`
- `docling_parse_service.py`
- `llm_decode_service.py`
- `graph_builder_service.py`
- `manim_video_service.py`
- `blog_roadmap_service.py`
- `factcheck_service.py`

---

## 3.3 Database Schema (MongoDB)

### `papers`
- `_id`
- `source` (arXiv/CORE/DOAJ/upload)
- `sourceId`
- `title`, `authors`, `year`, `abstract`
- `license`, `isOpenAccess`
- `rawPdfPath`, `parsedJsonPath`
- `summary`, `keyConcepts[]`, `equations[]`
- `createdAt`, `updatedAt`

### `paper_graphs`
- `paperId`
- `nodes[]` `{id,label,type,importance,section,position,children[]}`
- `edges[]` `{source,target,relation,weight}`
- `layoutMeta`

### `simulations`
- `paperId`
- `industry`
- `scenarioTitle`
- `assumptions[]`
- `modelType` (`narrative`, `canvas`, `agent-grid`)
- `payload`

### `blogs`
- `slug`, `title`
- `paperRefs[]`
- `summary`
- `roadmapId`
- `bodyMarkdown`
- `citations[]`

### `roadmaps`
- `topic`
- `milestones[]` `{year,era,label,evidencePaperId,confidence}`
- `projections[]` `{year,prediction,rationale,evidence[]}`

### `jobs`
- `type` (`ingest`, `daily-agent-run`, `video-render`)
- `status`, `progress`
- `logs[]`
- `startedAt`, `endedAt`

---

## 3.4 Multi-Agent Design (LangChain OSS)

## Agent Team
1. **Scout Agent**: fetch latest open-access papers by topics
2. **Parser Agent**: normalize PDF/XML/metadata via Docling
3. **Explainer Agent**: summarize + concept extraction + hard idea simplification
4. **Graph Agent**: build hierarchical concept graph + relations
5. **UseCase Agent**: derive industry use cases + simulation candidates
6. **Blogger Agent**: produce evidence-cited blog + narrative
7. **Roadmap Agent**: construct timeline with historical + future projections
8. **FactCheck Agent**: validates claims against source chunks
9. **Publisher Agent**: stores content + publishes status

### Orchestration Pattern
- Use a LangChain graph/state machine:
  - shared state: `paper_id`, `chunks`, `entities`, `citations`
  - each agent appends structured outputs
  - gating node requires fact-check pass before publish

---

## 4) OpenAI Prompt Templates (Production-Ready)

## 4.1 Research Summarizer

```text
SYSTEM:
You are ResearchVista's scientific summarizer. Produce an accurate, non-hallucinated analysis using ONLY the provided paper content. If uncertain, explicitly mark uncertainty.

USER:
Given this parsed paper content:
{{paper_markdown_or_chunks}}

Tasks:
1) Provide a concise abstract (120-180 words)
2) Extract top 10 core concepts
3) Explain 5 difficult ideas in simple language for advanced undergrads
4) Identify equations/mechanisms that drive the method
5) Output JSON with keys: abstract, concepts, hard_ideas, mechanisms, confidence_notes
```

## 4.2 Knowledge Graph Builder

```text
SYSTEM:
You are a knowledge graph architect for scientific papers.

USER:
Input summary + extracted concepts:
{{summary_json}}

Generate a hierarchical graph JSON:
- nodes: id, label, type(main|sub|method|dataset|result|usecase), parentId(optional), importance(1-5)
- edges: source, target, relation(depends_on|extends|evaluates|enables|contrasts)
- Include 3 zoom levels:
  L1 high-level nodes only
  L2 concept expansion
  L3 detailed method/results nodes
Return strict JSON only.
```

## 4.3 Industry Use-Case Derivation

```text
SYSTEM:
You are an AI strategy consultant focused on practical deployment.

USER:
Paper analysis:
{{paper_analysis_json}}
Industries:
{{industries_list}}

For each industry generate:
- 5 concrete use cases
- feasibility score (0-100)
- required data/resources
- implementation risk
- 6/12/24 month adoption path
Output strict JSON.
```

## 4.4 Simulation Script Generator

```text
SYSTEM:
You design interactive simulations from research insights.

USER:
Use case:
{{use_case_json}}

Create:
1) simulation objective
2) actors, state variables, rules
3) user controls (including zoom/pan detail levels)
4) expected outcomes and metrics
5) return JS-friendly config JSON for a canvas/graph simulation
```

## 4.5 Blog + Roadmap Writer

```text
SYSTEM:
You are ResearchVista's editorial AI. Write compelling but evidence-grounded blog posts.
Always cite source papers by title, year, and link. Distinguish facts vs projections.

USER:
Current paper set:
{{recent_papers_json}}
Historical papers:
{{historical_papers_json}}
Topic:
{{topic}}

Produce:
- Blog title + subtitle
- 100-word executive summary
- Main sections (present state, inflection points, future scenarios)
- Roadmap table: year, milestone, evidence, confidence
- "100 years back" context section with historical citations
- "Next decade" scenarios with uncertainty labels
Return markdown + roadmap JSON.
```

## 4.6 Fact-Checking Prompt

```text
SYSTEM:
You are a strict verifier. You may only approve claims directly supported by provided evidence.

USER:
Claims:
{{claims_json}}
Evidence chunks:
{{chunked_source_text_with_ids}}

Return JSON:
- approved_claims[] with evidence_chunk_ids
- rejected_claims[] with reason
- needs_human_review[]
```

---

## 5) Sample Code Snippets

## 5.1 Next.js Upload + Progress UI (`app/upload/page.tsx`)

```tsx
'use client';

import { useState } from 'react';
import { motion } from 'framer-motion';

export default function UploadPage() {
  const [value, setValue] = useState('');
  const [jobId, setJobId] = useState<string | null>(null);
  const [progress, setProgress] = useState(0);
  const [status, setStatus] = useState('Idle');

  async function handleIngest() {
    setStatus('Submitting...');
    const res = await fetch('/api/papers/ingest', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ sourceType: 'url', value }),
    });
    const data = await res.json();
    setJobId(data.jobId);
    setStatus('Agents started...');

    const interval = setInterval(async () => {
      const j = await fetch(`/api/jobs/${data.jobId}`).then(r => r.json());
      setProgress(j.progress || 0);
      setStatus(j.status || 'Running');
      if (j.status === 'completed' || j.status === 'failed') clearInterval(interval);
    }, 1500);
  }

  return (
    <main className="min-h-screen bg-gradient-to-b from-[#05070f] to-[#0b1020] text-white p-8">
      <motion.h1
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        className="text-4xl font-bold bg-clip-text text-transparent bg-gradient-to-r from-cyan-300 to-fuchsia-400"
      >
        Upload Open Research
      </motion.h1>

      <div className="mt-8 rounded-2xl border border-cyan-500/30 p-6 backdrop-blur-md bg-white/5">
        <input
          value={value}
          onChange={(e) => setValue(e.target.value)}
          placeholder="Paste arXiv/CORE URL..."
          className="w-full p-3 rounded-xl bg-black/40 border border-cyan-400/40"
        />
        <button
          onClick={handleIngest}
          className="mt-4 px-5 py-3 rounded-xl bg-gradient-to-r from-cyan-500 to-purple-500 hover:scale-[1.02] transition"
        >
          Start AI Pipeline
        </button>

        <div className="mt-6">
          <p className="text-sm text-cyan-200">Status: {status}</p>
          <div className="mt-2 h-3 w-full rounded bg-white/10 overflow-hidden">
            <div style={{ width: `${progress}%` }} className="h-full bg-gradient-to-r from-cyan-400 to-fuchsia-400" />
          </div>
          {jobId && <p className="mt-2 text-xs text-white/60">Job: {jobId}</p>}
        </div>
      </div>
    </main>
  );
}
```

## 5.2 FastAPI Ingestion Endpoint (`api/routes/papers.py`)

```python
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel
from services.open_access import validate_open_access
from services.jobs import enqueue_ingestion_job

router = APIRouter(prefix="/api/papers", tags=["papers"])

class IngestRequest(BaseModel):
    sourceType: str
    value: str

@router.post("/ingest")
async def ingest_paper(payload: IngestRequest):
    is_open = await validate_open_access(payload.sourceType, payload.value)
    if not is_open:
        raise HTTPException(status_code=400, detail="Only open-access papers are supported")

    job_id = await enqueue_ingestion_job(payload.model_dump())
    return {"jobId": job_id, "status": "queued"}
```

## 5.3 Docling Parse Worker (`workers/docling_worker.py`)

```python
from docling.document_converter import DocumentConverter
from services.storage import save_json

converter = DocumentConverter()

def parse_pdf_to_structured_json(pdf_path: str, paper_id: str):
    result = converter.convert(pdf_path)
    doc = result.document

    payload = {
        "markdown": doc.export_to_markdown(),
        "json": doc.export_to_dict(),
        "tables": [t.export_to_dataframe().to_dict() for t in doc.tables],
    }
    save_json(f"papers/{paper_id}/docling.json", payload)
    return payload
```

## 5.4 Manim Video Generator (`workers/manim_scene_gen.py`)

```python
from manim import *

class PaperExplainer(Scene):
    def construct(self):
        title = Text("Agentic AI: Core Loop", font_size=48)
        self.play(Write(title))
        self.wait(0.6)

        loop = VGroup(
            Circle(radius=1.0, color=BLUE),
            Text("Plan", font_size=28).move_to(UP*1.6),
            Text("Act", font_size=28).move_to(RIGHT*2),
            Text("Observe", font_size=28).move_to(DOWN*1.6),
            Text("Reflect", font_size=28).move_to(LEFT*2),
        )

        self.play(FadeOut(title), Create(loop[0]))
        for node in loop[1:]:
            self.play(FadeIn(node, shift=0.2*UP), run_time=0.4)
        self.wait(1)
```

## 5.5 LangChain Agent Orchestrator (Python sketch)

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict

class PipelineState(TypedDict):
    paper_id: str
    parsed_chunks: list
    summary: dict
    graph: dict
    blog: str


def parse_node(state: PipelineState):
    # call Docling + chunking
    return {**state, "parsed_chunks": ["..."]}


def summarize_node(state: PipelineState):
    # call OpenAI for summaries
    return {**state, "summary": {"abstract": "..."}}


def graph_node(state: PipelineState):
    # call OpenAI graph generation prompt
    return {**state, "graph": {"nodes": [], "edges": []}}


def blog_node(state: PipelineState):
    return {**state, "blog": "# Future of Agentic AI..."}


workflow = StateGraph(PipelineState)
workflow.add_node("parse", parse_node)
workflow.add_node("summarize", summarize_node)
workflow.add_node("graph", graph_node)
workflow.add_node("blog", blog_node)
workflow.set_entry_point("parse")
workflow.add_edge("parse", "summarize")
workflow.add_edge("summarize", "graph")
workflow.add_edge("graph", "blog")
workflow.add_edge("blog", END)
app = workflow.compile()
```

## 5.6 Zoomable Graph Component (React Flow)

```tsx
'use client';

import ReactFlow, { Background, Controls, MiniMap } from 'reactflow';
import 'reactflow/dist/style.css';

export default function ConceptGraph({ nodes, edges }: { nodes: any[]; edges: any[] }) {
  return (
    <div className="h-[700px] w-full rounded-2xl border border-cyan-500/30 bg-black/30">
      <ReactFlow
        nodes={nodes}
        edges={edges}
        fitView
        minZoom={0.2}
        maxZoom={3.5}
        panOnDrag
        zoomOnScroll
        zoomOnPinch
        zoomOnDoubleClick
      >
        <MiniMap />
        <Controls />
        <Background />
      </ReactFlow>
    </div>
  );
}
```

---

## 6) Build Guide (Step-by-Step)

## Phase 1 — MVP (2–4 weeks)
1. Scaffold Next.js + FastAPI mono-repo
2. Implement paper ingestion endpoint + open-access validation
3. Integrate Docling parse pipeline
4. Add OpenAI summary + concept extraction
5. Build basic scrollytelling page (text + graph)
6. Save outputs to MongoDB
7. Add first blog generator endpoint

## Phase 2 — Advanced Visuals (3–6 weeks)
1. Add React Flow/Cytoscape advanced interactions
2. Add Three.js 3D concept orbit mode
3. Integrate Manim render pipeline + video serving
4. Implement section-based animation timeline (scroll syncing)
5. Add simulation view with industry presets

## Phase 3 — Autonomous Agent Team (4–8 weeks)
1. Set daily cron for scout agent (arXiv/CORE)
2. Build multi-agent LangChain graph
3. Add historical ingestion from DOAJ/Zenodo/LOC datasets
4. Enable blog auto-publish workflow with fact-check gate
5. Add notification system for new posts

## Phase 4 — Productization
1. Add auth (NextAuth)
2. Team workspaces + saved collections
3. Rate-limits + caching + observability
4. CI/CD + staged deployment

---

## 7) Integration Details

### Open-access Validation Strategy
- Check source domain and API metadata
- Require license/open-access flags where possible
- Reject closed PDFs or inaccessible documents

### Citation Integrity
- Every generated section stores citation IDs
- Render inline citations in blogs/roadmaps
- Fact-check agent blocks unsupported claims

### Caching
- Cache parsed doc + summary by DOI/arXiv id hash
- Cache prompt outputs to reduce API spend

### Rate-Limit Handling
- exponential backoff
- job queue retries
- dead-letter queue for failed tasks

---

## 8) Deployment Blueprint (Free-Tier Friendly)

### Option A (Recommended)
- Frontend: Vercel (Next.js)
- Backend: Render/Railway (FastAPI)
- MongoDB Atlas free tier
- Redis: Upstash free tier
- Object storage: Cloudflare R2 free tier thresholds

### Option B
- Netlify frontend + Fly.io backend + Mongo Atlas

### Docker Strategy
- `frontend` container
- `api` container
- `worker` container (Docling/Manim/LangChain jobs)
- `scheduler` container (daily agents)

---

## 9) Testing + Scaling Tips

### Testing
- Unit tests: parsing, prompt output schema validation
- Integration tests: ingest -> parse -> summarize -> store
- E2E tests: upload URL and verify graph/blog appears
- Golden tests for prompt templates and JSON schemas

### Quality Guardrails
- Strict JSON schema validation for LLM outputs
- Automatic citation checks before publish
- Confidence scoring + uncertainty labels

### Scaling
- Move heavy tasks (video rendering, big PDF parsing) to async workers
- Add sharded Mongo collections for papers/blogs
- precompute graph layouts for faster frontend load
- CDN cache rendered animations and graph snapshots

---

## 10) Suggested Iterations from User Feedback

1. **Personalized Lenses**: beginner vs expert explainers
2. **Interactive Tutor Mode**: ask questions to a paper-specific assistant
3. **Collaborative Graph Editing**: allow user annotations on nodes
4. **Dataset/Code Linker**: auto-detect GitHub repos and benchmark datasets
5. **Roadmap Comparator**: compare two topics side-by-side (e.g., agentic AI vs robotics)

---

## 11) Naming Recommendation

- **ResearchVista** (broad, academic + industry)
- **AIVista** (AI-heavy focus)
- **NeuroScope** (futuristic, less descriptive)

**Best choice:** keep **ResearchVista** as primary brand, use **AIVista** as an AI insights module.
