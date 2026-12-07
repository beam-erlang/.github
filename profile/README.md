# BEAM/Erlang

> BEAM/Erlang is a work in progress and under heavy development.

This is the runtime work of [Erlangsters](https://erlangsters.org). Two distributions share one virtual machine.

BEAM/Erlang is the BEAM as its own distribution. It runs Erlang bytecode. A native program can start the machine through a public C interface. The application chooses the runtime services it includes. The `beam` command is how a developer works with that: a project describes what it depends on, and `beam` builds that selection, installs it, and runs it. Packaging is part of this distribution.

Erlang/OTP is the other distribution. It is built on the installed BEAM/Erlang SDK and uses that same virtual machine. It brings the environment Erlang developers already know: the shell, `erl`, `erlc`, and the OTP applications, with OTP 29 as its compatibility target.

One machine, two ways to arrive. You can embed it and compose a system around the services you chose. You can open an Erlang shell and work in the OTP environment. The libraries and workflow tools are in the [erlangsters](https://github.com/erlangsters) organization.

[beam.erlangsters.org](https://beam.erlangsters.org) · [erlangsters.org](https://erlangsters.org)
