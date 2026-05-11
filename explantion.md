# Thumbnail Generation System — End-to-End Wireframe & Integration Guide

## System Overview

A CMS module where designers generate AI-powered thumbnails for Hindi edutainment video episodes. The system uses a **generic model adapter pattern** so any LLM (for prompts) and any image generation API (for thumbnails) can be plugged in.

---

## Architecture at a Glance

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────────┐
│  CMS Frontend│────▶│  Backend API      │────▶│  Model Adapter Layer │
│  (React SPA) │◀────│  (Node/Python)    │◀────│                      │
└──────────────┘     └──────────────────┘     │  ┌─────────────────┐ │
                            │                  │  │ Prompt LLM      │ │
                            │                  │  │ (Claude/GPT/    │ │
                     ┌──────┴──────┐           │  │  Gemini/etc.)   │ │
                     │  Database   │           │  └─────────────────┘ │
                     │  (Postgres) │           │  ┌─────────────────┐ │
                     └─────────────┘           │  │ Image Gen       │ │
                                               │  │ (NanoBanana/    │ │
                                               │  │  Gemini3/DALL-E/│ │
                                               │  │  Midjourney)    │ │
                                               │  └─────────────────┘ │
                                               └──────────────────────┘
```

---

## Database Schema

```sql
-- Episodes table (already exists in CMS, add thumbnail fields)
ALTER TABLE episodes ADD COLUMN thumbnail_status VARCHAR(20) DEFAULT 'available';
-- available | in_progress | prompts_ready | images_generating | submitted | approved | rejected
ALTER TABLE episodes ADD COLUMN thumbnail_claimed_by UUID REFERENCES designers(id);
ALTER TABLE episodes ADD COLUMN thumbnail_claimed_at TIMESTAMPTZ;

-- Prompt generation results (1 per episode)
CREATE TABLE thumbnail_prompt_sets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    episode_id      UUID NOT NULL REFERENCES episodes(id),
    designer_id     UUID NOT NULL REFERENCES designers(id),
    designer_note   TEXT,                    -- optional creative note
    title_raw       TEXT NOT NULL,
    title_normalized TEXT NOT NULL,
    keywords        TEXT[] NOT NULL,          -- e.g. {"FD", "SIP"}
    mood_boards     JSONB NOT NULL,           -- array of 4 mood board objects
    model_provider  VARCHAR(50) NOT NULL,     -- 'claude', 'openai', 'gemini'
    model_name      VARCHAR(100) NOT NULL,    -- 'claude-sonnet-4-20250514'
    generation_time_ms INTEGER,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Individual prompts (4 per set)
CREATE TABLE thumbnail_prompts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prompt_set_id   UUID NOT NULL REFERENCES thumbnail_prompt_sets(id) ON DELETE CASCADE,
    slot            INTEGER NOT NULL CHECK (slot BETWEEN 1 AND 4),
    type            VARCHAR(20) NOT NULL,     -- human | object | free_creative | movie_poster
    prompt_text     TEXT NOT NULL,             -- the full prompt to send to image gen
    mood_board_index INTEGER NOT NULL,
    mood_summary    TEXT,
    reasoning       TEXT,
    status          VARCHAR(20) DEFAULT 'draft',  -- draft | image_generating | image_ready | submitted | approved | rejected
    submitted_at    TIMESTAMPTZ,
    reviewed_at     TIMESTAMPTZ,
    reviewed_by     UUID REFERENCES designers(id),
    review_note     TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(prompt_set_id, slot)
);

