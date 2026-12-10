# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.2.0 (2026-12-10)

- Builds with the Nabi 0.2 series (`toolchain: "0.2"`). Projects on 0.1
  keep resolving the 0.1 releases.

## 0.1.0 (2026-12-08)

First release.

- `Command` and `Arg` builders: flags, counted flags, options and
  positional arguments; nested subcommands with aliases.
- `--name value`, `--name=value`, `-n value`, `-nvalue`, flag clusters
  `-abc`, `--` to end options, negative numbers as values.
- Environment fallbacks (`Arg::env`), defaults, choices, required
  arguments, conflicts, requirements, global and hidden arguments;
  integer and number checks while parsing.
- `Matches` with `flag`, `count`, `get`, `values`, `get_int`,
  `get_f64`, `source` and `subcommand`.
- Generated help, wrapped to the terminal's width; `-h` / `--help`,
  `-V` / `--version` and `help <command>`.
- `CliError` messages that say what to write, with did-you-mean
  suggestions for options, commands and choices.
- Completion scripts for bash, zsh, fish and PowerShell.
- Pure Nabi, every target including wasm. Needs Nabi 0.1.14 or later.
