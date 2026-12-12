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
