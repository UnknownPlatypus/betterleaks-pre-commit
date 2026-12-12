# betterleaks-pre-commit

A [pre-commit](https://pre-commit.com/) hook that scans files for hardcoded secrets with
`betterleaks fs --redact`, using the prebuilt
[`betterleaks-cli`](https://pypi.org/project/betterleaks-cli/) wheels from PyPI.
Tags follow [Betterleaks](https://github.com/betterleaks/betterleaks) releases.

```yaml
repos:
  - repo: https://github.com/UnknownPlatypus/betterleaks-pre-commit
    rev: ""  # Use the sha / tag you want to point at
    hooks:
      - id: betterleaks
```

If you have a `.betterleaksignore` at the repository root, pass it explicitly:
Betterleaks looks for the default one next to each scanned file,
so files in subfolders would not use it.
The hook doesn't pass it for you because betterleaks fails when the file is missing.

```yaml
      - id: betterleaks
        args: [--ignore-file, .betterleaksignore]
```
