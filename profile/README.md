# BEAM/Erlang

Modern BEAM and Erlang tools from the Erlangsters community.

We develop two distributions around one virtual machine:

- **[BEAM/Erlang](https://github.com/beam-erlang/beam-erlang)** provides the shared virtual machine, modern command-line tools, libraries, and C embedding SDK.
- **[Erlangsters Erlang/OTP](https://github.com/beam-erlang/erlang-otp)** is an independent Erlang/OTP distribution built against the installed BEAM/Erlang SDK.

**[BEAM Packages](https://github.com/beam-erlang/beam-erlang-package)** provides package management, build tooling, and the package format.

## Build and setup tooling

We're also preparing dedicated release builders and GitHub Actions for installing both distributions in workflows.

| Distribution | Release builds | Workflow setup |
| --- | --- | --- |
| BEAM/Erlang | [build-beam-erlang](https://github.com/beam-erlang/build-beam-erlang) | [setup-beam-erlang](https://github.com/beam-erlang/setup-beam-erlang) |
| Erlangsters Erlang/OTP | [build-erlang-otp](https://github.com/beam-erlang/build-erlang-otp) | [setup-erlang-otp](https://github.com/beam-erlang/setup-erlang-otp) |

Development is ongoing. The distribution repositories document current capabilities and compatibility status.

**[Explore the project →](https://beam.erlangsters.org/)** · [Website source](https://github.com/beam-erlang/beam-erlangsters-org) · [Upstream OTP reference](https://github.com/beam-erlang/erlang-otp-upstream)
