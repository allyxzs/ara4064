# Contributing — ARA 4064 · Guide

Thanks for helping! / Obrigado por ajudar! / ¡Gracias por ayudar!

## Setup
- Crystal (latest stable) and Node 20.
- Open `index.html` in a browser — no build step, no account, data stays local.

## Checks
```sh
crystal spec
node tests/run.mjs
crystal run src/demo.cr
```

## Guidelines
- Keep it local-first and trilingual: sync EN/PT/ES strings and READMEs.
- Crystal is the primary language: core logic in `src/ara4064.cr`, specs in `spec/`.
- Small, focused commits with conventional prefixes (`feat:`, `fix:`, `docs:`, `chore:`).
