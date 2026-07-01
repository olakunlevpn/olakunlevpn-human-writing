# Human Writing

[![GitHub stars](https://img.shields.io/github/stars/olakunlevpn/olakunlevpn-human-writing?style=flat-square)](https://github.com/olakunlevpn/olakunlevpn-human-writing/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg?style=flat-square)](LICENSE.md)

Make your AI agent write like a person, not a language model. This skill strips the tells that give AI text away -- em-dashes, "delve", perfect three-item lists, throat-clearing intros, and sentences that all run the same length -- so the output reads as something a human actually wrote.

This is an agent skill that works with Claude Code, Cursor, Cline, Gemini CLI and 40+ other AI coding agents.

## Installation

```bash
npx skills add olakunlevpn/olakunlevpn-human-writing
```

## The Problem

You ask an AI to write a blog post or an email, and it comes back polished but obvious. Readers can feel it even when they can't name it. The usual suspects:

- Em-dashes everywhere, plus semicolons no one uses in casual writing
- "It's worth noting", "in today's fast-paced world", "delve into", "seamless", "elevate"
- Everything grouped in threes: fast, clean, and reliable
- Every sentence the same mid-length, so the rhythm is flat
- A warm-up first sentence that says nothing before the real point
- Bold on every other phrase

None of it is wrong, exactly. It just reads like a machine. That's the problem this fixes.

## The Solution

The skill runs your draft against a checklist built from the actual statistical fingerprints of AI writing. It kills the banned words, breaks the triads, varies sentence length on purpose, cuts the throat-clearing, and forces contractions and a little personality back in. The result sounds like a person with an opinion, not a model hedging its bets.

## How to Use

The skill auto-triggers when your agent detects a writing or editing task. You can also invoke it directly:

**Write something new that should sound human:**
```
Write a launch email for our new pricing. Make it sound like a real person, not AI.
```

**Humanize existing text:**
```
Rewrite this so it doesn't sound like ChatGPT: [paste text]
```

**Quick command:**
```
/humanize [paste text, or leave blank to apply to the last thing you wrote]
```

**Match a voice:**
```
Rewrite this in my voice. Here are two things I've written before: [samples]
```

The agent removes the AI tells, varies the rhythm, drops the banned phrases, and runs a six-point self-check before handing the draft back.

## The Rules

**Punctuation.** No em-dashes. No semicolons in casual copy. One space after a period. Don't mix straight and curly quotes.

**Banned words.** delve, leverage, utilize, robust, seamless, elevate, boast, testament, realm, landscape, tapestry, embark, foster, harness, unlock, empower, streamline. Plus "it's worth noting", "in today's fast-paced world", "a myriad of", and filler like simply, just, really, very, actually, basically.

**Structure.** Break the rule of three. Vary sentence length hard, long then short then a fragment. Start some sentences with And, But, So, or Because. Let lists be a little uneven.

**Openers and closers.** No "In conclusion". No restating the question. First sentence carries real information. Cut "I hope this helps".

**Voice.** Contractions always. Concrete over abstract. State uncertainty plainly. Let some opinion through.

**Formatting.** No emoji unless the user went first. Don't bold every phrase. Let short writing flow instead of a heading per paragraph.

## The Self-Check

Before anything ships, the skill runs six passes:

1. Remove every em-dash.
2. Replace every banned word.
3. Break up any run of 3 or more same-length sentences.
4. Convert at least half the triads to non-threes.
5. Cut the first sentence if it clears its throat instead of informing.
6. Confirm at least one contraction per paragraph.

Pass all six and the draft is ready.

## Example

Before:

> In today's fast-paced world, it's important to note that leveraging the right tools will elevate your workflow, helping you delve into productivity, efficiency, and success.

After:

> Most productivity tools are noise. A few aren't. The trick is knowing which few save you time and dropping the rest. That's it.

Shorter. Uneven. Opinionated. Every banned word gone.

## Where It Fits

This skill pairs with the rest of the set:

- **olakunlevpn-human-writing** (this one) -- makes prose read as human-written
- **olakunlevpn-root-cause-skills** -- proves the root cause before any code change
- **olakunlevpn-meta-cognitive-verification** -- audits a build against its plan from 7 perspectives

Use this one any time the deliverable is words a person is meant to have written.

## Files

```
SKILL.md        # Main skill file (loaded by AI agents)
```

## Contributing

Found an AI tell that should be on the banned list? Open an issue or a pull request.

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
