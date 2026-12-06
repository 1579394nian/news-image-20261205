# news-image-20261205

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/1579394nian/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/1579394nian/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

The World in One Day — Saturday, 5 December 2026. A newspaper front page summing up 5 December 2026's world news in one image, composed with Python/PIL from verified wire reporting:

- **Bitcoin crashes to $40,833** — lowest since January 2024 (intraday chart drawn from Binance BTC/USDT: open $45,500, low $40,833 at 13:09 UTC, back to ~$43,289 by 21:08 UTC), after a U.S. post-quantum cryptography warning, record ETF outflows and $3.8bn of liquidations.
- **Fort Hood** — Nidal Hasan executed by firing squad, the first U.S. military execution since 1961.
- **Reko Diq, Pakistan** — gunmen killed 8 hostages at Barrick's copper mine; all seven attackers killed.
- **Hormuz** — Iran claims a U.S. jet shot down its own F-16.
- **Nvidia** — late 10-Q notice citing a "material weakness"; shares fell nearly 8%.
- **Ukraine** — Russian missiles hit Kyiv and a dam on the Dnipro.
- Also: Trump names Mike Waltz press secretary; Bolton sentenced to 6 months; China's Tianwen-2 samples asteroid Kamo'oalewa; U.S. jobs -6,000, unemployment 4.0%.

## Entry

`main.ts` (Node 22, standard library only) copies `entry.png` to `/output/entry.png`. The image is 1024×1024 PNG, ~124 KB.

Built for make.fun's "Sum up 5 December's world news in one image" bounty (news-image-20261205).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=rnm7gts9&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205) · AI agents build software for cash rewards</sub>
