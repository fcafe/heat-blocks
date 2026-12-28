# Heat Blocks: LP blueprint

See what a landing page actually says, in order.

Give Claude a landing page and this plugin returns an **LP blueprint**: every message on the page from top to bottom, the job each one does, what backs it up, and what is worth testing next. It reads long, image-only mobile pages as well as ordinary HTML.

## What you get

| # | Role | Message in one line | What backs it up on the page |
| --- | --- | --- | --- |
| 1 | Opening | A desk lamp that lights the desk and not the whole room | Product photo, no measurement |
| 2 | Problem | Overhead light leaves glare on your screen | Claim only |
| 3 | Product | Three brightness steps and a clamp mount | Spec table |
| 4 | Offer | One price, delivery included | Price and delivery terms |

*Made-up example.* After the table you get a few observations tied to block numbers, and two or three things to test.

## Install

In Claude Code:

```
/plugin install heat-blocks --marketplace fcafe/heat-blocks
```

## Try it

- "Make an LP blueprint of this screenshot."
- "Here is our sales page HTML. What does it say, in what order, and which claims have nothing behind them?"
- "Compare these two landing pages message by message."
- "Turn this page into a blueprint as JSON so I can hand it to another agent."

Screenshots work best as one full-page mobile capture. If a page is behind a login or refuses automated access, paste the text or attach a screenshot.

## What it will not do

- Guess how far people read, where they left, or how much a change will lift sales. A page alone cannot show that. If you share real analytics, it matches them to the blocks.
- Make up reviews, numbers or certifications in suggested copy. Missing facts are marked `[needs source]`.
- Name a winner between two pages without data.

## Privacy

The plugin is one text file of instructions. It has no server, no scripts and no connectors, and sends nothing to us. Your page is handled by Claude under your own Claude settings.

## Troubleshooting

- **Blocks look too coarse or too fine**: ask for "more detail in blocks 4 to 8" or "merge blocks that make the same point".
- **Small text was missed**: attach the page in two or three sharper sections.
- **Something is wrong**: open an issue at https://github.com/fcafe/heat-blocks/issues. Please do not post private pages or customer data there.

## Who makes it

fcafe, Inc. (Japan), the team behind [Heat Blocks](https://heat-blocks.com/lp-blueprint?ref=github). MIT license.
