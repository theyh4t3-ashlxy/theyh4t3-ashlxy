# anthropic pricing (and the 30% tokenizer hike)

anthropic advertises price cuts on `sonnet 5.5` (`$2/$10`, same as `sonnet 5.6`), `opus 5.5` (`$4/$20`, same as `opus 5.6`), and `haiku 5.5` (`$0.10/$0.50`).

then go check the footnote on `platform.claude.com/docs/en/about-claude/pricing`. claude `4.7+` and `mythos preview` switched to a newer tokenizer credited with `"improved performance on a wide range of tasks"`. that tokenizer outputs `"approximately 30% more tokens for the same text"` (`1.3x`). it also says `"the exact increase depends on the content and workload shape."` batch api gives `50%` off and cache hits run `0.05x` on `5.5` and `5.6` separately if your workload fits that.

run the base prices back through old-tokenizer tokens for the exact same text:
- `sonnet 4.6` (`$3` / `$15`) to `sonnet 5.5` (`$2` / `$10`) looks like a **`33.3%`** cut. at `1.3x` tokens you pay `$2.60` / `$13.00`, which is **`13.3%`** off.
- `opus 4.6` (`$5` / `$25`) to `opus 5.5` (`$4` / `$20`) looks like a **`20%`** cut. at `1.3x` tokens you pay `$5.20` / **`$26.00`**, which is **`4%` more** than `opus 4.6`.
- `fable 5.2` runs `$8/$40` (`$16/$80` fast mode, same as `mythos 5.2`). compare that to `haiku 5.5` under `100k` tokens (`$0.10/$0.50`, jumping `5x` to `$0.50/$2.50` past `100k`). `fable` output is **`80x`** higher (`160x` fast mode).
- `deepseek v4 pro` runs `$1.32` / `$3.96` peak (`$0.66` / `$1.98` off-peak after their hike from `$0.87`). `opus 5.5` (`$20`) is already **`5.05x`** deepseek peak output (`10.1x` off-peak). multiply by `1.3x` and it's **`6.57x`** peak (`13.1x` off-peak).

consumer plans are `$20/mo` pro (`$17` annual) with tight walls, `$100/mo` max (`5x` pro), and `$200/mo` ultra (`10x` pro weekly, which lifts the 5-hour session cap for verified accounts).

calling a `4%` markup on `opus 5.5` a discount works fine until someone scrolls to the footnote. (ipo and pacing posts are in [`DARIO.md`](DARIO.md).)
