# Project ideas for GSoC 2019 

Aggregating feedback from a mailing list, Slack and initial discussing in [#229](https://github.com/bblfsh/documentation/issues/229).

## New Language Driver

Implement a driver for one of the languages that are not yet supported (not in the [beta state](https://doc.bblf.sh/languages.html#supported-languages)) e.g for TypeScript.

An implementation might be either a native driver that generates an AST (LUA, Rust, Closure), the annotation code for an existing native driver (TypeScript) or a combination on both.

## Unprivileged bblfshd

Right now the main process of parsing server runs under `root` user on Linux.
This is mostly due to the fact that `bblfshd` is always using a https://github.com/opencontainers/runc underneath. 

There are 2 principle ways around it: either find a way of launching containers though `runc` without root (may require upstream changes) or add an option to `bblfshd` to support running directly on Docker (more realistic).
