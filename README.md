# mysql-engine-enum

People choosing a storage engine the project uses.

The engine is InnoDB.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mysql-engine-enum
```

Manual:

```bash
cp -r skills/mysql-engine-enum ~/.claude/skills/mysql-engine-enum
```

## Command

```bash
python skills/mysql-engine-enum/scripts/check.py check skills/mysql-engine-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
