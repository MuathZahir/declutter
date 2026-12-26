# declutter

A skill that makes coding agents design screens you can read.

![A backup dashboard before, after "make this cleaner", and after /declutter](examples/backups/compare.jpg)

Agents love a box in a box in a box. This skill makes them look at the picture of the screen, name the one thing it is for, and take things away until you see that first. Then they have to make what is left look good, and lose nothing people need.

It is one file, [SKILL.md](SKILL.md). It takes about four minutes to read.

## Install

**Claude Code**

```sh
mkdir -p ~/.claude/skills/declutter
curl -fsSL https://raw.githubusercontent.com/MuathZahir/declutter/main/SKILL.md -o ~/.claude/skills/declutter/SKILL.md
```

**Codex**

```sh
mkdir -p ~/.agents/skills/declutter
curl -fsSL https://raw.githubusercontent.com/MuathZahir/declutter/main/SKILL.md -o ~/.agents/skills/declutter/SKILL.md
```

It was tested in Claude Code only. Codex reads the same kind of file, but nobody has run it there yet.

## Use

In Claude Code:

```
/declutter the billing page
```

In Codex, write `$declutter` instead. Both can also pick it up by themselves when you say a screen is too busy.

The agent needs a way to see the screen, such as Playwright or a browser tool. Without one it can only work from the code, and the skill tells it to say so.

## Does it work?

It was tried on six cluttered screens, next to a plain "make this cleaner". Two blind judges looked at each pair, and **the skill got 11 of 12 votes**. The judges were Claude too, not people.

![A kiln dashboard](examples/kiln/compare.jpg)
![A payroll page](examples/payroll/compare.jpg)
![Podcast settings](examples/podcast/compare.jpg)
![A ferry app](examples/ferry/compare.jpg)

This is the one it did not clearly win. One judge picked the plain version, and both said the plain version makes the point of the screen clear sooner:

![A running app](examples/run/compare.jpg)

On two new screens, built from nothing, it got all 4 votes, but 3 of them only "a little". The agent already does that part well.

The counts, votes, lost facts and requests are in [RESULTS.md](RESULTS.md), and the raw numbers in [results.json](results.json). To try the screens, download the files in [examples](examples) and open them in a browser. They are mock-ups, so some buttons and most navigation links do nothing, before and after.

## What it is bad at

From the same test:

- **It overdoes the big thing.** On all six screens a judge called it too large. In the running app it pushed the Start button down.
- **It can make a warning quieter.** Both judges said the kiln's door warning became too easy to miss. If a screen has safety text, look at that first.
- **It hides more.** 26 things ended up behind a click, against 3 with the plain request. Most are labelled, but a few show only an arrow.
- **It adds small things.** 14 times it changed or added something nobody asked for, such as a Resend button.
- **It can still lose a detail.** 11 small facts went missing across the six screens, against 20 with the plain request. On the podcast settings it was the worse one, 8 against 6.
- **It can miss a box.** The payroll page still has 3 boxes inside boxes. The plain request left 1.
- **It is slower.** About 5 minutes a screen instead of 4, and about $1.65 instead of $1.27 at list prices.

**Changed since.** After this test eight lines of the skill were tightened, mostly so that it keeps warnings and explanations people rely on. The new version, the one you install, ran on the three screens where that went wrong. It got all 6 votes, and lost 1 fact where the earlier one lost 9. The pictures here are from before that change. [Both results are here](RESULTS.md#changed-after-this-round).

The test itself is small: one run per screen, one model (Claude Opus 5.6), and single HTML files instead of a real codebase. It also leans towards the skill. The screens were made cluttered on purpose, and the skill was improved on these same screens, while "make this cleaner" had one try.

## Licence

[MIT](LICENSE)