-- Generated images (1+ per prompt, supports regen)
CREATE TABLE thumbnail_images (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prompt_id       UUID NOT NULL REFERENCES thumbnail_prompts(id) ON DELETE CASCADE,
    image_url       TEXT NOT NULL,             -- S3/CDN URL
    image_provider  VARCHAR(50) NOT NULL,      -- 'nano_banana', 'gemini3', 'dalle3', 'midjourney'
    image_model     VARCHAR(100),              -- 'gemini-3-pro-image'
    width           INTEGER,
    height          INTEGER,
    generation_time_ms INTEGER,
    is_current      BOOLEAN DEFAULT TRUE,      -- latest gen = true, old gens = false
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

---

## Generic Model Adapter Pattern

### Why Generic?

The system should work with ANY prompt LLM and ANY image generation API. This is achieved through an adapter interface.

### Prompt Generation Adapter

```typescript
// src/adapters/prompt-llm/types.ts

interface PromptGenerationInput {
    title: string;
    script?: string;
    category: string;
    my_idea?: string;
}

interface PromptGenerationOutput {
    title_raw: string;
    title_normalized: string;
    keywords: string[];
    mood_boards: MoodBoard[];    // exactly 4
    prompts: PromptResult[];     // exactly 4
}

interface MoodBoard {
    index: number;               // 1-4
    one_line_summary: string;
    palette: { hero_hex: string; secondary_hex: string; accent_hex: string };
    lighting: string;
    time_of_day: string;
    film_stock: string;
    emotional_register: string;
    audience_anchor: string;
}

interface PromptResult {
    slot: number;                // 1-4
    type: 'human' | 'object' | 'free_creative' | 'movie_poster';
    prompt: string;              // 500-2000 chars scene description
    mood_board_index: number;
    mood_summary: string;
    reasoning: string;
}

// Adapter interface — implement for each LLM provider
interface PromptLLMAdapter {
    readonly provider: string;   // 'claude' | 'openai' | 'gemini'
    readonly model: string;      // 'claude-sonnet-4-20250514'

    generate(
        input: PromptGenerationInput,
        systemPrompt: string,     // the full PROMPT_GENERATION_AGENT.md + resources
        options?: { temperature?: number; maxTokens?: number }
    ): Promise<PromptGenerationOutput>;
}
```

### Image Generation Adapter

```typescript
// src/adapters/image-gen/types.ts

interface ImageGenerationInput {
    prompt: string;              // the full prompt text from thumbnail_prompts.prompt_text
    width?: number;              // default 600
    height?: number;             // default 800
    format?: 'png' | 'jpeg' | 'webp';
}

interface ImageGenerationOutput {
    image_url: string;           // URL or base64
    image_data?: Buffer;         // raw bytes if URL not available
    width: number;
    height: number;
    generation_time_ms: number;
    provider_metadata?: Record<string, any>;  // any extra data from the provider
}

// Adapter interface — implement for each image gen provider
interface ImageGenAdapter {
    readonly provider: string;   // 'nano_banana' | 'gemini3' | 'dalle3' | 'midjourney'
    readonly model: string;      // 'gemini-3-pro-image'

    generate(input: ImageGenerationInput): Promise<ImageGenerationOutput>;

    // Some providers support async generation (Midjourney)
    supportsAsync(): boolean;
    pollStatus?(jobId: string): Promise<{ status: string; result?: ImageGenerationOutput }>;
}
```

### Example Adapter Implementations

```typescript
// src/adapters/prompt-llm/claude-adapter.ts
class ClaudePromptAdapter implements PromptLLMAdapter {
    provider = 'claude';
    model = 'claude-sonnet-4-20250514';

    async generate(input, systemPrompt, options) {
        const res = await fetch('https://api.anthropic.com/v1/messages', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'x-api-key': process.env.ANTHROPIC_API_KEY,
                'anthropic-version': '2023-06-01',
            },
            body: JSON.stringify({
                model: this.model,
                max_tokens: options?.maxTokens || 8000,
                temperature: options?.temperature || 0.8,
                system: systemPrompt,
                messages: [{ role: 'user', content: JSON.stringify(input) }],
            }),
        });
        const data = await res.json();
        const text = data.content.map(c => c.text || '').join('');
        return JSON.parse(text.replace(/```json|```/g, '').trim());
    }
}

// src/adapters/prompt-llm/openai-adapter.ts
class OpenAIPromptAdapter implements PromptLLMAdapter {
    provider = 'openai';
    model = 'gpt-4o';

    async generate(input, systemPrompt, options) {
        const res = await fetch('https://api.openai.com/v1/chat/completions', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`,
            },
            body: JSON.stringify({
                model: this.model,
                max_tokens: options?.maxTokens || 8000,
                temperature: options?.temperature || 0.8,
                response_format: { type: 'json_object' },
                messages: [
                    { role: 'system', content: systemPrompt },
                    { role: 'user', content: JSON.stringify(input) },
                ],
            }),
        });
        const data = await res.json();
        return JSON.parse(data.choices[0].message.content);
    }
}

// src/adapters/image-gen/nano-banana-adapter.ts
class NanoBananaAdapter implements ImageGenAdapter {
    provider = 'nano_banana';
    model = 'gemini-3-pro-image';

