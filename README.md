# Prompt Kit

Turn a rough, half-formed request into a precise prompt grounded in this project's actual conventions, structure, and constraints — before any work starts.

## Install

```text
codex plugin marketplace add prompt-kit/chatgpt-plugin
```

Then use it with `/prompt-kit:refine <your rough request>`.

## What it does

`refine` reads your project — conventions files, the directories your request
touches, how similar changes were made before, the real test command — and
rewrites a rough request into a prompt precise enough to act on without
follow-up questions. It produces the prompt and stops; it does not run it.

## Source

This repository is a **generated release artifact**. Do not edit it by hand —
changes belong in [prompt-kit/prompt-kit](https://github.com/prompt-kit/prompt-kit)
and reach here through its publish pipeline.

## License

MIT
