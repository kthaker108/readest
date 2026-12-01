# Pacer Mode: Work Plan

A shared plan for building **Pacer mode** (guided reading) in Readest, split between two people who work independently and combine their work at the end.

## The feature

Pacer mode is the in-page counterpart of RSVP. Instead of flashing words in the centre of the screen, it highlights the current word (or a 2–4 word chunk) inside the normal page text and moves through the text at a set speed.

From the issue:

- Highlight the current word, or optionally a chunk of 2–4 words, in place on the page.
- Advance silently at 40–1000 WPM, in steps of 5. No TTS.
- Turn the page (paginated) or scroll (scrolled mode) automatically at the end of the page.
- Controls: pause / resume, back one sentence, change speed while running.
- Works on EPUB and on PDFs with a text layer, in both layouts.
- Works on desktop (Windows) and Android.
- Reuse RSVP's word timing: punctuation pauses, warm-up and long-word delay.

## What already exists

Most of the hard parts are already in the codebase:

| Need | Existing code |
|---|---|
| Splitting text into words, with their position on the page | `apps/readest-app/src/services/rsvp/RSVPController.ts` (`extractWordsWithRanges`) |
| Word timing (WPM, punctuation pauses, warm-up, long-word delay, chunks) | `apps/readest-app/src/services/rsvp/RSVPController.ts`, `services/rsvp/utils.ts` |
| Asking for the next page when the words run out | `rsvp-request-next-page` event in `RSVPController.ts` |
| Highlighting text in place on the page | `apps/readest-app/src/services/tts/TTSController.ts` (uses foliate's `Overlayer`) |
| Turning or scrolling the page to follow a highlight | `apps/readest-app/src/app/reader/hooks/useTTSControl.ts` (`scrollToAnchor`) |
| RSVP's control bar and start dialog, as UI references | `apps/readest-app/src/app/reader/components/rsvp/` |

The pacer is RSVP's timing combined with TTS-style highlighting.

## Person 1: the pacer engine (timing and position)

Decides **which word is current and when to move on**. No UI.

1. **Reuse RSVP's timing.** Move the word splitting and timing out of `RSVPController.ts` into a shared module that RSVP and the pacer both use. If this refactor looks risky, call RSVP's existing functions directly instead and leave the cleanup for later.
2. **Build `PacerController`** with play, pause, resume, speed changes while running (40–1000 WPM in steps of 5), and back one sentence.
3. **Handle chapter ends** by loading the next section's words and continuing.
4. **Save and restore** the reading position.
5. **Emit a `pacer-word` event** on every step (see the contract below).
6. **Write unit tests** for timing, speed changes and back-one-sentence, and make sure RSVP's existing tests still pass.

**Done when:** the pacer can be started from code and logs the right words at the right speed, across a chapter boundary.

## Person 2: the pacer on screen (highlight, page following, controls)

Shows **the current word on the page and keeps it in view**. No timing logic.

1. **Highlight in place.** Draw the current word, or a 2–4 word chunk, inside the page text, reusing TTS's highlighting. Clear it when the pacer stops.
2. **Follow the highlight.** Turn the page (paginated) or scroll (scrolled mode) when the highlight leaves the screen, reusing TTS's page-follow code.
3. **Build the controls.** A small bar with pause/resume, speed and back-one-sentence, plus an entry in the reader menu to start the pacer.
4. **Check other platforms.** PDFs with a text layer, a phone-sized touch layout (Chrome DevTools device mode), and both page layouts.

**Done when:** the highlight moves through the page and pages turn by themselves.

**Working before Person 1 is done:** RSVP already emits `rsvp-state-change` with the current word and its `range`. Drive the highlight from RSVP's events first, then switch to `pacer-word` during integration.

## The contract between the two halves

This is the only thing both people depend on. Person 1 implements it, Person 2 uses it. If either of you needs to change it, update this file in the same commit and tell the other person.

```ts
// Detail of the `pacer-word` event, fired on every step.
interface PacerWordDetail {
  range: Range;       // the current word, or the whole chunk when chunkSize > 1
  docIndex: number;   // which section/document the range belongs to
  cfi?: string;       // position, for saving and syncing
  index: number;      // word index within the section
  wpm: number;        // current speed
}

// Methods Person 2 calls on the controller.
interface PacerController extends EventTarget {
  start(): void;
  pause(): void;
  resume(): void;
  stop(): void;
  setWpm(wpm: number): void;        // 40–1000, steps of 5
  setChunkSize(size: number): void; // 1–4
  backSentence(): void;
}

// Other events, mirroring RSVP's:
// 'pacer-state-change'      → playing / paused / wpm changed (for the control bar)
// 'pacer-request-next-page' → the engine has run out of words in this section
// 'pacer-stop'              → the pacer was stopped; clear the highlight
```

## Git workflow

- Keep `main` matching upstream `readest/readest`. Never commit to it directly.
- Shared branch: `feat/pacer`. Personal branches off it:
  - Person 1: `pacer-engine`
  - Person 2: `pacer-ui`
- Merge each personal branch into `feat/pacer` when it's ready, then open **one** PR from `feat/pacer` to `readest/readest`.
- Every few days, sync with upstream and merge `main` into your branch:

```bash
git fetch upstream
git checkout main && git merge upstream/main && git push origin main
```

## Integration (about 1–2 hours, together)

1. Merge `pacer-engine` and `pacer-ui` into `feat/pacer`.
2. Person 2 switches the highlight from RSVP's events to `PacerController`'s `pacer-word` event.
3. Test together: paginated and scrolled, a chapter boundary, speed changes while running, back one sentence, a PDF.
4. Run `pnpm test` and `pnpm lint`, then open the PR.

## Scope and time

| | First PR (~8h each) | Full issue |
|---|---|---|
| **Person 1** | Reuse RSVP's timing as-is; play / pause / speed only | ~12–18h: shared timing module, back one sentence, chapter changes, saved position |
| **Person 2** | Single-word highlight, paginated EPUB, page turns, minimal controls | ~14–20h: chunk highlight, scrolled mode, PDF, touch layout |
| **Integration** | ~1h | ~1–2h |

Chunk mode, scrolled mode, PDF and Android polish can follow in a second PR.

**Where it could run over:**

- **Person 1:** pulling the timing out of a 1,455-line controller without breaking RSVP.
- **Person 2:** page-following edge cases, such as a word split across two pages, scrolled mode and PDFs.

## Testing on other platforms

The reader runs inside each platform's built-in web view, so the pacer needs no platform-specific code. Testing is the main cost:

- **Windows:** `pnpm dev-web` in Chrome is close to what Windows renders, since both are Chromium-based.
- **Android:** use Chrome DevTools device mode. Skip a real Android build; the setup takes hours.
- **Watch for:** highlight positions on words that wrap across lines, stutter at very high WPM on slow phones, and touch controls clashing with swipe-to-turn-page.
- The person who filed the issue offered to test builds on Windows and Android. Ask them to in the PR.

## Running the app locally

**Use Node 24**, the version Readest's CI uses. On Node 25 or newer, about 1,300 tests fail with `Cannot read properties of undefined (reading 'getItem')`, and the pre-push hook blocks every push. On macOS:

```bash
brew install node@24
echo 'export PATH="/opt/homebrew/opt/node@24/bin:$PATH"' >> ~/.zshrc
# open a new terminal, then check:
node -v   # should print v24.x
```

Then set up and run the app:

```bash
git submodule update --init --recursive
pnpm install
pnpm --filter @readest/readest-app setup-vendors
pnpm dev-web      # browser, at http://localhost:3000
pnpm tauri dev    # desktop app; needs Rust (open a new terminal after installing it)
```