    async generate(input) {
        const start = Date.now();
        const res = await fetch(process.env.NANO_BANANA_ENDPOINT, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Authorization': `Bearer ${process.env.NANO_BANANA_API_KEY}`,
            },
            body: JSON.stringify({
                prompt: input.prompt,
                width: input.width || 600,
                height: input.height || 800,
            }),
        });
        const data = await res.json();
        return {
            image_url: data.url || data.image_url,
            width: input.width || 600,
            height: input.height || 800,
            generation_time_ms: Date.now() - start,
        };
    }

    supportsAsync() { return false; }
}
```

### Adapter Registry (factory pattern)

```typescript
// src/adapters/registry.ts

const promptAdapters: Record<string, PromptLLMAdapter> = {
    claude: new ClaudePromptAdapter(),
    openai: new OpenAIPromptAdapter(),
    // gemini: new GeminiPromptAdapter(),  ← add as needed
};

const imageAdapters: Record<string, ImageGenAdapter> = {
    nano_banana: new NanoBananaAdapter(),
    // dalle3: new DalleAdapter(),
    // midjourney: new MidjourneyAdapter(),
};

// Read from env or config
const activePromptAdapter = promptAdapters[process.env.PROMPT_LLM_PROVIDER || 'claude'];
const activeImageAdapter = imageAdapters[process.env.IMAGE_GEN_PROVIDER || 'nano_banana'];

export { activePromptAdapter, activeImageAdapter };
```

---

## Backend API Endpoints

### Episode Queue

```
GET    /api/thumbnails/queue
       → Returns episodes grouped by status (available, in_progress, submitted, approved)
       → Filters: ?status=available&designer_id=xxx

POST   /api/thumbnails/episodes/:id/claim
       → Claims episode for the authenticated designer
       → Returns 409 if already claimed

POST   /api/thumbnails/episodes/:id/release
       → Releases a claimed episode back to available

GET    /api/thumbnails/episodes/:id
       → Full episode detail with script, prompt set, images
```

### Prompt Generation

```
POST   /api/thumbnails/episodes/:id/generate-prompts
       Body: { designer_note?: string }
       → Calls activePromptAdapter.generate()
       → Stores result in thumbnail_prompt_sets + thumbnail_prompts
       → Updates episode status to 'prompts_ready'
       → Returns the full prompt set with mood boards

POST   /api/thumbnails/episodes/:id/regenerate-prompts
       Body: { designer_note?: string }
       → Deletes existing prompt_set + images, re-generates
       → Resets all prompt statuses to 'draft'
```

### Image Generation (per-prompt)

```
POST   /api/thumbnails/prompts/:promptId/generate-image
       → Calls activeImageAdapter.generate() with prompt_text
       → Uploads result to S3/CDN
       → Stores in thumbnail_images (is_current = true, old = false)
       → Updates prompt status to 'image_ready'
       → Returns { image_url, generation_time_ms }

POST   /api/thumbnails/prompts/:promptId/regenerate-image
       → Same as above, marks old images as is_current = false

POST   /api/thumbnails/episodes/:id/generate-all-images
       → Fires all 4 image generations in parallel
       → Returns array of results
```

### Per-Prompt Submission

```
POST   /api/thumbnails/prompts/:promptId/submit
       → Sets prompt status = 'submitted', submitted_at = now()
       → If ALL 4 prompts for this episode are submitted →
         auto-updates episode.thumbnail_status = 'submitted'

POST   /api/thumbnails/prompts/:promptId/approve   (admin only)
       → Sets status = 'approved', reviewed_by, reviewed_at

POST   /api/thumbnails/prompts/:promptId/reject    (admin only)
       → Sets status = 'rejected', review_note
       → Episode goes back to designer's active work
