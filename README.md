# deslop-decks

A Claude skill that cuts AI-sounding writing out of **PowerPoint and Word files** and hands back the same file, formatting intact.

Built on the rules behind [deslop.pro](https://www.deslop.pro/?ref=github).

| Before | After |
|---|---|
| It's not just about growth, it's about durable margins. | It's about durable margins. |
| Revenue grew 18%, highlighting the strength of our strategy. | Revenue grew 18%. |
| We leverage cutting-edge models to streamline rebalancing. | We use models to simplify rebalancing. |
| It's important to note that the new fund opens in January. | The new fund opens in January. |
| A tiny "OUR APPROACH" label above the slide title | Gone |

## Install

**Claude Code**

```bash
npx skills add diego-salvatierra/deslop-decks
```

Or copy `skills/deslop-decks` into `~/.claude/skills/`.

**Claude app:** zip the `skills/deslop-decks` folder and upload it in the Skills settings.

Then ask: *"Deslop Q3-review.pptx"*.

## What it catches

- "It's not X, it's Y" and its cousins
- Small labels above slide titles, and subtitles that repeat the title. It finds these by where they sit on the slide.
- Throat-clearing: "It's important to note that", "In today's fast-paced world"
- Slop words: delve, leverage, robust, testament, seamless
- "-ing" tack-ons: ", underscoring our commitment to growth"
- Question reveals: "The result?"
- Em dashes

Every rule, with live examples: [deslop.pro/rules](https://www.deslop.pro/rules?ref=github)

## How it works

A script scans the file with pattern rules. Claude decides which flags are real, writes the few rewrites that need judgment, and the script edits the text in place. Your original file is never changed.

The script runs without Claude too. It needs Node 18 or newer:

```bash
node skills/deslop-decks/scripts/deslop.mjs scan deck.pptx
```

## Would rather click?

Drop your file at [deslop.pro](https://www.deslop.pro/?ref=github). It's free, needs no account, and your file stays on your computer.

## License

MIT. The script bundles [JSZip](https://github.com/Stuk/jszip) and [xmldom](https://github.com/xmldom/xmldom), both MIT.
