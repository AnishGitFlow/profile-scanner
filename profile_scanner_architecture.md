# ProfileScanner — Architecture & Code Logic Explanation

This document provides a comprehensive walkthrough of the **ProfileScanner** codebase, explaining its architecture, state management, real-time search pipeline, AI logic, and rendering mechanisms.

---

## 🏛️ System Architecture

ProfileScanner is designed as a high-performance, enterprise-grade, standalone **Single Page Application (SPA)** written in a single HTML file (`index.html`). By relying entirely on client-side logic and CDNs, it eliminates the need for a backend server or complex build tools.

### 🛠️ Technology Stack
1. **Core Runtime**: React 18 & ReactDOM loaded via ESM CDN (`https://esm.sh`).
2. **Styling**: Tailwind CSS (CDN-loaded) combined with high-end Vanilla CSS for premium micro-animations (radar sweep, pulsing rings, float patterns, glassmorphism).
3. **Icons**: `lucide-react` dynamically imported.
4. **PDF Generator**: `jsPDF` for client-side PDF generation.
5. **APIs**:
   - **Tavily API**: Real-time advanced web search and information retrieval.
   - **OpenRouter API**: Aggregates LLM access to perform identity resolution and profile enrichment using a list of fallbacks (`gpt-oss-120b:free`, `deepseek-v4-flash:free`, `glm-4.5-air:free`, `mistral-7b-instruct:free`, `meta-llama/llama-3-8b-instruct:free`).

---

## 🔄 State & Configuration Management

API keys and application state are maintained strictly inside the user's browser, maximizing security and privacy.

* **API Keys Storage**: OpenRouter (`ps_or_key`) and Tavily (`ps_tv_key`) keys are persisted in browser `localStorage` and managed by the React state `apiKeys`.
* **Theme Settings**: Persisted as `ps_theme` (`dark` or `light`). Setting it modifies the `data-theme` attribute on the root HTML element, prompting Tailwind and custom CSS variables to toggle instantly.
* **Component-Level Cache**: A runtime cache (`with Map()`) stores web searches (`tavily:${query}`) with a 5-minute TTL to prevent duplicate API billing when navigating or adjusting selections.

---

## 🚀 The Data Ingestion & AI Pipeline

When a user initiates a scan for a Person or Company, ProfileScanner runs a highly robust, multi-stage pipeline:

```mermaid
graph TD
    A[User inputs Query & Company] --> B{Choose Search Mode}
    B -- Person --> C[Build Person Queries - 12 variations]
    B -- Company --> D[Build Company Queries - 12 variations]
    C --> E[Parallel Search via Tavily]
    D --> E
    E --> F[Deduplicate Search Results]
    F --> G{Is Mode Person?}
    G -- Yes --> H[Identity Disambiguation Call - OpenRouter]
    H --> I{Multiple Candidates?}
    I -- Yes --> J[Show Candidate Selector UI]
    I -- No / Selection Made --> K[Run Full Profile Enrichment - OpenRouter]
    G -- No --> K
    K --> L[Validate & Parse JSON Schema]
    L --> M[Render Interactive Dashboard]
```

### 1. Dynamic Query Generation
Instead of doing a single basic search, the app generates **12 distinct, hyper-targeted queries** to exhaustively cover the target:
* **For Persons**: Searches LinkedIn, Twitter/X, career background, speeches, board affiliations, controversy, publications, recent 2024/2025 updates, and Github portfolios.
* **For Companies**: Searches funding rounds, leadership teams, news releases, lawsuits/controversies, glassdoor ratings, and financial results.

### 2. Parallel Search & Deduplication
* The queries are processed concurrently in batches of 3 using `parallelSearch` to respect Tavily API rates.
* Search results are passed through `deduplicateResults()`, which acts as an identity filter by checking for identical URL domains and normalized titles.

### 3. Identity Disambiguation (Person Mode Only)
If searching for a generic name (e.g., "John Doe"), search results will contain multiple people. ProfileScanner implements a specialized AI agent step:
* **Identity Resolution**: Invokes OpenRouter with `buildIdentityPrompt()` containing the search snippets.
* The LLM identifies distinct individuals, lists their distinguishing factors, location, role, and estimates a match confidence.
* If multiple candidates are found, the UI stops and triggers the `CandidateSelector` allowing the user to select the exact individual.

### 4. Deep Profile Analysis & Schema Parsing
Once the identity is unique, the system triggers a comprehensive analysis prompt (`buildProfilePrompt`). This prompt instructs the LLM to act as a relationship intelligence analyst and output a strictly typed, large JSON object including:
* **Meeting Brief**: Headline, agenda suggestions, things to avoid, opening lines.
* **Relationship Intelligence**: Mutual industries, overlapping topics, strategic conversation bridges, warm introduction paths, and data points for a network graph.
* **Chronological Timeline**: Career trajectory, roles, educational milestones, and key metrics.
* **Communication Style**: Inferred tone, social presence, messaging response styles, and preferred outreach channels.
* **Source Quality Audit**: Coverage assessments, link verification, and confidence breakdown.

---

## 🎨 Core React Components & Visual Features

### 1. `ScanOverlay`
An immersive loading screen containing:
* A rotating **SVG radar sweep** utilizing CSS conic gradients.
* **Pulsing sonar rings** mapping dynamic signals.
* An active **progress indicator** that moves smoothly along stages (0% to 100%).
* Real-time rolling status messages explaining the current processing step (e.g., "📡 Mapping professional signals...", "🧠 Running AI analysis models...").

### 2. `RelationshipGraph`
One of the most complex visual aspects, it constructs an interactive node-edge map representing professional connections.
* **Deterministic Radial Layout**: The "Subject" node is positioned at the absolute center of the SVG block. Secondary nodes (companies, skills, industries, events) are positioned on two separate concentric orbital rings based on their relevance (`size` property).
* **SVG Math**: Calculates coordinates dynamically based on ring layout:
  $$\Delta x = r \cdot \cos(\theta), \quad \Delta y = r \cdot \sin(\theta)$$
* **Hover Highlights**: Mouse-enter triggers size scaling (`transform: scale(1.12)`) and activates drop-shadow filters utilizing CSS variables (`var(--accent-glow)`).

### 3. `Timeline`
Draws a sleek chronological timeline representing professional history.
* Events are sorted in reverse chronological order.
* Colors denote event types (e.g., career milestones are cyan, academic degrees are purple, events/acquisitions are amber).
* If a metric impact exists (e.g., "2x revenue growth"), it displays in a green success pill.

### 4. `PDF Generation` (`handleExportPDF`)
Performs client-side vector document rendering using the `jsPDF` library.
* Reads parsed React state (`profile`) directly.
* Configures custom pages, sets up margins, calculates vertical spacing (`y`), and wraps long paragraphs into standard block bounds via `doc.splitTextToSize()`.
* Generates headers, color accents, confidence scoring tables, and adds page numbers dynamically.