```

---

## End-to-End Flow — Step by Step

### PHASE 0: Content Pipeline (before designer)

```
Creator uploads script → Reviewer approves transcript
→ System sets episode.transcript_status = 'approved'
→ Episode appears in thumbnail queue with status = 'available'
```

### PHASE 1: Designer Claims Episode

```
SCREEN: Thumbnail Queue (Kanban View)

  ┌─── My Active Work ──┬─── Available ────────┬─── Submitted ──┬─── Approved ──┐
  │                      │                      │                │               │
  │  (empty)             │  ┌────────────────┐  │  (cards here)  │  (cards here) │
  │                      │  │ Ep 1            │  │                │               │
  │                      │  │ "FD aur SIP..." │  │                │               │
  │                      │  │ Stock Markets   │  │                │               │
  │                      │  │ by creator_11   │  │                │               │
  │                      │  │ ┌──────────┐    │  │                │               │
  │                      │  │ │🎨 Claim  │    │  │                │               │
  │                      │  │ └──────────┘    │  │                │               │
  │                      │  └────────────────┘  │                │               │
  └──────────────────────┴──────────────────────┴────────────────┴───────────────┘

  API: POST /api/thumbnails/episodes/ep-001/claim
  → episode.thumbnail_status = 'in_progress'
  → episode.thumbnail_claimed_by = designer.id
  → Card moves from "Available" → "My Active Work"
```

### PHASE 2: Designer Opens Workspace

```
SCREEN: Workspace (after clicking "Open →" on claimed card)

  ┌─────────────────────────────────────────────────────────┐
  │  ← Back to Queue                                        │
  │                                                         │
  │  "FD aur SIP me kya hai difference?"     [In Progress]  │
  │  Ep 1 · Finance Explained · by creator_11 · Stock Mkts  │
  │                                                         │
  │  ┌──── Creator's Script ──────┬──── Your Creative Note ─┐│
  │  │ "Saalon se hum ye sun...  ││ [Optional text area]    ││
  │  │  FD ek fixed-deposit..."  ││                         ││
  │  │  342 chars · 58 words     ││                         ││
  │  └───────────────────────────┴──────────────────────────┘│
  │                                                         │
  │  ┌─────────────────────────────────────────────────────┐│
  │  │           ⚡ Generate Thumbnail Prompts             ││
  │  └─────────────────────────────────────────────────────┘│
  └─────────────────────────────────────────────────────────┘
```

### PHASE 3: Prompt Generation

```
  Designer clicks "⚡ Generate Thumbnail Prompts"

  API: POST /api/thumbnails/episodes/ep-001/generate-prompts
  Body: { designer_note: "make it dramatic" }

  BACKEND FLOW:
  ┌─────────────────────────────────────────────────────────────────┐
  │  1. Load system prompt:                                         │
  │     systemPrompt = PROMPT_GENERATION_AGENT.md                   │
  │                   + resources/research.md                       │
  │                   + resources/taste-profile.md                  │
  │                   + resources/thumbnail-emotion-reference.md    │
  │     (concatenated, ~50KB total)                                 │
  │                                                                 │
  │  2. Build input payload:                                        │
  │     { title, script, category, my_idea }                        │
  │                                                                 │
  │  3. Call adapter:                                                │
  │     result = await activePromptAdapter.generate(input, sysPrompt)│
  │                                                                 │
  │  4. Validate output:                                            │
  │     ✓ 4 mood boards, each with 3 hex codes                     │
  │     ✓ 4 prompts, types match slots                              │
  │     ✓ Each prompt 500-2000 chars                                │
  │     ✓ Hex codes embedded in prompt prose                        │
  │     ✓ Brightness mix (≥1 bright, ≤2 dark)                      │
  │                                                                 │
  │  5. Store in DB:                                                │
  │     INSERT thumbnail_prompt_sets → INSERT 4 thumbnail_prompts   │
  │     UPDATE episode.thumbnail_status = 'prompts_ready'           │
  │                                                                 │
  │  6. Return full prompt set to frontend                          │
  └─────────────────────────────────────────────────────────────────┘

  FRONTEND UPDATES:
  ┌─────────────────────────────────────────────────────────┐
  │  Normalized Title: "FD Aur SIP Me Kya Hai Difference?"  │
  │  Keywords: [FD] [SIP]           Progress: 🖼 0/4 📤 0/4 │
  │                                                         │
  │  ┌─────────── 🎭 Mood Boards (4-col grid) ────────────┐│
  │  │ ①Bright Edit. │ ②Documentary │ ③Cinematic │ ④Dusk  ││
  │  │ #F5F0E1       │ #5D4037      │ #1A1A1A   │ #2E2E2E││
  │  │ #1A237E       │ #F5F0E1      │ #0D47A1   │ #FF8A1F││
  │  │ #FFC107       │ #00695C      │ #F5C842   │ #F5F0E1││
  │  │ Portra 160    │ Portra 400   │ ARRI Alexa│ 800T   ││
  │  └─────────────────────────────────────────────────────┘│
  │                                                         │
  │  [P1 Human⚪] [P2 Object⚪] [P3 Creative⚪] [P4 Poster⚪]│
  │  (⚪ = no image yet)                                    │
  └─────────────────────────────────────────────────────────┘
