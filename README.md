# research

**Notes and experiments behind [CogOS](https://github.com/myrgic/cogos): why we think the
context around a model matters as much as the model.**

These are working notes from Myrgic Labs. They argue a position, propose designs and show
early measurements. None of them has been peer reviewed. If you know earlier work we
should cite, please [open an issue](https://github.com/myrgic/research/issues).

## Where to start

**[The thesis](eaefm/thesis.md)** is the main argument. What a model puts out is limited
by what it is given, so choosing the right context before the model runs
("externalized attention"), and setting how it should behave ("executive function
modulation"), can count for more than a larger model. It is written as a claim that can
be tested, and the numbers in it are preliminary.

**[Second-order observability](https://myrgic.com/research/second-order-observability/)**
asks what watches the monitoring system. It is a note on our site, with a paper in
progress.

## What's here

| | What it is | State | Checked |
|---|---|---|---|
| [eaefm/thesis.md](eaefm/thesis.md) | The argument above | Position, with preliminary numbers | 2026-05-08 |
| [loro/framework.md](loro/framework.md) | "Low-rank observer": one way to see three known techniques (LoRA, per-layer embeddings, tiny recursive models) as the same pattern | Proposal | 2026-05-08 |
| [loro/PIPELINE.md](loro/PIPELINE.md) | How to train a small model on your own Claude Code sessions, so that it ranks which documents matter. The code is beside it. | Working code, research quality | |
| [src/](src/) | "Self-referential closure": equations for a system that keeps a model of itself, and where the same shape turns up | Proved for the case stated, conjecture beyond it | 2026-05-08 |
| [poc/](poc/) | Two designs: idle machines doing useful inference, and measuring whether notes agree | Designs, no results | 2026-04-07 |

"Checked" is when the claims were last gone over, not when the file last changed.

`src/` is part of a wider framework that isn't published here. Parts of that are
conjecture, and some have been refuted by our own review. [Its README](src/README.md) says what is left out and why.

## License

[MIT](LICENSE)
