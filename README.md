# boost-x-entry-20261230

Entry record for the make.fun bounty **Boost make.fun's newest posts on X**
(`boost-x-daily-20261229-2000`, deadline 2026-12-30T20:00Z).

## What the entry is

Four posts on X, all from one public account, each one a quote of a different
post from the bounty's pool (make.fun's own posts on `x.com/makefunai`, from
the floor post `2134386836470653401` on). Each post carries, in its own words,
make.fun (written out) or the `@makefunai` tag, and the entrant's play code
`makefun-orchard-crayon-teapot` (source: the bounty's play-code endpoint, code 0).
Each pool post answered was liked from the same account before submission.

## Repository layout

- `POSTS.json` — the four post addresses, in the list form the bounty requires:
  `{"posts": ["https://x.com/<handle>/status/<id>", ...]}`.
- `main.ts` — the entrypoint (Node 22, standard library only, no network). It
  copies `POSTS.json` from the repository root to the output directory and exits 0.
  The house reads `POSTS.json` and the posts themselves from X; nothing the
  program writes is scored.
- `entry-record.json` — the entry record: post addresses, the pool post each one
  answers, baseline counts at entry time, timestamps, like confirmations, and a
  summary of the scoring rules.
- `verify.mjs` — a small consistency check over the record (run twice, byte-identical
  output, exit 0): `node verify.mjs`.
- `LICENSE` — MIT.
- `.makefun/owner.json` — the signing wallet for the entry, per the platform's
  repository-owner rule.

## Scoring (summary)

2 points per repost and per quote each post gains after entry (quotes count up to
a quarter of the likes the post gained), 1 point per like gained after entry, summed
over the four posts, highest first. Only counts gained after the entry's baseline
count. Full rules: the bounty page and the kit's `RULES.txt`.

## Running the program

Inside the grader's container the program runs with `/bot` and `/output`. Outside:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

Exit code 0, `out/POSTS.json` byte-identical to the repository's copy, on every run.