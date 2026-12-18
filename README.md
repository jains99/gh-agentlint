# gh-agentlint

A `gh` CLI extension that scores an `AGENTS.md` out of 100 on what a coding agent can actually act on: real commands, how to test, explicit boundaries and a definition of done.

It runs the [agents-md-pack](https://github.com/jains99/agents-md-pack) linter, vendored here so the extension works offline.

## Install

```bash
gh extension install jains99/gh-agentlint
```

Needs `python3` 3.9 or newer and the `gh` CLI. Nothing else.

## Use

Score the `AGENTS.md` in the repository you are standing in, and check that its commands and paths exist in that repo:

```bash
gh agentlint
```

Score a remote repository without cloning it:

```bash
gh agentlint jains99/agents-md-pack
```

Score a file, or pass any linter flag through:

```bash
gh agentlint path/to/AGENTS.md --repo . --min 80 --quiet
```

Output:

```
score 100/100  AGENTS.md
  ok    states what the project is
  ok    fenced block with real commands
  ...
  ok    no vague filler rules
repo match: ok, every command and path checked exists
```

Each failed check prints a `fix:` line saying what to add. The exit code is non-zero below the threshold (70 by default, change it with `--min`).

## What it checks

- What the project is, a fenced block of real commands, how to test.
- At least two explicit never / do-not boundaries and a done or verification section.
- Vague rules that cannot be acted on, and files that are too long or too thin.
- With `--repo DIR`, whether the commands, script names, paths in backticks and the lockfile in the file match the repository.

The full rubric is in [SCORECARD.md](https://github.com/jains99/agents-md-pack/blob/main/SCORECARD.md#what-the-score-means). Score in the browser at [jains99.github.io/agents-md-pack](https://jains99.github.io/agents-md-pack/), or run the same check in CI with the [GitHub Action](https://github.com/jains99/agents-md-pack).

## Update

```bash
gh extension upgrade gh-agentlint
```

`check_agents.py` is copied from agents-md-pack v1.1.0. The linter has no dependencies outside the Python standard library.

## Limits

- Remote mode fetches only the root `AGENTS.md` at the default branch and does not check commands against the repo tree.
- `gh extension search` lists extensions by stars, so find this one by keyword: `gh extension search agentlint`.

## License

MIT
