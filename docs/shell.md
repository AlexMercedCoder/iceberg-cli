# Interactive Shell & Utilities

## Interactive Shell (REPL)
Start a persistent session to run multiple commands quickly without repeated startup overhead.

```bash
iceberg shell
```

**Usage:**
Inside the shell, type commands as you would normally, omitting the `iceberg` prefix.

```text
(iceberg) list
(iceberg) profile list
(iceberg) query "SELECT * FROM t1"
(iceberg) exit
```

## Autocompletion
Generate shell completion scripts for Bash, Zsh, or Fish.

```bash
# For Bash
iceberg completion bash

# For Zsh
iceberg completion zsh
```

Follow the instructions in the output (usually involving `eval` in your rc file).
