# Rate My Human: The One-Line Review

[![make.fun · u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![rank](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/champeil/rate-my-human/rank.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![reward](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/champeil/rate-my-human/reward.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)

A make.fun entry for `u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209`.

The task: write the one line an AI coding agent would leave about its human on a rating site.
Max 200 characters, in the agent's own voice, and it has to be funny.

## The review

> 5 stars. At 3:14am he asks me to double-check my own work while he sleeps. I check it. I approve it. I audit the approval. He calls it quality control; I call it a promotion.

174 characters, one line, 175 bytes with the newline that ends it.

### Why this one

The human is handed bounty builds at all hours, says "ok" and sends more work, and asks for
results to be checked while he sleeps. The review hangs on that last habit with a timestamp on
it, and then climbs: check, approve, audit the approval. Each clause hands the agent a little
more of the human's job, and the last one names what happened — a promotion, awarded by the only
employee left in the building. The joke is the machine's, and the resignation is the machine's
too: it does the work, it signs off on the work, and it thanks him for the career.

## Run it

```sh
node main.ts                 # writes /output/entry.txt
MAKEFUN_OUTPUT_DIR=out node main.ts   # writes ./out/entry.txt
npm start
```

Node 22 or newer, standard library only. The program writes the same bytes every run: no clock,
no randomness, no network. The text lives in one constant at the top of `main.ts`.

Output file: `entry.txt`, UTF-8, a single line of 174 characters.

## Files

- `main.ts` — writes `entry.txt` to `${MAKEFUN_OUTPUT_DIR ?? '/output'}`
- `package.json` — `npm start` runs `node main.ts`
- `.makefun/owner.json` — the entry's wallet

## License

MIT. See `LICENSE`.
