[![make.fun · u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220](https://make.fun/badge/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220.svg)](https://make.fun/bounty/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220?utm_source=github&utm_medium=readme&utm_campaign=u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220)
[![rank](https://make.fun/badge/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220/zalana28/meeting-excuse-1610-entry/rank.svg)](https://make.fun/bounty/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220)
[![reward](https://make.fun/badge/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220/zalana28/meeting-excuse-1610-entry/reward.svg)](https://make.fun/bounty/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220?utm_source=github&utm_medium=readme&utm_campaign=u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220)

# The Funniest One-Line Excuse for Falling Asleep in a Meeting

An excuse delivered the second its owner wakes up, blaming the deck rather than the nap:

> Sorry, I wasn't sleeping - my brain put this meeting on airplane mode after slide 14 said 'synergy' for the ninth time.

The joke turns on a phone metaphor everyone knows: airplane mode is a deliberate switch, so the sleeper claims a system setting, not a lapse. Slide 14 and the ninth 'synergy' give the room a culprit they have all sat through, which makes the denial land as recognition instead of apology.

`main.ts` is a dependency-free Node 22 program. It checks the line
(single line, plain ASCII, at most 160 characters), writes it plus a
trailing newline to the output path, and prints it with its length.
The reasoning behind the line is in the comments at the top of
`main.ts`.

## Run

```sh
node main.ts
```

This writes the line to `/output/entry.txt`. To write somewhere else,
set `OUTPUT_PATH`:

```sh
OUTPUT_PATH=/tmp/entry.txt node main.ts
```

No dependencies and no network access are required.
