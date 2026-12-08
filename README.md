<img src="https://raw.githubusercontent.com/nabi-lang/nabi/main/assets/icons/icon-512-transparent.png" alt="Nabi" width="96">

# cli

[![CI](https://github.com/nabi-lang/cli/actions/workflows/ci.yml/badge.svg)](https://github.com/nabi-lang/cli/actions/workflows/ci.yml) [![packages.nabi-lang.org](https://img.shields.io/github/v/tag/nabi-lang/cli?label=packages.nabi-lang.org&sort=semver)](https://packages.nabi-lang.org/packages/cli) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

Command-line argument parsing for Nabi: flags, counted flags, options
and positional arguments, nested subcommands, generated help, and
errors that say what was wrong and what to write instead. Values can
come from the environment or defaults, be limited to a set of choices,
or be checked as numbers while parsing. Completion scripts for bash,
zsh, fish and PowerShell come from the same description.

## Add it

```sh
nabi add cli
```

Needs Nabi 0.1.14 or later.

## Usage

```nabi
use cli::{Arg, Command};

let app = Command::new("pack")
    .about("Pack files into an archive")
    .version("0.3.0")
    .arg(Arg::count("verbose").short('v').help("More output; repeat for more").global())
    .subcommand(
        Command::new("create")
            .about("Make a new archive")
            .arg(Arg::option("output").short('o').value_name("FILE").default("out.pack").help("Where to write"))
            .arg(Arg::option("level").short('l').integer().env("PACK_LEVEL").help("Compression level"))
            .arg(Arg::positional("files").required().multiple().help("Files to add")),
    )
    .subcommand_required();

// `app.parse()` reads the process's arguments; here, a given list.
let m = try! app.parse_from(["-v", "create", "-o", "a.pack", "x.txt", "y.txt"]);
if let (name, sub): (str, cli::Matches) = m.subcommand() {
    assert(name == "create" && m.count("verbose") == 1);
    assert(sub.get("output") == "a.pack" && sub.values("files") == ["x.txt", "y.txt"]);
}
```

`parse()` prints the help for `-h` / `--help` (and `help <command>`)
and the version for `-V` / `--version`, then exits with 0. On a mistake
it prints the error and the usage to standard error and exits with 2:

```text
error: unknown option `--outptu`; did you mean `--output`?

Usage: pack create [OPTIONS] <FILES>...

For more information, try `pack create --help`.
```

Other messages: `` `--output` needs a value: write `--output <FILE>` ``,
``missing `<FILES>`; write it as `pack create <FILES>` ``,
``unknown command `craete`; did you mean `create`?``,
`` `--level <LEVEL>` takes a whole number, such as `8`, not `max` ``.
`try_parse` and `parse_from` throw a `CliError` instead, for a program
that wants to handle it itself.

The help is laid out as below and wrapped to the terminal's width:

```text
Make a new archive

Usage: pack create [OPTIONS] <FILES>...

Arguments:
  <FILES>...           Files to add

Options:
  -o, --output <FILE>  Where to write [default: out.pack]
  -l, --level <LEVEL>  Compression level [env: PACK_LEVEL]
  -v, --verbose...     More output; repeat for more
  -h, --help           Print help
```

`app.completions(cli::Shell::Bash)` (or `Zsh`, `Fish`, `PowerShell`)
gives a completion script for the whole command tree.

## Docs

https://docs.nabi-lang.org/packages/cli/latest

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at
your option.
