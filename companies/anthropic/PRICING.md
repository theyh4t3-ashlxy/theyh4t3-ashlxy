# anthropic pricing (and the 30% tokenizer hike)

anthropic advertises price cuts on `sonnet 5.5` (`$2/$10`, same as `sonnet 5.6`), `opus 5.5` (`$4/$20`, same as `opus 5.6`), and `haiku 5.5` (`$0.10/$0.50`).

buried in `platform.claude.com/docs/en/about-claude/pricing` is the footnote stating claude `4.7+` (and `mythos preview`) uses a newer tokenizer producing `"approximately 30% more tokens for the same text"` (`1.3x`).

re-price the "cuts" in old-tokenizer tokens for identical text:
- `sonnet 4.6` (`$3` in / `$15` out) to `sonnet 5.5` (`$2` in / `$10` out) reads as a **`33.3%`** cut. at `1.3x` tokens the same prompt and output costs `$2.60` in / `$13.00` out, a **`13.3%`** discount.
- `opus 4.6` (`$5` in / `$25` out) to `opus 5.5` (`$4` in / `$20` out) reads as a **`20%`** cut. at `1.3x` tokens you pay `$5.20` in / **`$26.00` out** on identical text, **`4%` more** than `opus 4.6`.
- `fable 5.2` runs `$8/$40` (`$16/$80` fast mode, same pricing as `mythos 5.2`). next to `haiku 5.5` under `100k` tokens (`$0.10/$0.50`, jumping `5x` to `$0.50/$2.50` past `100k`), `fable` output costs **`80x`** more (`160x` in fast mode).
- next to `deepseek v4 pro` (`$1.32` in / `$3.96` out peak, `$0.66`/`$1.98` off-peak after their hike from `$0.87`), `opus 5.5` (`$20`) is **`5.05x`** deepseek peak output (`10.1x` off-peak) before counting the tokenizer change, and **`6.57x`** peak (`13.1x` off-peak) after multiplying by `1.3x`.

consumer plans run `$20/mo` pro (`$17` annual) with tight usage walls, `$100/mo` max (`5x` pro), and `$200/mo` ultra (`10x` pro weekly, required to lift the 5-hour session cap on verified accounts).

calling a `4%` net markup on `opus 5.5` a discount works as long as nobody reads past the hero table. (for the ipo and "pacing" essays sitting above that billing sheet, see [`DARIO.md`](DARIO.md).)
