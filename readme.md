# PlanAI ✍️

An agentic **blog writing assistant** powered by LangGraph that takes a topic and autonomously plans, researches, writes, and illustrates a complete blog post — with a Streamlit UI for interactive generation and review.

---

## How It Works

PlanAI uses a multi-node LangGraph pipeline with parallel section writing:

```
Topic Input
    │
    ▼
 Router ──── decides if web research is needed
    │
    ├── [needs research] ──► Research (Tavily web search + evidence synthesis)
    │
    └── [no research needed] ──┐
                               ▼
                        Orchestrator (builds structured blog Plan)
                               │
                    ┌──────────┴──────────┐
                    ▼          ▼          ▼
                Worker      Worker     Worker   (parallel section writers)
                    └──────────┬──────────┘
                               ▼
                     Reducer Subgraph
                       ├── merge_content
                       ├── decide_images
                       └── generate_and_place_images (Gemini)
                               │
                               ▼
                        Final Blog (Markdown + images)
```

---

## Features

- 🧭 **Smart Router** — Automatically classifies topics as `closed_book`, `hybrid`, or `open_book` and sets the research strategy accordingly
- 🔎 **Web Research** — Uses Tavily to fetch and synthesize real-time evidence for news-heavy or data-driven topics
- 🧩 **Structured Planning** — Generates a detailed `Plan` with per-section task specs (word targets, tags, code/citation flags)
- ⚡ **Parallel Writing** — Sections are written concurrently via LangGraph's `Send` API for faster generation
- 🖼️ **AI Image Generation** — Automatically decides where diagrams would help and generates them using Gemini (`gemini-2.5-flash-image`)
- 📦 **Export** — Download the blog as Markdown or a ZIP bundle (markdown + images)
- 📂 **Past Blogs** — Browse and reload previously generated `.md` files from the sidebar

---

## Tech Stack

| Layer | Technology |
|---|---|
| LLM | OpenAI `gpt-4.1-mini` |
| Orchestration | LangGraph (StateGraph + Send API) |
| Web Research | Tavily (`langchain-community`) |
| Image Generation | Google Gemini (`gemini-2.5-flash-image`) |
| Data Validation | Pydantic v2 |
| Frontend | Streamlit |

---

## Project Structure

```
.
├── PlanAI_backend.py       # LangGraph graph: router, research, orchestrator, workers, reducer
├── PlanAI_frontend.py      # Streamlit UI: generation form, tabs, markdown preview, downloads
├── requirements.txt        # Python dependencies
├── images/                 # AI-generated images (auto-created at runtime)
└── .env                    # Environment variables (not committed)
```

> **Note:** Generated blog `.md` files are saved to the current working directory. The sidebar lists them automatically.

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/planai.git
cd planai
```

### 2. Set up a virtual environment

```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here      # Optional — needed for research modes
GOOGLE_API_KEY=your_google_api_key_here      # Optional — needed for image generation
```

> If `TAVILY_API_KEY` is not set, research nodes are skipped and the agent falls back to `closed_book` mode.  
> If `GOOGLE_API_KEY` is not set, image generation is skipped and a fallback note is inserted in the markdown.

### 5. Run the app

```bash
streamlit run PlanAI_frontend.py
```

The app will open at `http://localhost:8501`.

---

## Usage

### Generate a Blog
1. Enter a topic in the **Topic** text area in the sidebar.
2. Set the **As-of date** (used to anchor recency for research).
3. Click **🚀 Generate Blog**.

The app streams live progress through each graph node and displays a real-time JSON summary.

### Tabs

| Tab | Contents |
|---|---|
| 🧩 Plan | Structured blog plan — title, audience, tone, section task table |
| 🔎 Evidence | Web sources retrieved during research (hybrid/open_book modes) |
| 📝 Markdown Preview | Rendered blog with inline images and download buttons |
| 🖼️ Images | Image generation specs and previews; download as ZIP |
| 🧾 Logs | Raw LangGraph event stream for debugging |

### Past Blogs
Previously generated `.md` files in the working directory appear in the sidebar under **Past blogs**. Click any entry to load it into the preview tab.

---

## Blog Modes

The router classifies each topic into one of three modes:

| Mode | When used | Research | Recency window |
|---|---|---|---|
| `closed_book` | Evergreen concepts | ❌ | — |
| `hybrid` | Mix of evergreen + recent tools/models | ✅ | ~45 days |
| `open_book` | Breaking news, weekly roundups, pricing/policy | ✅ | 7 days |

---

## Blog Kinds

The orchestrator can produce five types of blog posts:

- `explainer` — Concept breakdowns for a target audience
- `tutorial` — Step-by-step how-to guides
- `news_roundup` — Curated recent developments with citations
- `comparison` — Side-by-side analysis of options/tools
- `system_design` — Architecture deep-dives

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | ✅ Yes | Powers the LLM (planning, writing, routing) |
| `TAVILY_API_KEY` | ⚠️ Optional | Enables web research in hybrid/open_book modes |
| `GOOGLE_API_KEY` | ⚠️ Optional | Enables AI image generation via Gemini |

---

## Known Limitations

- Generated `.md` files and the `images/` folder are saved to the **current working directory**. For production, configure explicit output paths.
- Image generation uses `gemini-2.5-flash-image`; availability depends on your Google API quota.
- Parallel worker execution speed depends on OpenAI API rate limits.
- The frontend imports the backend as `bwa_backend` — rename the backend file accordingly or update the import in `PlanAI_frontend.py`.

---

## License

MIT License. See [LICENSE](LICENSE) for details.