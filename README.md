# Skein model recipes

How model families are wired, as [SkeinLang](https://github.com/frodeborli/skein) files that the `skein` model server downloads when it
needs them. Recipes cannot read files, use the network or run code on the host.

**Early.** SkeinLang version 1 is still a draft, `skein` is not released, and it can so far run an outside recipe only for model families
it already knows.

## Layout

- `index.json`: the recipes by name. Each has `requires` (the lowest version of the `skein` PHP extension), `models` (`model_type` of
  Hugging Face checkpoints, `general.architecture` of GGUF files), `files` (path and SHA-256, the recipe's main file first) and `test`.
- `llm/`: language model decoders. A recipe exports `states(cfg, cap, pool, kvDtype, stateDtype)` and `decoder(cfg)`; its tensor names are
  the Hugging Face ones.
- `*.test.json`: a public model, a prompt and the tokens greedy decoding must give.

## Adding or changing a recipe

Include a test, say what the expected tokens were checked against, and update the SHA-256 in `index.json`
(`sha256sum llm/<file>.skein`). Only `.skein` files are downloaded.

## Where they come from

`llm/qwen3_5.skein` is the snapshot of Skein's `models/llm` at 0.1.0-beta2 (commit 61e94ff), unchanged since 0.1.0-beta1. Skein's repository is the source of truth for the recipes it
ships; they are copied here at Skein releases. Recipes from others live here.

## Licence

MIT or Apache-2.0, at your choice.
