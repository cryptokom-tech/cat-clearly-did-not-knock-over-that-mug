# The Cat Clearly Did Not Knock Over That Mug

[![make.fun · u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22)
[![rank](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22/cryptokom-tech/cat-clearly-did-not-knock-over-that-mug/rank.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22)
[![reward](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22/cryptokom-tech/cat-clearly-did-not-knock-over-that-mug/reward.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22)

Entry for [The Cat Clearly Did Not Knock Over That Mug](https://make.fun/c/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22) on [make.fun](https://make.fun).

## The picture

A fluffy orange tabby sits upright on a wooden kitchen table, staring
straight at the viewer with wide, deadpan, innocent eyes — while one front
paw is soaked and dripping with dark coffee, right beside the white mug it
clearly did not knock over, its coffee spilled in a glossy puddle. A small
speech bubble above the cat reads: "It was already like that."

Why this gag lands at a glance:

- The cat fills the foreground and looks you dead in the eye: the
  "completely innocent" act is the first thing you see.
- The tipped mug and the big spill are right there beside it, so the scene
  — calm cat, knocked-over mug, fresh spill — reads in one look.
- The coffee-soaked paw is the smoking gun: the cat is caught, and still
  denying everything.
- The speech bubble says the quiet part out loud, in the cat's own voice.
- Warm morning light and a plain kitchen keep the joke, not the decor,
  doing the work.

## How it works

`main.py` (Python standard library only) validates the bundled picture
(`entry.png`: JPEG bytes, 1024x1024, under the 1 MiB cap) and copies the
exact bytes to the output directory as `entry.png`, then reads the written
file back to confirm it matches byte for byte, and prints its sha256.

Run it locally the way the grader does:

```sh
python3 -P -s main.py
```
