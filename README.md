# review-queue

A local Next.js app for reviewing GitHub pull requests when long diffs and
interruptions make that hard, for example if you have ADHD. It turns a pull
request into a guided reading path, remembers where you stopped, and submits the
review through the `gh` CLI.

## Requirements

- Node.js 22.22.2 or later (`engines` in `package.json`; the app uses
  `node:sqlite`)
- Bun 1.3.14 (`packageManager` in `package.json`, `bun.lock`)
- GitHub CLI (`gh`), signed in with `gh auth login`
- `git`, used to keep a bare clone and a worktree per pull request head under
  `~/.cache/review-queue`

## Install

```sh
git clone https://github.com/jorden-parker/review-queue.git
cd review-queue
bun install
```

## Run

```sh
bun run build
bun run start
```

The server binds to `127.0.0.1:4477` only. On start it prints a sign-in link:

```text
review-queue: open http://review-queue.localhost:4477/?token=...
```

Open that link. The token is stored under `~/.local/share/review-queue/` and
every request must carry it.

For development with hot reload, use `bun run dev` instead.

## Usage

- The home page lists review requests, your open pull requests, reviews in
  progress and reviews you posted.
- Open any pull request by its repository and number.
- Each review orders the changed files into steps, flags hotspots, and keeps
  progress and notes so you can pause and resume.
- When the head moves after a push, finished steps whose files changed are
  reopened.
- Submit the review from the app; it posts through `gh`.
- Settings page: pick repositories (up to 20, as `owner/repo`) to list, and
  configure the optional model helper.
- The optional model helper (orientation, explanations, ask) uses an
  Ollama-compatible endpoint, or the logged-in `claude` CLI if you choose that
  backend in Settings. It can be turned off, and the Claude backend sends pull
  request code to Anthropic.

## Development

```sh
bun run test          # vitest run --coverage
bun run typecheck     # tsc --noEmit
bun run lint          # eslint
bun run format:check  # prettier --check .
bun run build         # next build
```

`*.test.ts` files run in a node environment and `*.test.tsx` files in jsdom.

## Configuration

Nothing is required to start. Optional environment variables, names only (a
local `.env.local` works):

- `REVIEW_QUEUE_DB`, `REVIEW_QUEUE_TOKEN_FILE`: override the database and token
  file locations
- `REVIEW_QUEUE_LSP`, `REVIEW_QUEUE_LSP_TIMEOUT_MS`, `REVIEW_QUEUE_LSP_RUST`:
  language server lookups
- `REVIEW_QUEUE_LLM`, `REVIEW_QUEUE_LLM_BACKEND`, `REVIEW_QUEUE_LLM_URL`,
  `REVIEW_QUEUE_LLM_MODEL`, `REVIEW_QUEUE_LLM_THINKING`,
  `REVIEW_QUEUE_LLM_TIMEOUT_MS`, `OLLAMA_HOST`: the model helper
- `REVIEW_QUEUE_CLAUDE_MODEL`, `REVIEW_QUEUE_CLAUDE_BIN`: the Claude CLI backend
