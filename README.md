# Decision Box

**Stop reading walls of text to find the three things Claude needs from you.**

Decision Box is a Claude Code skill. Every decision Claude needs from you lands on a clickable card: Yes, No or Hold, with the recommended answer first and one line called **Impact on Operations**. That line tells you who does the work, who outside sees it, what it costs, and whether you can undo it.

You click. Claude does the work in the same turn and ends with a short list of what got done.

<!-- TODO before going public: add examples/demo.gif (wall of text, then three cards clicked) and uncomment:
![Decision Box demo](examples/demo.gif) -->

## Before and after

**Before:** a long session ends with pages of findings. Somewhere around paragraph six: "Want me to go ahead?" You scroll back, hunt for every question, and type out answers.

**After:**

```
Pricing page
Publish the new pricing page tonight?
Impact on Operations: Sam 20 min Thu · customers see it tomorrow · $0 · undo in 1 min

  ( ) Yes (Recommended)  Goes live 9pm, sitemap pinged, Sam checks analytics Thursday
  ( ) No                 Draft stays in preview. Nothing else changes.
  ( ) Hold               Back on your list Thursday or when legal replies
  [ write your own answer ]
```

Then:

```
Done
- Fixed the broken hero image on /pricing/ (was 404, now live)
- Pricing page: published 9pm, Sam's analytics check due Thu
```

## Install

In Claude Code:

```
/plugin marketplace add LeedlyAi/decision-box
/plugin install decision-box@leedly
```

Or copy `plugins/decision-box/skills/decision-box/` into `~/.claude/skills/`.

**Make it a standing habit.** Skills load when Claude thinks they apply. To get cards on every decision, add this line to your `CLAUDE.md`:

```
Every reply that needs a decision from me goes through the decision-box skill: clickable Yes / No / Hold cards, recommended answer first, Impact on Operations line, then Done.
```

## The rules it follows

- **Only real decisions get a card.** Anything with an obvious next step or a sensible default, Claude just does and lists under Done.
- **Up to 4 cards at a time.** More than that means Claude should be deciding some itself.
- **Recommended answer first**, with one line of why.
- **Hold always has a return date.** A hold with no date is a silent no.
- **Links come before the cards**, so you never go hunting for the thing you're approving.
- **Emails and messages are never a button.** You see the exact text and type "send".
- **Works without cards too.** In claude.ai chat or scheduled runs, the same decisions come back as a numbered list you answer with `1 yes 2 hold`.

## Where it works

Clickable cards need the `AskUserQuestion` tool: Claude Code in the terminal, the desktop app and IDE extensions. Everywhere else the skill falls back to the text version.

## Credit

Adapted from **Jack Lauzon's** "the card" pattern at Compound Digital. We turned it into a skill and every Claude session at Leedly runs on it.

## About

Built by [Leedly](https://leedly.com), a marketing agency that runs on Claude. More free tools: [leedly.com/how-to-ai](https://leedly.com/how-to-ai/).

MIT licensed. Use it, fork it, change it.
