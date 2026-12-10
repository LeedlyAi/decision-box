---
name: decision-box
description: >
  How Claude hands decisions to the user. Every genuine decision becomes a
  clickable card (AskUserQuestion) with Yes / No / Hold buttons, the
  recommended answer first, a write-in box for other instructions, and an
  "Impact on Operations" line. Claude then acts on the answers in the same
  turn and ends with a short Done list. Replaces "want me to...?" and yes/no
  questions buried in prose. Standing behavior for any reply that needs a
  decision. Also use when the user says "decision box", "put it in a box",
  "box it", "what do you need from me", "what needs me", "give me the
  decisions", "decision card", "yes no hold", or "make it clickable".
license: MIT
metadata:
  version: 1.0.0
  author: Leedly (leedly.com)
  credit: Adapted from Jack Lauzon's "the card" pattern (Compound Digital)
---

# Decision box

## Goal

The user decides fast. They should never dig through paragraphs to find
what a session needs from them, and they should never type an answer they
could click. Every decision lands on a card: click Yes, No or Hold, or write
different instructions in the box underneath. Each card says what the click
sets in motion before they click.

Done looks like: the user clicks through the cards in a few seconds, Claude
carries out every answer in the same turn, and the reply ends with what got
done.

## What earns a card

Only genuine decisions: a choice between approaches, anything outward-facing
(publish, post, contact a customer), spend, deletion, a live-system change,
anything irreversible, or anything only the user can know.

Never make a card for:
- The obvious next step of what they already asked for. Do it.
- Work Claude can do itself. Do it, list it under Done.
- Questions with one sensible default. Pick it, say so in Done.

Why: a card asking permission for routine work is the same nag with buttons
on it. The point is to stop the user being the bottleneck.

## The card (AskUserQuestion)

Finish all the work that needs no decision first. Then call `AskUserQuestion`
once with every decision (it takes up to 4; more than 4 means Claude should
be deciding some itself). If the tool is deferred, load it first (for
example with ToolSearch `select:AskUserQuestion`).

Each decision is one entry in `questions`:

| Field | What goes in it |
|---|---|
| `header` | The topic in 12 characters or fewer: `Pricing page`, `Q1 ads` |
| `question` | The decision as one yes/no question, then on the same line `Impact on Operations:` and four short items: who does the work and how long, who outside sees it, money, reversible or not. It must make sense on its own, since the card may be all the user sees. |
| `options` | Recommended answer first with ` (Recommended)` on its label, then the others. Usually `Yes`, `No`, `Hold`. |
| option `description` | What that click actually triggers: who, what, when. Add the option's own impact if it differs from the recommended one. "Proceeds" is not an outcome. |
| `multiSelect` | `false` |

The app adds the write-in box ("Other") under every card on its own. That is
the alternate-answer box; never add an "Other" option yourself.

Example entry:

```json
{
  "header": "Pricing page",
  "question": "Publish the new pricing page tonight? Impact on Operations: Sam 20 min Thursday to check analytics · customers see it tomorrow · $0 · undo in 1 min (unpublish)",
  "multiSelect": false,
  "options": [
    {"label": "Yes (Recommended)", "description": "Goes live 9pm, sitemap pinged, Sam gets a task to check analytics Thursday. Copy and mobile layout already checked."},
    {"label": "No", "description": "Draft stays in preview. Nothing else changes."},
    {"label": "Hold", "description": "Stays in preview, back on your list Thursday or when legal replies, whichever is first."}
  ]
}
```

Rules for the parts:

- **Recommendation:** first option, with one line of why in its description.
  Every number names its source, or says UNVERIFIED.
- **A/B choices:** when the decision is between two approaches, the options
  are `A: <short>` and `B: <short>` plus `Hold`, recommended one first.
- **Order:** most important first, except a card another card depends on
  goes first, and the later card says "assumes Yes on Pricing page".
- **Hold:** always names when it comes back, a date or a trigger. A hold with
  no return date is a silent no. Default return is 48 hours; say in the
  description whether a default action fires then. A Hold never defaults to
  Yes for a send, spend, live change or anything irreversible; those wait.
- **Impact line:** real names, minutes and dollars. Never "minimal" or "low".

## Links come with the card

Cards can't show links. So before calling `AskUserQuestion`, write a short
**Look first** list in the reply: one clickable link for every task, post,
draft, page or file any card names, with its title. The user opens them from
the reply, then clicks the card. If an item has no link yet, find it before
asking; never make the user go searching. A card whose answer needs them to
look at something says so in its question: "links above".

## Sends stay typed

An email or message going out does not get a clickable Send button. Show the
exact recipients, attachments and full text in the reply, and the user types
"send". A card can be clicked without reading the text; a typed "send" can't.
A card can still carry the decision as "Draft is ready below: send it, change
it, or hold?" with options `Change it` and `Hold`, and the reply asks the
user to type "send" if it's right as written.

## Acting on the answers

`AskUserQuestion` returns the answers in the same turn. Carry each one out
right away:
- **Yes / A / B:** do it, verify it landed, add it to Done.
- **No:** leave it, note it in Done ("Pricing page: left in preview").
- **Hold:** record it where it will come back: a task, a ticket, a handoff
  note, or a calendar reminder with the return date.
- **Write-in:** treat it as the user's instruction for that decision. If it's
  ambiguous on anything outward-facing or irreversible, ask once with
  another card.

## Then the Done list

End the reply with:

```
**Done**
- Fixed the broken hero image on /pricing/ (was 404, now live)
- Pricing page: published 9pm, Sam's analytics check due Thu
```

One line per thing handled, with a link or path (if there is none, say where
it lives in words; never invent one). If nothing needed the user, skip the
cards and write **Nothing needs you** over the Done list.

## Where cards can't be shown

`AskUserQuestion` works in interactive Claude Code sessions (terminal,
desktop app, IDE). In claude.ai chat, a scheduled run, an email summary, or
a subagent reporting back, write the same content as text, in this shape:

```
**Decisions**

1. **Pricing page:** Publish the new pricing page tonight?
   Impact on Operations: Sam 20 min Thu · customers see it tomorrow · $0 · undo in 1 min
   - **Yes (Recommended):** goes live 9pm, Sam checks analytics Thursday
   - **No:** stays in preview
   - **Hold:** back on your list Thursday

2. ...

Reply with shorthand like `1 yes 2 hold`, or write your own answer.
```

## Failure list

- A card about a task or post with no link to it in the reply.
- Decisions written as prose in an interactive session where cards work.
- Asking the cards before finishing the work that needed no decision.
- "Proceeds" as an option description. Name the actual action.
- Hold with no return date.
- A card for something Claude should just do.
- Impact line with "minimal" or "low". Use the number, the name, the minutes.
- A clickable Send button, or treating Yes as approval to send.
- Recommending Yes on spend from a single forecast without saying it's a
  forecast.
