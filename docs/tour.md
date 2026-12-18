[← AURA](../README.md)

# AURA product tour

## The web should adapt to the person

Most accessibility tools begin with a diagnosis or a fixed mode. AURA begins
with functional needs and preferences that can overlap: visual comfort,
auditory support, motor precision, cognitive processing, attention and sensory
load, and language comprehension.

That produces one clear product journey:

1. **Learn Me** — a short, AI-personalized and non-diagnostic onboarding.
2. **Make This Mine** — a visible, reversible transformation of the real page.
3. **Talk to AURA** — natural language that changes, explains, or guides the
   interface instead of merely chatting about it.

The flagship moment is simple: open a normal website, press **Make This Mine**,
and watch the same page become a different interface for a different person.

## What AURA can do

### Learn Me

The AURA Guide asks one short question at a time across six functional support
areas. Trusted questions guarantee coverage; AI can personalize the order,
wording, acknowledgement, and bounded follow-ups. The onboarding interface
itself changes as AURA learns preferred text, controls, density, motion, and
explanation style.

- no diagnosis labels;
- large explicit choices and an optional free-text response;
- reliable deterministic fallback when cloud AI is unavailable;
- local, editable profile and explicit remembered preferences;
- profile-aware browser UI as well as profile-aware webpages.

### Scan this page

AURA keeps standards evidence and personalization honest and separate:

- **Automated WCAG 2.2 A/AA evidence** reports passed rules, failed rules,
  severity, affected locations, and checks that still need human review;
- **AURA Fit** is a separate, explainable profile-specific heuristic across
  Interaction, Visual comfort, Focus, Understanding, and Task simplicity;
- the interface never presents automated testing as WCAG certification or a
  conformance decision.

After adaptation, AURA rescans the active presentation and explains what was
resolved, what remains, what was introduced, and why the personalized fit
changed.

![AURA showing automated WCAG evidence and an explainable personalized AURA Fit breakdown](../docs/assets/readme/scan-this-page.jpg)

### Make This Mine

AURA does more than restyle the original layout. It creates a trusted
alternative presentation from real page content and controls while keeping the
original document loaded underneath.

The user can choose their learned profile or demonstrate four non-diagnostic
comfort patterns:

- **Clear & Calm** — fewer simultaneous choices and quieter hierarchy;
- **Easier to See** — large reflowed content and high-visibility controls;
- **Easy to Control** — large explicit controls with generous separation;
- **Step by Step** — one clear stage at a time;
- **My profile** — the person’s Learn Me profile and remembered preferences.

Every AURA action maps back to a validated current-page target. Form state and
real website controls remain underneath, and **Original ↔ AURA** restores the
source presentation without a reload.

![AURA Recompose presenting Fiverr as a calm, focused interface while retaining the original site](../docs/assets/readme/make-this-mine.jpg)

### Talk to AURA

Talk to AURA is grounded in the current page, profile, session goal, and
explicit memory. It optimizes four action families:

- **Adjust** — “Make this easier,” “Make the controls bigger.”
- **Explain** — “Explain this section.”
- **Goal / Guide** — “I want to hire a logo designer under ₹5,000.”
- **Remember** — “Keep technical terminology. Remember that.”

Adjustments and goals regenerate the visible AURA presentation. Goal guidance
points to real page controls, and consequential actions remain with the user.

Push-to-talk uses OpenAI transcription when configured. Optional spoken replies
use installed native macOS voices through `/usr/bin/say`, with voice preview
and remembered selection.

![AURA turning a natural-language goal into a step-by-step interface connected to the original page](../docs/assets/readme/talk-to-aura.jpg)

## Three-pass page transformation

```mermaid
flowchart LR
    Person["Profile + explicit memory"] --> Brain["AURA planning"]
    Page["Ranked PageModel<br/>DOM + ARIA + geometry + screenshot"] --> Brain
    Goal["Current goal"] --> Brain

    Brain --> Safe["1. Immediate trusted Recompose"]
    Brain --> Local["2. Local Qwen structural refinement"]
    Brain --> Cloud["3. GPT-5.6 Luna semantic refinement"]

    Safe --> Plan["Validated RecomposePlan"]
    Local --> Plan
    Cloud --> Plan
    Plan --> Aura["AURA presentation"]
    Aura --> Bridge["Action bridge"]
    Bridge --> Original["Real website controls and state"]
```

The current event pipeline is progressive:

```text
Make This Mine
      ↓
deterministic Recompose appears immediately
      ↓
local qwen3.5:4b-mlx prioritizes real page targets
      ↓
GPT-5.6 Luna adds deeper page meaning and goal refinement
      ↓
ready — with Original always one click away
```

Local or cloud failure does not remove the immediately useful trusted
presentation. Models return schema-validated target decisions only; AURA never
executes model-generated HTML, CSS, or JavaScript.

## Architecture

```mermaid
flowchart TB
    subgraph Window["Electron BrowserWindow — trusted local React shell"]
        Chrome["Navigation chrome"]
        Panel["Learn Me · Scan · Make This Mine · Talk to AURA"]
        Main["Electron main<br/>profile · memory · providers · typed IPC"]
    end

    subgraph Remote["Child WebContentsView — arbitrary remote website"]
        Preload["Isolated AURA page preload"]
        Model["Stable target IDs + ranked PageModel"]
        Runtime["Trusted adaptation and Recompose runtime"]
        Site["Original website"]
    end

    Chrome <--> Main
    Panel <--> Main
    Main <--> Preload
    Preload --> Model
    Main <--> Runtime
    Runtime <--> Site
```

Key boundaries:

- one trusted React `BrowserWindow` shell;
- one child remote `WebContentsView`;
- isolated page preload with narrow typed IPC;
- ranked DOM/ARIA/geometry extraction — never first-N DOM truncation;
- screenshots plus selective CDP enrichment when useful;
- stale-page and stale-model results are rejected;
- profile and explicit memory are stored locally in versioned JSON.

The earlier WXT browser extension and Hono API remain in the monorepo as
reference clients. `apps/browser` is the canonical judged product.
