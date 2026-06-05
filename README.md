# AI Editorial Image Generation Pipeline

An automated, production-grade pipeline for generating high-quality editorial and lifestyle images using AI character models, powered by a structured prompt engineering framework and a multi-provider generation architecture.

---

## Overview

This project solves a problem that AI martech teams have struggled with for months: **generating consistent, magazine-quality editorial images of AI characters at scale, automatically, from a single button press.**

The output is a fully automated web application that:
- Writes 10–40 bespoke editorial prompts per run using Claude AI
- Routes generations to multiple AI image providers
- Delivers results to a real-time gallery with culling, batch download, and rerun tools
- Supports themed campaigns, variable output counts, and multi-character workflows

---

## The Problem With Most AI Image Pipelines

Generic text-to-image models produce inconsistent, off-brand results when used without a structured approach. Common failure modes:

- Flat depth and plastic skin
- Painted, physically inaccurate lighting
- Generic stock-photo aesthetics
- No consistent character identity across generations
- No systematic quality control

This pipeline solves all of these through **trained character identity models** combined with a **cinematic prompt architecture** that briefs every generation like a Director of Photography.

---

## Prompt Engineering — The 6-Part Architecture

Every prompt is a dense, structured brief covering six mandatory components:

```
1. Subject & Intent      — narrative focus, emotion, viewer experience
2. Styling               — wardrobe, hair, makeup, materials by name and behaviour
3. Environment           — surfaces, depth, atmosphere, negative space
4. Lighting              — direction, quality, Kelvin temperature, physical behaviour on materials
5. Technical Specs       — real camera body + film stock + lens focal length + depth of field
6. Failure Mode Targeting — 2–3 shot-specific "do-not" lines targeting what can break in THIS shot
```

### Example Failure Mode Targeting
Rather than generic instructions, each prompt includes shot-specific targeting:

| Risk | Targeting Line |
|------|----------------|
| Plastic skin | `natural skin texture, visible pores, subsurface scattering, no AI smoothing` |
| Flat depth | `strong foreground-to-background depth separation` |
| Fake light | `physically accurate light, shadows consistent with a single directional source` |
| Reflection errors | `true reflection physics — correct angle, slight desaturation, NOT a duplicate paste` |

### Camera & Film Kit Reference
Prompts specify real equipment to force simulation of physical characteristics:

**Bodies:** Arriflex 435 · Arri Alexa 65 · Hasselblad 500CM · Mamiya RB67 · Leica M6 · Canon AE-1

**Stocks:** Kodak Portra 400 · Vision3 · Portra 160 · Gold 200 · Tri-X 400 · Velvia 50

**Lenses:** 21mm (spatial) · 35mm (documentary) · 50mm (natural) · 85mm (portrait compression)

---

## Creative Direction System

A master **Creative Direction** document acts as the system prompt for all generation runs. It defines:

- The purpose and audience for every image (creator content for social platforms)
- Palette mandates (minimum bold/saturated shots per batch, Velvia requirements)
- Category distribution across 10 content types
- Composition rotation across 8 types (symmetry, low hero, overhead, through-frame, reflection, occlusion, negative space, movement)
- Hard rules: gender consistency, no hair alteration, moderation-safe language
- Freshness injection: random creative energy words per run to prevent repetitive outputs

The Creative Direction is editable by administrators in the app, making it the single lever that controls all creative output quality.

---

## Architecture

### Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend & hosting | Lovable (React + Tailwind) |
| Backend / database | Supabase (PostgreSQL + Edge Functions + Realtime + Storage) |
| Prompt generation | Anthropic Claude API (claude-sonnet-4-5) |
| Image generation | Multi-provider (AI character generation platforms) |
| Authentication | Supabase Auth with company domain restriction |

### Generation Flow

```
User clicks Generate
        ↓
write-prompts (Edge Function)
  → Returns 202 immediately
  → EdgeRuntime.waitUntil() runs in background
  → Claude generates N prompts in chunks of 5
  → Inserts concepts to database
  → Flips run status to 'ready'
        ↓
Supabase Realtime fires → UI updates
        ↓
submit-concept (Edge Function)
  → Submits first batch to image generation API
  → Stores job_id on concept
        ↓
Webhook / Poller
  → Receives completion callback
  → Downloads image → stores in Supabase Storage
  → Advances queue to next concept
        ↓
Gallery updates in real time
```

### Key Technical Challenges Solved

**1. Edge Function Timeout**
Generating 40 dense prompts synchronously exceeded Supabase's HTTP idle timeout (150s). Solution: `EdgeRuntime.waitUntil()` returns a 202 immediately and processes in the background with no HTTP connection to time out. The client subscribes to Supabase Realtime for status updates.

**2. Anthropic Rate Limits**
Sequential chunk processing with controlled delays prevents hitting output token rate limits on lower API tiers. Chunk size (5 prompts per call) keeps each individual request well within limits.

**3. Provider API Debugging**
Resolved multiple undocumented API behaviours through systematic diagnosis: wrong parameter names, incorrect auth header formats, wrong endpoint paths, and request body wrapping requirements.

**4. Queue Management**
A self-draining queue respects provider concurrency limits. Moderation rejections skip gracefully rather than killing the chain. Failed concepts are marked individually without affecting the rest of the batch.

---

## Application Features

### Generation
- Provider selection at login
- Character browser with search, gender filter, and pagination (300+ characters)
- Mode selector: **General Batch** (standard category weighting) or **Theme** (free-form, e.g. "halloween", "red neon", "christmas")
- Prompt count: 10 / 20 / 30 / 40
- Aspect ratio selector (portrait, square, landscape)

### Gallery
- Runs organised as collapsible sections (newest first)
- Lightbox view with keyboard navigation (← → K D Esc)
- Keep / Discard culling scoped per run
- Rerun individual images without regenerating the whole batch
- Batch ZIP download per run
- Real-time progress: chunk indicators during writing, live generating/done counts
- Completion toast notification when a run finishes

### Admin
- User activity dashboard
- Error monitoring (failed runs, moderation rejections)
- Usage stats (images generated, provider split, credit balance)

---

## Prompt Categories (Default 40-Image Split)

| Category | Count |
|----------|-------|
| Beach / sun / poolside / water | 6 |
| Travel / destination | 5 |
| Lifestyle / candid everyday | 5 |
| Editorial / high-fashion | 5 |
| Sports / active | 4 |
| Household / domestic | 3 |
| Creative work / studio | 3 |
| Business / corporate | 3 |
| Magazine covers (text-safe) | 3 |
| Avant-garde / conceptual | 3 |

In **Theme** mode, Claude ignores category weighting and distributes freely based on what best serves the theme.

---

## Key Learnings

1. **Structured prompts outperform creative prompts.** Treating every generation as a technical brief rather than a description produces dramatically better results.
2. **Edge functions are not designed for slow external API calls.** The async `waitUntil` pattern is essential for any generation workflow that takes more than 10 seconds.
3. **Model choice matters less than architecture.** A well-structured Creative Direction with a smaller model produces better images than a vague prompt with the largest available model.
4. **Failure mode targeting is the biggest quality lever.** Explicitly telling the model what NOT to do per-shot outperforms any other single prompt technique.
5. **Provider APIs are underdocumented.** Every integration required hands-on debugging to discover the actual working parameter names, auth formats, and request shapes.

---

## Built With

- [Lovable](https://lovable.dev) — AI-powered full-stack app builder
- [Supabase](https://supabase.com) — Backend, database, storage, realtime
- [Anthropic Claude](https://anthropic.com) — Prompt generation engine

---

*Built in one day. The previous attempt took months and produced unusable results.*
