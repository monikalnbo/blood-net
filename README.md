# blood-net

English | [简体中文](README.zh-CN.md)

Networking and protocol layers for Blood: HTTP server/client, MCP (Model Context Protocol) codec, and an OpenAI-compatible LLM protocol layer — one package, exported by module.

Protocol layers are pure and testable offline; no real API keys are needed or used in tests.

Blood is a language AI agents write code in, and most Blood code is
AI-generated with little human review. This package is designed for
that: predictable names, simple signatures, structured machine-readable
errors, copyable examples, deterministic behaviour, no hidden global
state, and inline tests as the specification (`blood test` verifies
every module). One big package on purpose — an agent does not care how
large a package is, only whether the function it needs works.

**Minimum Blood version: 0.0.21.** Tested on Blood 0.0.21, 0.0.22, 0.0.23, 0.0.24, 0.0.25, 0.0.26, 0.0.27, 0.0.28 and 0.0.29 (CI matrix: latest + previous) (pre-alpha). Zero dependencies beyond `std`.

## Blood version compatibility

Like Minecraft mods, each Blood version gets its own adapted release.
Pick the package build that matches your Blood toolchain:

| Blood version | Package release | Status |
|---|---|---|
| 0.0.21 | [v0.1.0-blood0.0.21](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.21) | ✅ tested ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.22 | [v0.1.0-blood0.0.22](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.22) | ✅ tested ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.23 | [v0.1.0-blood0.0.23](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.23) | ✅ tested ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.24 | [v0.1.0-blood0.0.24](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.24) | ✅ tested ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.25 | [v0.1.0-blood0.0.25](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.25) | ✅ tested ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.26 | [v0.1.0-blood0.0.26](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.26) | ✅ tested ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.27 | [v0.1.0-blood0.0.27](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.27) | ✅ tested ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.28 | [v0.1.0-blood0.0.28](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.28) | ✅ tested ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.29 | [v0.1.0-blood0.0.29](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.29) | ✅ tested ([CI](https://github.com/monikalnbo/blood-net/actions)) |

## Quick verification & boundary contract

| Item | Value |
|---|---|
| **Entry point** | [`http.blood`](https://github.com/monikalnbo/blood-net/blob/main/http.blood) (plus [`llm.blood`](https://github.com/monikalnbo/blood-net/blob/main/llm.blood), [`mcp.blood`](https://github.com/monikalnbo/blood-net/blob/main/mcp.blood)) |
| **Verified compiler** | Blood `0.0.21`, `0.0.22`, `0.0.23`, `0.0.24`, `0.0.25`, `0.0.26`, `0.0.27`, `0.0.28`, `0.0.29` (+ `latest` canary in CI) |
| **One-command check** | `blood check && blood test` |
| **Negative fixtures** | `parse rejects garbage` (missing blank line / header without colon) in `http.blood`; API error body decoding (`parse_error`) in `llm.blood`; JSON-RPC parse/invalid-params/unknown-tool errors in `mcp.blood` |

**Blood vs. Host boundary:**
- **Blood owns:** offline HTTP/1.1 head parsing/serialization, OpenAI-compatible request/SSE parsing, and JSON-RPC 2.0 / MCP message codecs.
- **Host MUST own:** TLS, `Authorization` / API keys, timeouts, keep-alive/chunked framing, complete `Content-Length` body reads across TCP splits, rate limits, and replay protection. Note: `llm.blood` and `mcp.blood` currently use string-level key lookup — do not feed untrusted nested JSON without switching to a full parser (`blood_kit.json` or `std.json`).


## Install

```sh
blood pkg add github:monikalnbo/blood-net@v0.1.0
# or vendor locally with blood-pip:
blood-pip install blood_net --target my-app
```

## Modules

| Module | File | API size |
|---|---|---|
| `blood_net.http` | `http.blood` | 19 public items |
| `blood_net.mcp` | `mcp.blood` | 42 public items |
| `blood_net.llm` | `llm.blood` | 30 public items |

Call functions by qualified name, e.g. `blood_net.<module>.function(...)`.
There are no imports in Blood.

## Example

```blood
let req = blood_net.http.build_request("GET", "/health", "localhost", "")
let resp = blood_net.http.parse_response("HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nok")?
```

More copyable examples live in each module's inline tests.

## Tests

```sh
blood test   # runs every module's inline tests
```

CI (`.github/workflows/ci.yml`) runs the same on push and pull requests.

## Contributing

Pull requests are reviewed before merge. A PR must: pass `blood test`
(CI shows the status), explain what changed and why, and add or update
inline tests for new behaviour. AI assistance is welcome — disclose it
in the PR description.

### Early launch incentive

As an early launch incentive for early contributors: **three merged
PRs = $0.50**. Submit three PRs across the five Blood ecosystem
packages (blood-kit, blood-graphics, blood-net, blood-agent,
blood-pip); only PRs that pass CI and are merged count, trivial or
spam PRs do not. Rewards are paid out together by the maintainer,
lnbo, on the project's first anniversary. To claim yours, email
3874471438@qq.com and confirm the payout channel privately — please
do not post payment details in PRs or issues.

## Limitations & compatibility

- Blood is pre-alpha (tested 0.0.21 / 0.0.22 / 0.0.23 / 0.0.24 / 0.0.25 / 0.0.26 / 0.0.27 / 0.0.28 / 0.0.29): no back-compat before 1.0, APIs may need
  adjustment per Blood release. Only core language + `std` services are
  used, to stay portable.
- Blood ships official packages (`pkg/math`, `pkg/http`, `pkg/ui`, …)
  and a rich `std`. This is a lightweight, readable, agent-friendly
  alternative set, not a replacement for the official packages.
- Module-specific limits are documented at the top of each `.blood` file.

## License

APACHENC-1.0 (Apache License 2.0 + NO CLAUDE exclusion) — **source-available**,
not OSI open source. See [LICENSE](LICENSE).
