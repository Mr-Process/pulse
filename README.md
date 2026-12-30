<div align="center">

<img src="docs/banner.svg" alt="pulse — One beat per tool call." width="100%">

[![version](https://img.shields.io/badge/version-0.2.0-f59e0b?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-f59e0b?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-f59e0b?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-f59e0b?style=flat-square)](https://novaterraventures.digital/pulse/)

**One beat per tool call.**


Site: https://novaterraventures.digital/pulse/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

A minimal agent tool loop written in [Blood](https://github.com/anomalyco/blood). `pulse` is a small HTTP JSON client plus a tool-call loop skeleton: it posts a prompt, reads a reply that may name a tool, runs that tool, and repeats until the reply names no tool or `max_steps` is reached.

The loop is deliberately small enough to read in one sitting, and every part is tested without the network.

![pulse running in a terminal](docs/screenshot.png)

## What it does

- `request_step(endpoint, ChatRequest)` — one `http.ClientRequest.post` with a 30-second timeout, decoded into `AgentReply`.
- `run_tool(name, args)` — dispatches `echo` and `count`.
- `run_agent(endpoint, prompt, max_steps)` — the tool-call loop.
- `run_stub_loop(replies, max_steps)` — same loop driven by a scripted reply list, no network.
- `tools.json` — JSON schema for the two tools (`echo`, `count`).
- `validate_tools(text)` — validates a `tools.json` document (schema_version 1, unique names, typed and described params).

## Build and run

Requires Blood 0.0.26 or newer. The `http` dependency comes from the Blood package catalog.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build          # produces ./blood_agents
```

## Usage

```sh
$ ./blood_agents
usage: blood-agents ENDPOINT PROMPT [MAX_STEPS]

$ ./blood_agents https://your-endpoint.test/step "hello" 4
```

The endpoint receives `{"prompt": "...", "step": 0}` as a POST body and answers with `{"content": "...", "tool": "...", "args": "..."}`. An empty `tool` ends the loop and `content` is printed.

## Tests

Run on 2026-12-29 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check

$ blood test
ok listed=0 picked=7 executed=2 passed=7 failed=0 skipped=0 refused=0 cached=5

$ blood build
ok: built blood_agents.main -> blood_agents
```

The agent test uses `http.Client.Stub(.empty())` to answer `/step` with a real JSON body, so no network is involved.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Request, tool dispatch, loop, and four tests |
| `lib.blood` | `greet()` helper and its test |
| `tools.json` | Tool schema for `echo` and `count` |
| `package.blood`, `package.lock` | Manifest and locked `http` dependency |
| `docs/screenshot.png` | Captured terminal output |
| `docs/banner.svg`, `docs/logo.svg` | Project mark and banner |
| `VERSION`, `CHANGELOG.md`, `LICENSE` | Version, history and MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/pulse/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.2.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```

