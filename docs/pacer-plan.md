# Pacer Mode

**Pacer mode** highlights the current word on the page and moves through the text at a set speed, like a finger guiding your eyes. It's RSVP's timing, shown in place on the page instead of in the centre of the screen.

The work is split in two:

| | Builds | Status |
|---|---|---|
| **Person 1** | The engine: which word is current, and when to move on | Done |
| **Person 2** | The screen: the highlight, page turning, and the controls | To do |

### What Person 1 did

- **Built the engine** (`services/pacer/PacerController.ts`). It splits the current chapter into words and steps through them at the chosen speed. On each step it tells the UI which word to highlight. It handles pause, resume, speed, chunk size and "back one sentence".
- **Reused RSVP's code instead of copying it.** The word splitting and per-word timing (including the extra pause after punctuation) now live in `services/rsvp/utils.ts`, and both RSVP and the pacer use them. RSVP works exactly as before, and all its tests pass.
- **Wrote 11 tests** (`src/__tests__/services/pacer-controller.test.ts`) for the speed, pausing, chunks, going back a sentence and reaching the end of a chapter. The full test suite and lint pass.

**Where it left off:** the engine works in tests, but nothing on screen uses it yet. Nobody can start it from the app, and it has never run on a real book. That's what Person 2's half adds.

## 1. Set up

Use **Node 24**. Newer versions make about 1,300 tests fail and block `git push`.

```bash
brew install node@24
echo 'export PATH="/opt/homebrew/opt/node@24/bin:$PATH"' >> ~/.zshrc
# open a new terminal; `node -v` should print v24.x

git submodule update --init --recursive
pnpm install
pnpm --filter @readest/readest-app setup-vendors
pnpm dev-web    # opens the app at http://localhost:3000
```

## 2. Person 2's tasks

1. **Highlight the word.** On each `pacer-word` event, highlight `detail.range` on the page and remove the previous highlight. Text-to-speech already does this: copy from `services/tts/TTSController.ts`.
2. **Follow the highlight.** When the highlight goes off screen, turn the page or scroll. Text-to-speech does this too: `app/reader/hooks/useTTSControl.ts` (`scrollToAnchor`).
3. **Go to the next chapter.** On `pacer-request-next-page`, call `view.renderer.nextSection()`, wait for it to load, then call `pacer.start()` again. RSVP does the same in `app/reader/components/rsvp/RSVPOverlay.tsx`.
4. **Add controls.** A small bar with pause/resume, speed and "back one sentence", and a menu item that starts the pacer. Look at `app/reader/components/rsvp/` for examples.
5. **Test it** on an EPUB and a PDF, in both page and scroll layouts, and at phone size (Chrome DevTools device mode).

## 3. How to use the engine

The code is in `apps/readest-app/src/services/pacer/PacerController.ts`.

```ts
const pacer = new PacerController(view, language);

pacer.addEventListener('pacer-word', (e) => {
  const { range } = (e as CustomEvent<PacerWordDetail>).detail;
  // highlight `range`
});

pacer.start(currentLocationCfi); // start at the reader's current position
```

**Controls**

| Method | What it does |
|---|---|
| `start(cfi?)` | Plays the current chapter from that position, or from its start |
| `pause()` / `resume()` | Pauses or continues from the same word |
| `stop()` | Stops and fires `pacer-stop` |
| `setWpm(n)` | Speed: 40–1000 words per minute, in steps of 5 |
| `setChunkSize(n)` | Highlights 1–4 words at a time |
| `backSentence()` | Goes back to the start of the sentence |
| `state` | `{ playing, wpm, chunkSize }`, for the control bar |

**Events**

| Event | When | What to do |
|---|---|---|
| `pacer-word` | Every step | Highlight `detail.range` |
| `pacer-state-change` | Play, pause or speed changes | Update the control bar |
| `pacer-request-next-page` | The chapter has no words left | Go to the next chapter, then call `start()` |
| `pacer-stop` | The pacer stopped | Remove the highlight |

**Good to know**

- **Speed starts at 250 WPM** each time. It isn't saved between sessions.
- **Speed and chunk-size changes take effect from the next word**, not the one currently highlighted.
- **Chunks stop at the end of a sentence**, so they can be shorter than the chunk size.
- **The position saves itself.** The page follows the highlight, so Readest's normal reading progress keeps the place. You don't need to store anything.
- **The engine hasn't run on real books yet**, only in unit tests. Watch for problems when you first connect it.

## 4. Git

- Work on your own branch. Never commit to `main`.
- When both halves are ready, merge them into one branch and open **one** pull request to `readest/readest`.
- Before opening it, run `pnpm test` and `pnpm lint` in `apps/readest-app`.
- Don't include this file in the pull request.
