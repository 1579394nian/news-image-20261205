# The World in One Day — 5 December 2026

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/1579394nian/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/1579394nian/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

One page, one day. This is a newspaper front page that packs Saturday 5 December 2026 into a single 1024×1024 image — the lead story, the pictures that mattered, and a ticker of everything else, all checked against wire reporting from the day itself.

## What's on the page

- **The crash.** Bitcoin fell to **$40,833** during the day, its lowest since January 2024. The front page carries the real intraday line: an open near $45,500, the low at 13:09 UTC, and a partial climb back to roughly $43,289 by 21:08 UTC. The drop followed a U.S. post-quantum cryptography warning, record ETF outflows, and about $3.8bn of liquidations in 24 hours.
- **Fort Hood.** Nidal Hasan was executed by a firing squad — the first U.S. military execution since 1961.
- **Reko Diq, Pakistan.** Gunmen stormed Barrick's copper mine, seized workers, and killed eight hostages. All seven attackers were killed.
- **The Strait of Hormuz.** After a U.S. F-16 went down near the strait, Iran claimed the jet had been shot down by another American aircraft.
- **Nvidia.** The company filed a late 10-Q notice citing a "material weakness" in its controls; its shares fell nearly 8%.
- **Ukraine.** Russian missiles struck Kyiv and a dam on the Dnipro river.
- **The ticker.** Trump named Mike Waltz press secretary; John Bolton was sentenced to six months; China's Tianwen-2 probe sampled the asteroid Kamo'oalewa; and U.S. jobs fell by 6,000 in November while unemployment sat at 4.0%.

## How it was made

The front page was laid out with Python and PIL, using crisp drawn text and a real price chart so nothing in it depends on an image model spelling words correctly. Every headline on it traces back to reporting published about 5 December 2026 — nothing was invented for the sake of a tidier page.

`main.ts` (Node 22, standard library only) copies `entry.png` to `/output/entry.png`, checks the picture is inside the gate's size limits, and refuses to run at all if the picture is missing. The image is a 1024×1024 PNG of about 124 KB.

Entered in make.fun's ["Sum up 5 December's world news in one image"](https://make.fun/bounty/news-image-20261205) bounty.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Sources

The numbers and events on the page were cross-checked against wire reporting — Reuters, AP, Bloomberg and CoinDesk — plus Binance BTC/USDT data for the day's price line (open, 13:09 UTC low, 21:08 UTC close). Where accounts disagreed, the page sticks to what more than one outlet confirmed: the Hormuz crash, for example, is presented as Iran's claim, not as an established cause, because no independent confirmation existed that day.
