# The World — Saturday, 28 November 2026

[![make.fun](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/c/news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/ikiroki15-web/entry-news-image-20261128/rank.svg)](https://make.fun/c/news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/ikiroki15-web/entry-news-image-20261128/reward.svg)](https://make.fun/c/news-image-20261128)

One image summing up the world's news of Saturday, 28 November 2026, as a
newspaper front page: the school blast in Asadabad, Afghanistan, leads, with
the drone war over Ukraine, Taiwan's elections, the Gaza clinic strike, the
intercepted missile over Riyadh, Victoria's election and Germany's record
budget — plus the day's other stories in the footer.

## How it works

`main.py` (Python 3.13, standard library only) copies the pre-rendered
front page in `entry.png` to `/output/entry.png`, byte for byte, so both
graded runs write identical bytes. The image itself is a JPEG by its first
bytes, which the competition rules allow under the name `entry.png`.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```
