[← AURA](../README.md)

# Development and packaging

### Build from source

#### Requirements

- macOS on Apple Silicon;
- Node.js 20 or newer;
- pnpm 11.9.0;
- an OpenAI API key for cloud refinement, conversation, and transcription;
- optional: Ollama with `qwen3.5:4b-mlx` for the local fast path.

If `corepack` is unavailable, install the pinned pnpm version directly:

```bash
npm install --global pnpm@11.9.0
```

#### Install and package

```bash
git clone https://github.com/Phloraxx/AURA.git
cd AURA
pnpm install --frozen-lockfile
pnpm browser:package:mac
```

Then launch with either:

```bash
pnpm browser:event
```

or double-click:

```text
Launch AURA.command
```

The event launcher reads a local `.env` when present and otherwise prompts
without echoing for a temporary OpenAI key. It never writes the key into the
repository.

#### Development mode

```bash
pnpm install
pnpm browser:dev
```

#### Optional local Qwen path

Install and start [Ollama](https://ollama.com/), then:

```bash
ollama pull qwen3.5:4b-mlx
```

AURA defaults to `http://127.0.0.1:11434` with an 8192-token requested context.
If Ollama is absent, deterministic and cloud paths continue to work.

#### Environment

Copy the documented defaults and keep secrets local:

```bash
cp .env.example .env
```

Important browser variables:

```dotenv
OPENAI_API_KEY=
OPENAI_MODEL=gpt-5.6-luna
AURA_PAGE_REASONING_EFFORT=medium
AURA_LOCAL_MODEL=qwen3.5:4b-mlx
AURA_LOCAL_CONTEXT=8192
AURA_CONVERSATION_PROVIDER=cloud
AURA_TRANSCRIPTION_MODEL=gpt-4o-mini-transcribe
```

Never commit `.env` or an API key.

## Verify the repository

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm browser:test:e2e
```

GitHub Actions runs lint, typecheck, all unit/integration tests, all application
builds, and Electron Playwright E2E on every pull request and push to `main`.
Native `darwin-arm64` packaging and Apple voice behavior are verified on macOS.

The latest recorded event-Mac pass includes:

- 149 passing unit/integration tests and two intentionally skipped live-provider
  tests;
- 3 passing end-to-end Electron journeys;
- 27-site real-web coverage across articles, commerce, universities,
  government/public services, documentation, forms, SPAs, and listings;
- a packaged and launched `AURA.app`;
- local Qwen, cloud Luna, native speech, page scan, before/after evidence,
  conversation-driven Recompose, memory, and Original restoration.

See [`STATUS.md`](../STATUS.md) for dated evidence and
[`tests/sites.md`](../tests/sites.md) for the real-site matrix.

## Repository map

```text
apps/browser/       canonical Electron/React AURA Browser
apps/extension/     earlier WXT extension reference
apps/api/           legacy extension API/provider host
packages/shared/    shared profile, message, and semantic contracts
docs/browser/       canonical product, architecture, AI, UX, and testing specs
docs/assets/        product screenshots used by documentation
fixtures/           deterministic browser/extension regression pages
tests/sites.md      manual real-site compatibility matrix
artifacts/          demo video and rehearsal material
```

Start with [`docs/README.md`](../docs/README.md) for the documentation map and
[`docs/browser/README.md`](../docs/browser/README.md) for the authoritative reading
order.
