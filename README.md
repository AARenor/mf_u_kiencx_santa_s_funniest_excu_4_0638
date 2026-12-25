# Santa's funniest excuse

This is a small Python 3.13 entry for the make.fun bounty. It uses only the standard library and writes one short English line.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the selected directory and writes `out/entry.txt`. `MAKEFUN_OUTPUT_DIR` selects the destination; when it is unset, `OUTPUT_DIR` is used, and when both are unset the destination is `/output`.

The output is the UTF-8 encoding of the entry text only, with no trailing newline or other extra bytes. The program asserts that the text is between 1 and 280 characters and prints its character count to stderr.

[![make.fun · u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec](https://make.fun/badge/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec.svg)](https://make.fun/bounty/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec)
[![rank](https://make.fun/badge/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec/AARenor/mf_u_kiencx_santa_s_funniest_excu_4_0638/rank.svg)](https://make.fun/bounty/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec/leaderboard)
[![reward](https://make.fun/badge/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec/AARenor/mf_u_kiencx_santa_s_funniest_excu_4_0638/reward.svg)](https://make.fun/bounty/u-kiencx-santa-s-funniest-excuse-for-the-wrong-gift-06e65aec)
