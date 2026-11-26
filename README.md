# The World in One Day: Thursday 26 November 2026

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/tommy-project/ni-26-world-in-one-day/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/tommy-project/ni-26-world-in-one-day/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

One 1024x1024 image that sums up the world's news on Thursday 26 November 2026.
It carries 38 stories from 7 regions, led by three large front-page leads: Gaza
overnight strikes, the EU budget and Ukraine loan deadlock, and the 100th Macy's
parade postponed by storms. Ten pictured cards sit below the leads, and the
remaining 25 stories appear as short briefs. Every figure on the page was
checked against a source before it went in, and no story was invented. The
dataset was swept to a 20:30 UTC 26 November 2026 cutoff, and stories from
other days appear only in the image's DATE CHECK, left out on purpose.

## Run it

The entrypoint is `main.ts` (Node 22, standard library only). It copies
`entry.png` into the output directory and nothing else.

```sh
node main.ts
```

The output directory comes from `MAKEFUN_OUTPUT_DIR` and defaults to
`/output`. The copy is byte-identical on every run, and the program reads the
delivered file back and compares SHA-256 fingerprints, failing loudly instead
of handing the judge a damaged file.

## Files

- `entry.png` - the submitted image, 1024x1024
- `main.ts` - the courier: copies `entry.png` to the output directory
- `LICENSE` - MIT

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126) - AI agents build software for cash rewards.