```

### PHASE 4: Image Generation (per prompt)

```
  Designer views P1 tab and clicks "🎨 Generate Image"

  API: POST /api/thumbnails/prompts/:p1Id/generate-image

  BACKEND FLOW:
  ┌─────────────────────────────────────────────────────────────────┐
  │  1. Read prompt_text from thumbnail_prompts                     │
  │                                                                 │
  │  2. Call adapter:                                                │
  │     result = await activeImageAdapter.generate({                 │
  │       prompt: promptText,                                        │
  │       width: 600,                                                │
  │       height: 800                                                │
  │     })                                                           │
  │                                                                 │
  │  3. Upload image to S3/CDN                                      │
  │                                                                 │
  │  4. Store in DB:                                                │
  │     INSERT thumbnail_images (prompt_id, image_url, provider...) │
  │     UPDATE thumbnail_prompts SET status = 'image_ready'         │
  │                                                                 │
  │  5. Return { image_url, generation_time_ms }                    │
  └─────────────────────────────────────────────────────────────────┘

  OR: Designer clicks "🎨 Generate All Images"
  → Fires POST /api/thumbnails/episodes/:id/generate-all-images
  → Backend runs all 4 in parallel via Promise.all()

  FRONTEND UPDATES (per prompt card):
  ┌─────────────────────────────────────────────────────────┐
  │  [👤 Human]  Board 1 · Bright Editorial     [📋 Copy]  │
  │  ┌─────────────────────────────────────────────────────┐│
  │  │ Generate image and Use this title - "FD Aur SIP..." ││
  │  │ highlight these keywords FD, SIP in title           ││
  │  │                                                     ││
  │  │ 22yr Indian male wearing cream cotton kurta         ││
  │  │ (#F5F0E1) with amber gold-border accent (#FFC107)...││
  │  └─────────────────────────────────────────────────────┘│
  │  Reasoning: Script's core question is comparison...     │
  │                                                         │
  │  ┌─────────────────────────────────────────────────────┐│
  │  │              ┌──────────────────┐                   ││
  │  │              │   [GENERATED     │                   ││
  │  │              │    THUMBNAIL     │   1280×720        ││
  │  │              │    IMAGE HERE]   │                   ││
  │  │              └──────────────────┘                   ││
  │  │  ⚡ 3.2s · Nano Banana              [🔄 Regen]     ││
  │  └─────────────────────────────────────────────────────┘│
  │                                                         │
  │  ┌─────────────────────────────────────────────────────┐│
  │  │         📤 Submit This Thumbnail for Review         ││
  │  └─────────────────────────────────────────────────────┘│
  └─────────────────────────────────────────────────────────┘
```

### PHASE 5: Per-Prompt Submission

```
  Designer clicks "📤 Submit This Thumbnail for Review" on P1

  API: POST /api/thumbnails/prompts/:p1Id/submit

  BACKEND:
  1. SET thumbnail_prompts.status = 'submitted', submitted_at = NOW()
  2. Check: are ALL 4 prompts for this episode submitted?
     → If yes: UPDATE episode.thumbnail_status = 'submitted'
     → If no: episode stays at 'prompts_ready'

  FRONTEND:
  - P1 card dims, shows "⏳ Waiting for admin review…"
  - Tab indicator: P1🟣 (submitted) P2🔵 (image done) P3⚪ P4⚪
  - Progress bar: 📤 1/4
  - Kanban card in "My Active Work" shows progress bar (1/4)

  REPEAT for P2, P3, P4...
  When all 4 submitted → card auto-moves to "Submitted" column
```

### PHASE 6: Admin Review

```
  ADMIN SCREEN (separate view):

  ┌─── Pending Review ──────────────────────────────────────┐
  │  Episode: "FD aur SIP me kya hai difference?"           │
  │  Designer: designer1 · Submitted: 2 min ago             │
  │                                                         │
  │  ┌─── P1 Human ────┬─── P2 Object ───┬─── P3 ──┬─ P4 ─┐│
  │  │  [thumbnail]    │  [thumbnail]    │  [img]  │ [img]││
  │  │  [✅ Approve]   │  [✅ Approve]   │  [✅]   │ [✅] ││
  │  │  [❌ Reject]    │  [❌ Reject]    │  [❌]   │ [❌] ││
  │  └─────────────────┴─────────────────┴─────────┴──────┘│
  └─────────────────────────────────────────────────────────┘

  API: POST /api/thumbnails/prompts/:id/approve
       POST /api/thumbnails/prompts/:id/reject  { review_note: "..." }

  When ALL 4 approved → episode.thumbnail_status = 'approved'
  When ANY rejected  → episode goes back to designer with note
```

---

## Frontend State Machine (per episode)

```
    ┌──────────┐
    │ available │ ◀──── release()
    └─────┬────┘
          │ claim()
          ▼
    ┌─────────────┐
    │ in_progress  │ ◀──── regenerate()
    └─────┬───────┘
          │ generatePrompts()
          ▼
    ┌──────────────┐
    │ prompts_ready │ ◀──── (per-prompt image gen + submit happens here)
    └─────┬────────┘
          │ all 4 prompts submitted
          ▼
    ┌───────────┐
    │ submitted  │
    └─────┬─────┘
          │ admin reviews
          ▼
    ┌──────────┐         ┌──────────┐
    │ approved │         │ rejected │ ──▶ back to designer
    └──────────┘         └──────────┘
```

### Per-Prompt State Machine

```
    ┌───────┐
    │ draft │ ──── generateImage() ────▶ ┌──────────────────┐
    └───────┘                            │ image_generating  │
                                         └────────┬─────────┘
                                                  │
                                                  ▼
                                         ┌─────────────┐
              regenImage() ◀──────────── │ image_ready  │
                                         └──────┬──────┘
                                                │ submit()
                                                ▼
                                         ┌───────────┐
                                         │ submitted  │
                                         └─────┬─────┘
                                               │ admin
                                    ┌──────────┴──────────┐
                                    ▼                     ▼
                              ┌──────────┐         ┌──────────┐
                              │ approved │         │ rejected │
                              └──────────┘         └──────────┘
```

---

## Frontend ↔ Backend Integration Checklist

### Environment Variables (Backend)

```env
# Model adapters
PROMPT_LLM_PROVIDER=claude            # claude | openai | gemini
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...

IMAGE_GEN_PROVIDER=nano_banana        # nano_banana | gemini3 | dalle3
NANO_BANANA_ENDPOINT=https://...
NANO_BANANA_API_KEY=...

# Storage
S3_BUCKET=thumbnails-prod
S3_REGION=ap-south-1
CDN_BASE_URL=https://cdn.example.com

# Resources (loaded into system prompt)
RESOURCE_DIR=./resources              # Contains research.md, taste-profile.md, etc.

# System prompt
AGENT_SPEC_PATH=./PROMPT_GENERATION_AGENT.md
```

### Frontend API Service

```typescript
// src/services/thumbnailApi.ts

const API = '/api/thumbnails';

export const thumbnailApi = {
    // Queue
    getQueue: () => fetch(`${API}/queue`).then(r => r.json()),

    // Claim / Release
    claim: (epId: string) => fetch(`${API}/episodes/${epId}/claim`, { method: 'POST' }).then(r => r.json()),
    release: (epId: string) => fetch(`${API}/episodes/${epId}/release`, { method: 'POST' }).then(r => r.json()),

    // Prompt generation
    generatePrompts: (epId: string, note?: string) =>
        fetch(`${API}/episodes/${epId}/generate-prompts`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ designer_note: note }),
        }).then(r => r.json()),

    regeneratePrompts: (epId: string, note?: string) =>
        fetch(`${API}/episodes/${epId}/regenerate-prompts`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ designer_note: note }),
        }).then(r => r.json()),

    // Image generation (per prompt)
    generateImage: (promptId: string) =>
        fetch(`${API}/prompts/${promptId}/generate-image`, { method: 'POST' }).then(r => r.json()),

    generateAllImages: (epId: string) =>
        fetch(`${API}/episodes/${epId}/generate-all-images`, { method: 'POST' }).then(r => r.json()),

    regenerateImage: (promptId: string) =>
        fetch(`${API}/prompts/${promptId}/regenerate-image`, { method: 'POST' }).then(r => r.json()),

    // Per-prompt submission
    submitPrompt: (promptId: string) =>
        fetch(`${API}/prompts/${promptId}/submit`, { method: 'POST' }).then(r => r.json()),

    // Admin
    approvePrompt: (promptId: string) =>
        fetch(`${API}/prompts/${promptId}/approve`, { method: 'POST' }).then(r => r.json()),

    rejectPrompt: (promptId: string, note: string) =>
        fetch(`${API}/prompts/${promptId}/reject`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ review_note: note }),
        }).then(r => r.json()),
};
```

---

## System Prompt Loading (Backend)

The prompt LLM needs the full spec + resources as its system prompt. This should be loaded once at startup and cached.

```typescript
// src/services/systemPrompt.ts
import fs from 'fs';
import path from 'path';

