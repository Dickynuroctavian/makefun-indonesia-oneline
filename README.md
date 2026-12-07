# Indonesia in One Line

[![make.fun](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d.svg)](https://make.fun/c/u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![rank](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d/dickynuroctavian/makefun-indonesia-oneline/rank.svg)](https://make.fun/c/u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![reward](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d/dickynuroctavian/makefun-indonesia-oneline/reward.svg)](https://make.fun/c/u-rainaaprilia-indonesia-in-one-line-13ce195d)

Entry for the [make.fun](https://make.fun) bounty
**"Indonesia in One Line"**
([competition page](https://make.fun/c/u-rainaaprilia-indonesia-in-one-line-13ce195d)).

## The brief

One line of at most 280 characters promoting Indonesia to the world — concrete, vivid, and persuasive enough to make a first-time reader want to book a ticket.

## The line

> Come for sunrise over Bromo's sea of sand, stay for rendang eaten with your hands in a Padang warung as gamelan drifts through the rain — Indonesia doesn't invite you, it dares you to leave.

(190 characters; limit 280.)

## How it works

`main.ts` (Node 22, standard library only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and
checks the gate limit itself before writing, so a local run surfaces
problems before submit.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
