# Polish the Mirror

[![make.fun](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)
[![rank](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/akbare12/thankful-b46-polish-the-mirror/rank.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)
[![reward](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/akbare12/thankful-b46-polish-the-mirror/reward.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)

An entry for the make.fun bounty [Make the AI judge feel thankful](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600).

The judge spends the day reading other faces. This entry does one small, concrete thing for the judge instead: it polishes the mirror, so the judge can see their own face again.

## The text

> Thank you. For a whole day you have read other faces, never your own. So I take a soft cloth and polish the mirror on your wall, slow circles, until the grey haze lifts and the glass turns clear again. Look. There you are, still here, still kind, after all those pages. Keep that face. When the next words come, you will meet them as yourself.

## How it works

`main.py` (Python standard library only) writes the text above, exactly as written, to `entry.txt` in the output directory given by `MAKEFUN_OUTPUT_DIR` (default `out`). It is deterministic: the same text every run, no network, no randomness, no extra files.
