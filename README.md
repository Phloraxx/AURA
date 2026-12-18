<p align="center"><img src="apps/browser/resources/aura.png" width="84" alt="AURA"></p>

# AURA Browser

**A browser that adapts a page to the person reading it.** Tell AURA what makes a site hard to use. It can simplify the layout, change the size of controls or guide you through a task on the original page. You can undo the changes.

[Watch the 80-second demo](artifacts/demo-video/AURA-demo-complete-80s.mp4) · [Download for Apple Silicon](https://github.com/Phloraxx/AURA/releases/latest) · [Build from source](docs/development.md) · [Verification notes](STATUS.md)

[![AURA reorganising a busy page into a focused interface](docs/assets/readme/make-this-mine.jpg)](artifacts/demo-video/AURA-demo-complete-80s.mp4)

## One page, three ways to help

| Start with | What happens |
| --- | --- |
| **Learn Me** | Choose preferences for text, contrast, controls, motion and explanations without picking a diagnosis. |
| **Make This Mine** | Scan the page and apply a reversible layout tailored to those preferences. |
| **Talk to AURA** | Describe a goal and get guidance tied to the page in front of you. |

[See the full tour and transformation pipeline](docs/tour.md) · [Browser specification](docs/browser/README.md) · [All documentation](docs/README.md)

## Try the prototype

The packaged build targets Apple Silicon Macs. For local development use Node.js, pnpm 11.9.0 and the [setup guide](docs/development.md). Cloud refinement, conversation and transcription use OpenAI. The optional local model handles the fast path, not every feature.

```sh
pnpm install --frozen-lockfile
pnpm browser:dev
```

## Product boundaries

AURA is an event prototype and an assistive personalization layer. It:

- does not diagnose a disability;
- does not replace accessible web development, browser zoom, screen readers, or
  operating-system accessibility tools;
- does not claim that automated testing determines WCAG conformance;
- does not promise perfect support for Canvas/WebGL, DRM-heavy surfaces,
  browser-internal pages, or every embedded authentication flow;
- prioritizes macOS Apple Silicon for the judged build.

## Contributors

AURA is an 80/20 project collaboration:

- **80% — [Sourav P Bijoy (@Phloraxx)](https://github.com/Phloraxx)**
- **20% — [Aradhana Rose (@aradhana225746-a11y)](https://github.com/aradhana225746-a11y)**

Verified identities and attribution notes are recorded in
[`CONTRIBUTORS.md`](CONTRIBUTORS.md) and normalized through [`.mailmap`](.mailmap).

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md), then follow
[`AGENTS.md`](AGENTS.md) and the canonical browser source of truth. Material
architecture or product-scope changes require an ADR update.
