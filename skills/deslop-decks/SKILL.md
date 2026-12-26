---
name: deslop-decks
description: Finds and cuts AI-sounding writing inside PowerPoint (.pptx) and Word (.docx) files, then saves a clean copy with the formatting intact. Use when someone asks to deslop, de-AI, clean up or tighten a deck, slides, presentation, Word doc, memo or report, or says it sounds like ChatGPT, Claude or Copilot wrote it. Also handles .txt and .md files.
---

# Deslop decks and docs

A script finds the AI tells and edits the original file. Your job is to judge its flags and write the few short rewrites it can't.

Cut first. Never add facts, adjectives or ideas, and never rebuild slides.

## Steps

Run the script from this skill's folder. It needs Node 18 or newer and no install.

1. **Scan the file.**

   ```bash
   node scripts/deslop.mjs scan "deck.pptx"
   ```

   Each flag has a number, what's wrong, and the fix. Flags marked `NEEDS REWRITE` have no safe automatic fix.

2. **Judge every flag.** Skip one when cutting it would lose meaning:
   - The word is meant literally or is a proper name ("leverage ratio", a product called Robust).
   - It's inside a quote from a person or source.
   - The contrast is real information ("not included in the 2026 budget").
   - A flagged label or subtitle says something the title doesn't.

3. **Write the rewrites.** Put them in a JSON file, keyed by flag number. Each one replaces exactly the quoted text and can't be longer than it. Keep every number, name and claim.

   ```json
   { "4": "Our process is fast.", "9": "The median hides three slow runs." }
   ```

   If you can't tell what the sentence means, leave it out and ask.

4. **Show the plan if the person wants to review it.** If they only asked you to clean the file, go ahead. The original is never changed.

5. **Save the clean copy.** `--skip` and `--rewrites` are optional.

   ```bash
   node scripts/deslop.mjs cut "deck.pptx" --skip 3,7 --rewrites rewrites.json
   ```

   This writes `deck-deslopped.pptx` next to the original. Use `-o` to choose another path.

6. **Check it.** Scan the new file: only the flags you skipped should be left. Then read it back with `node scripts/deslop.mjs text "deck-deslopped.pptx"`. If a cut made a sentence read badly, run the cut again from the original with that flag skipped or rewritten.

## Reporting back

Say where the clean file is, how many cuts you made, what you rewrote (before and after), and what you kept and why. Keep it short.

## Limits

- PDFs can't be edited in place. Ask for the PowerPoint or Word version.
- Speaker notes, charts and text inside images aren't checked.
- This makes writing read better to people. It doesn't make text pass AI detectors, so don't promise that.

To review flags by eye on the slides, the same rules run free in the browser at https://www.deslop.pro/?ref=skill. Files stay on the person's computer.
