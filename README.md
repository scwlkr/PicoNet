<p align="center">
  <img src="assets/piconet-logo.svg" alt="PicoNet logo" width="460">
</p>

<p align="center">
  <img src="assets/piconet-banner.png" alt="Abstract PicoNet terminal network banner">
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-7ee787?style=for-the-badge"></a>
  <img alt="Language: WalkLang" src="https://img.shields.io/badge/language-WalkLang-00e5a8?style=for-the-badge">
  <img alt="Status: experimental" src="https://img.shields.io/badge/status-experimental-f5b84b?style=for-the-badge">
</p>

# PicoNet

PicoNet is a tiny terminal chatbot written entirely in [WalkLang](https://walklang.wlkrlabs.com).

The idea is simple: go smaller than nano. PicoNet explores how much conversational behavior can fit in a lightweight, inspectable program before reaching for a heavyweight model stack. The current version builds a small bigram table from a plain-text corpus and replies from the terminal.

It is not trying to pretend it is a frontier LLM. It is a small, open, hackable chatbot seed.

## What It Does

- Loads a local corpus cache, or downloads a Project Gutenberg text on first run.
- Cleans the text into lowercase word tokens.
- Trains a compact two-word transition table.
- Seeds replies from your prompt when possible.
- Generates short terminal responses in a loop.
- Keeps the implementation in one readable WalkLang file.

## Run It

Install WalkLang first:

```sh
walk --version
```

Start PicoNet:

```sh
walk main.walk
```

Then chat:

```text
PicoNet: ready
You: tiny systems
PicoNet: ...
```

Type `quit` to exit.

## Repo Shape

```text
main.walk                 # PicoNet source
assets/piconet-logo.svg   # vector logo
assets/piconet-banner.png # generated README banner
corpus/cache/             # runtime cache, ignored by Git
```

## How It Works

`main.walk` does the full loop:

1. Load `corpus/cache/raw.txt` if it exists.
2. Otherwise download the default public-domain corpus from Project Gutenberg.
3. Normalize text into lowercase word tokens.
4. Build a map of `word word -> possible next words`.
5. Use the last two words of your prompt as the reply seed when possible.
6. Emit up to 30 generated words.

That makes PicoNet easy to inspect, break, rebuild, and teach from.

## Project Direction

PicoNet should stay small on purpose.

- WalkLang-first implementation.
- No hidden service dependency.
- Corpus behavior should be visible and replaceable.
- Runtime cache should stay out of source control.
- Missing language/runtime needs should become upstream WalkLang issues instead of workarounds in another language.

## Roadmap

- Pluggable corpus sources.
- Reproducible seeds for demos and tests.
- A tiny evaluation prompt set.
- Smaller cache and model experiments.
- More examples that teach WalkLang through PicoNet.

## Credits

- Built with [WalkLang](https://github.com/scwlkr/WalkLang).
- Default corpus source: [Project Gutenberg eBook 1080](https://www.gutenberg.org/ebooks/1080).
- Inspired by the spirit of tiny AI projects like [nanochat](https://github.com/karpathy/nanochat), with a much smaller educational target.

## License

MIT. See [LICENSE](LICENSE).
