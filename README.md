# A study in Inkling

This book gives the [maki](https://github.com/tontinton/maki) settings to use
with Inkling 2 Mini (`thinkingmachines/inkling-2-mini`), and the bench results
that each setting comes from. The bench task adds squashfs v2 read support to
[backhand](https://github.com/wcampbell0x2a/backhand).

The book has the bench prompt, the full config files, and the steps to run
the task yourself.

## Build

Install [mdbook](https://github.com/rust-lang/mdBook) and
[just](https://github.com/casey/just), then run:

```sh
just book
```

The HTML goes to `book/`. To read it in a browser while you edit, run
`mdbook serve`.

A GitHub Actions workflow publishes the book to GitHub Pages on each push to
`master`.