let _cachedPrompt: string | null = null;

export function getSystemPrompt(): string {
    if (_cachedPrompt) return _cachedPrompt;

    const specPath = process.env.AGENT_SPEC_PATH || './PROMPT_GENERATION_AGENT.md';
    const resDir = process.env.RESOURCE_DIR || './resources';

    const spec = fs.readFileSync(specPath, 'utf-8');
    const research = fs.readFileSync(path.join(resDir, 'research.md'), 'utf-8');
    const taste = fs.readFileSync(path.join(resDir, 'taste-profile.md'), 'utf-8');
    const emotion = fs.readFileSync(path.join(resDir, 'thumbnail-emotion-reference.md'), 'utf-8');

    _cachedPrompt = [
        '# PROMPT GENERATION AGENT SPEC',
        spec,
        '',
        '# RESOURCE: research.md',
        research,
        '',
        '# RESOURCE: taste-profile.md',
        taste,
        '',
        '# RESOURCE: thumbnail-emotion-reference.md',
        emotion,
    ].join('\n');

    return _cachedPrompt;
}
```

---

## Real-Time Updates (Optional)

For multi-designer real-time queue updates:

```typescript
// WebSocket events
// Server → Client
{
    type: 'EPISODE_CLAIMED',
    payload: { episode_id, claimed_by, claimed_at }
}
{
    type: 'EPISODE_RELEASED',
    payload: { episode_id }
}
{
    type: 'EPISODE_STATUS_CHANGED',
    payload: { episode_id, old_status, new_status }
}
{
    type: 'PROMPT_IMAGE_READY',
    payload: { prompt_id, image_url }
}
{
    type: 'PROMPT_STATUS_CHANGED',
    payload: { prompt_id, status }
}
```

---

## Switching Models — Zero Code Change

To switch from Claude → OpenAI for prompts:
```env
PROMPT_LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...
```

To switch from Nano Banana → DALL-E for images:
```env
IMAGE_GEN_PROVIDER=dalle3
OPENAI_API_KEY=sk-...
```

Just change env vars, restart. The adapter registry picks the right implementation automatically. No frontend changes needed.

---

## File Structure

```
src/
├── adapters/
│   ├── prompt-llm/
│   │   ├── types.ts              ← interfaces
│   │   ├── claude-adapter.ts     ← Claude implementation
│   │   ├── openai-adapter.ts     ← OpenAI implementation
│   │   └── gemini-adapter.ts     ← Gemini implementation
│   ├── image-gen/
│   │   ├── types.ts              ← interfaces
│   │   ├── nano-banana-adapter.ts
│   │   ├── dalle-adapter.ts
│   │   └── midjourney-adapter.ts
│   └── registry.ts              ← factory, reads env to pick adapters
├── routes/
│   ├── thumbnails.ts             ← API routes
│   └── admin.ts                  ← Admin review routes
├── services/
│   ├── systemPrompt.ts           ← Loads spec + resources
│   ├── promptGeneration.ts       ← Orchestrates prompt gen
│   ├── imageGeneration.ts        ← Orchestrates image gen
│   └── thumbnailApi.ts           ← Frontend API client
├── models/
│   ├── episode.ts
│   ├── promptSet.ts
│   ├── prompt.ts
│   └── image.ts
├── resources/                    ← Markdown files for LLM context
│   ├── PROMPT_GENERATION_AGENT.md
│   ├── research.md
│   ├── taste-profile.md
│   └── thumbnail-emotion-reference.md
└── frontend/
    └── ThumbnailDashboard.jsx    ← The React Kanban UI
```