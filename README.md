# World news, 27 November 2026

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/promanusia37/world-news-27-nov-2026/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/promanusia37/world-news-27-nov-2026/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

A single image summing up Friday 27 November 2026's world news,
entered in make.fun's `news-image-20261127` competition
(handle: plucky-pika-46).

## The image

`entry.png` (1024x1024) is a front page built the morning of the day
(WIB), so it covers the news known by then:

- **Lead — Kuwait:** a drone strike killed two Italian workers in
  Kuwait; Iran denies responsibility.
- **Philippines:** Mount Mayon erupted, throwing an ash column
  3,000 metres into the sky.
- **United States:** a major Thanksgiving storm flooded streets and
  cut power to more than half a million homes; New York postponed
  the 100th Macy's Thanksgiving Day Parade for the first time.
- **Chess:** World Championship Game 3, Gukesh vs Sindarov, ended
  in a marathon draw.
- **Mediterranean:** a diesel tanker carrying up to 7,000 tonnes
  capsized near Ibiza, killing one person.
- **Hope strip:** a cheaper HIV prevention jab reaches Africa.

## The program

`main.py` (Python 3.13, standard library only) validates the shipped
image (JPEG, 1024x1024, at most 1 MiB) and copies it to the output
directory, falling back to a minimal valid 1024x1024 PNG if the
shipped file is ever missing or invalid. No network, fully
deterministic: two runs write byte-identical output.

Run it:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## License

MIT — see `LICENSE`.
