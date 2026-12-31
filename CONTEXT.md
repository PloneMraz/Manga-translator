# CONTEXT.md

How this app is built, what has been settled about it, and the mistakes that are easy to make in it. What the app does, how it is used and how far it has come are in [`README.md`](README.md); how to work in the repository is in [`CLAUDE.md`](CLAUDE.md). Read this before changing code.

## What has been settled about the app

The workflow is review-then-export, not load-in-get-out. Machine output is a draft the user corrects by hand. Pages leave the app **one at a time as they are approved**, written into an output folder — never as a single archive, and never all at once at the end.

Of the two engines, offline is the priority. Japanese to English is the minimum bar; other pairs are welcome but not required.

## Architecture

**No server.** The app must run standalone as an Android APK and as a PC application. A background service the user has to start is not offline, so all inference happens on-device, in the client.

This is why `server.ts` (Express + server-side Gemini) is being retired. Its prompts, language plumbing and error handling move into the client engine layer; only the location changes. An API key the user pastes stays on their own device, so no server is needed to hide it either.

One UI codebase, three shells: browser, PC (Tauri), Android (WebView). Do not fork the interface per platform.

The offline pipeline runs through Transformers.js / ONNX Runtime Web, which execute ONNX models in the browser with no backend. Verified components:

| Step | Model | State |
| --- | --- | --- |
| Find text regions | `BubbleDetector` (classical, no download) | works; a trained detector can replace it |
| Read Japanese text | manga-ocr, as ONNX | **no working conversion found** |
| Translate ja→en | `Xenova/opus-mt-ja-en` | works: 久しぶり → "It's been a while." |

Reading a page offline does not work yet, and the reason is structural rather than a bad model file. manga-ocr's decoder is BERT, which has no past key values, so a merged decoder cannot exist for it -- Optimum refuses to export one. Transformers.js will not load an encoder-decoder without `onnx/decoder_model_merged.onnx`. Those two facts cannot both be satisfied, and a clean self-made export confirmed it from both ends.

So do not go looking for a better conversion; there isn't one. The route is to drive ONNX Runtime Web directly -- encoder once, then greedy decoding with the plain decoder, which needs no cache by definition. The comment on `OCR_MODEL` in `src/engine/offline/index.ts` lists everything already ruled out by experiment.

A model being tagged `library_name: transformers.js` says nothing about whether it works. Load a candidate and check it returns the text that is in the picture before recording it here as verified. A ~1 GB install is acceptable; do not trade quality for size without being asked.

Writing files: use the File System Access API on desktop browsers, the native filesystem in the Tauri and Android shells, and fall back to one download per approved page where neither exists. Never zip.

## Engine layer

`src/engine/` is the seam between the app and whatever does the translating. `TranslationEngine` in `src/engine/types.ts` is the whole contract; the app must not reach past it into a provider.

- `ai/` — hosted models. `provider.ts` is the shape a provider implements, `gemini.ts` is one, and `AI_PROVIDERS` in `ai/index.ts` is what fills the platform dropdown. Adding a provider is a new file plus a line in that list. Requests go straight from the user's device with the key they pasted.
- `offline/` — on-device. `bubbleDetector.ts` finds regions, Transformers.js reads and translates them. `TextRegionDetector` is an interface so a trained ONNX detector can replace the classical one without touching the engine.

Engines never fabricate. A failure throws `EngineError` with a code; a region the model skipped is left empty so the UI shows the original text. Do not add a fallback that returns invented regions or translations.

## Output layer

`src/output/` turns an approved page into a file on disk.

- `renderPage.ts` — draws the page at source resolution, covers each approved region with a colour sampled from the page itself, and sets the translation in it. Bubbles are filled and fitted as ellipses, not rectangles: a rectangular patch cuts a bubble's outline off, and text laid out to the bounding box crosses it. Words are never split to justify a larger font.
- `destination.ts` — one upload is one session, one folder. Pages are handed over as they are approved. Writes into a folder the user picked through the File System Access API, and falls back to one download per page. Never zips.

Both are covered by browser tests. Keep them passing: they are the only thing in this repository that proves the output is real.

## Known landmines

Verified by running the toolchain, not by reading alone.

- `tsconfig.json` does not set `strict`, so a clean `npm run lint` proves much less than it looks like. Null assignments to non-nullable fields pass silently.
- `@types/react` was missing until recently. With `allowJs: true`, TypeScript inferred loose types from React's own JavaScript instead of failing, so every component's props went unchecked and `npm run lint` passed anyway. It is installed now; if a props mistake ever stops being reported, check that it still is.
- Around a hundred Tailwind classes use shades that do not exist (`bg-gray-55`, `text-stone-250`, `text-blue-550`, ...). They emit no CSS. Check a class against the built stylesheet before trusting it.
- The UI has no responsive breakpoints at all, and the fixed 66px toolbar plus 360px properties panel exceed a phone's width on their own. The layout needs rebuilding for the Android shell, not tweaking.
- `server.ts` is dead weight now: nothing in the app calls it, but `npm run dev` and `npm start` still go through it. Removing it means replacing those scripts with plain Vite.
- The offline engine starts fetching its models the moment a page is added, because the preload window fires immediately. That is a lot of bandwidth to spend without asking first.
- Transformers.js is imported eagerly, so its code sits in the first bundle (~900 kB) even for someone using an API key. A dynamic import inside `createEngine` would fix that.
