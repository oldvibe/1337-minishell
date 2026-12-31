# Minishell — Parser and Execution Prototype

An experimental C command-line interpreter developed while studying Unix shell internals at 42/1337. This repository is an earlier working snapshot of parsing, environment management and process execution rather than the complete shell implementation.

**Looking for the more developed implementation?** See [1337_minishell](https://github.com/oldvibe/1337_minishell), which has a separate parsing and execution architecture with pipelines and redirections.

## Build

Requires a C compiler, Make, and GNU Readline development headers/library (`libreadline-dev` on Debian/Ubuntu).

```sh
git clone https://github.com/oldvibe/1337-minishell.git
cd 1337-minishell
make
./minishell
```

The root Makefile compiles the sources in `src/` and links an in-tree formatted-output library. The `mini/` directory contains a separate experimental version with its own Makefile and allocation-tracking work. Build from source instead of relying on the checked-in executable.

## Exploration areas

- Readline prompt and persisted command-line history.
- Lexical tokenization, syntax checks, and command structure parsing.
- Environment variable expansion and parsing of redirections.
- Built-in dispatch for `cd`, `echo`, `pwd`, `env`, and `exit`.
- External execution via `fork()`, `execve()`, and parent-side `waitpid()`.

## Code layout

| Location | Role |
| --- | --- |
| `src/main.c` | Prompt, parse pipeline, command dispatch and child execution |
| `src/parser/` | Lexer, tokens, command parsing, expansion and redirection parsing |
| `src/builtins/` | Built-in command implementations |
| `src/excution/` | Environment and allocation-related utilities |
| `src/utils/` | C utility functions and `ft_printf` |
| `include/` | Public data structures and declarations |
| `mini/` | Alternate development snapshot |

## Example exploration

At the interactive prompt try:

```sh
pwd
echo hello
/bin/echo hello
exit
```

The root executor calls `execve` directly for external commands, so use an explicit executable path. Pipeline and redirection syntax appear in the parser, but the root execution path does not implement a full multi-command pipeline or apply every parsed redirection. The `export` and `unset` source files are present, but they are not part of the current root build/dispatch list.

No automated test suite is included. This snapshot is useful for following early shell development, not as a fully compatible shell.

## Project context

Educational 42/1337 C project. Contributors include Yasyn Nait Edderhm and Yassir Kebieb (as recorded in the repository commit history).
