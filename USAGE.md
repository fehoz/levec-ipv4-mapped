# Using levec-ipv4-mapped

This usage guide shows how to run levec-ipv4-mapped on network identifiers, from a one-off ipv4 mapped check to a step in a CI job.

```sh
python -m levec-ipv4-mapped input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N records |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
