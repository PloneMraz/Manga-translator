# CLAUDE.md

The working rules of this repository, for Claude Code. The rules common to every repository of the workspace are in `../CLAUDE.md`; this file adds only what is particular to this one (Plone, 2026-12-31).

## Read first

Before changing code, read [`CONTEXT.md`](CONTEXT.md): how the app is built, what has been settled about it, and its known landmines. It is not loaded by itself. [`README.md`](README.md) says what the app does and how far it has come.

## Workflow rules

**Work on `main`.** The repository owner reviews changes as they land and asked for work to go straight onto the default branch, so do not open a side branch or a pull request unless they ask for one. `main` is what people clone, so run `npm run lint`, `npm run build` and `npm test` before every push to it.

**Commit after every result report.** Whenever a piece of work is reported as done — an analysis, a fix, a refactor, a status report — commit what it produced before ending the turn, and push to the working branch.

Two clarifications on that rule:

- A report that produced no file changes has nothing to commit. Say so instead of manufacturing a commit.
- Byproducts are not work product. Build output, scratch files and logs get deleted, not committed. `dist/`, `node_modules/` and `.env*` are already ignored.

## Where this is being worked on

On the owner's machine only (Ubuntu 26.04, Node 24; Plone, 2026-12-31). `huggingface.co` is reachable from it, so the on-device models can be run here, and a change to the offline pipeline is proven by running it.

## Commands

```
npm install
npm run dev            # tsx server.ts, listens on :3000  (being retired)
npm run lint           # tsc --noEmit
npm run build          # vite build + esbuild bundle of server.ts
npm start              # node dist/server.cjs
npm run test:detector  # runs BubbleDetector in a real browser
npm run test:render    # renders a page and checks the result, in a browser
npm run test:app       # drives the whole app end to end, in a browser
npm test               # all three
```

The browser tests need Playwright, which is deliberately not a dependency because installing it normally pulls down a browser too. Install the package without saving it, and point `CHROMIUM_PATH` at a Chromium-based browser the machine already has rather than downloading another one:

```
npm install --no-save playwright
CHROMIUM_PATH=/usr/bin/google-chrome npm test
```

Edge works as well. Only run `npx playwright install chromium` if no such browser exists.

The tests bundle through esbuild's Node API and start the dev server by running `tsx` with this Node, rather than shelling out to `npx` or `npm`. Keep it that way: on Windows those are `.cmd` files that Node refuses to spawn without a shell, and a shell would leave the real server running after the test kills it.
