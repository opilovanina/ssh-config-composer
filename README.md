# ssh-config-composer

Small bash tool that assembles an OpenSSH client config from ordered host fragments. I use it to keep shared defaults, work hosts, and nginx-log jump hosts in separate files without hand-copying them into one growing config.

## What it does

- Reads an order file with one fragment name per line.
- Skips blank lines and `#` comments in the order file.
- Prints a generated header before the fragment bodies.
- Writes to stdout unless `--output` is supplied.
- Rejects missing fragments and fragments with unsafe names.

## Usage

```sh
bin/ssh-config-build --dir config/fragments --order config/order.txt
```

```sh
bin/ssh-config-build --dir config/fragments --order config/order.txt --output ~/.ssh/config.generated
```

`--check` validates the same inputs without printing the composed config:

```sh
bin/ssh-config-build --check --dir config/fragments --order config/order.txt
```

## Order file

`config/order.txt` lists fragment basenames:

```text
base.conf
work.conf
```

## Edge cases

- A missing order file exits with status 2.
- An empty order file exits with status 3.
- Fragment names may not contain `/`, `..`, or start with `-`.
- Duplicate fragment entries are allowed and included in order.
- `--check` still validates every referenced fragment.

## Tests

```sh
tests/run.sh
```

Tested with bash on Linux. The tool does not rewrite the target file atomically; write to a temporary path and move it if that matters.
