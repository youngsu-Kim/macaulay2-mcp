# Installing Macaulay2 (details)

← back to the [README](../README.md)

The [Installation](../README.md#installation) section carries the two one-line prerequisites and the client snippets; this file keeps the detail that lives there on purpose.

## Which M2 to install

| OS | Command |
|---|---|
| macOS (Homebrew) | `brew install Macaulay2/tap/macaulay2` (the tap also exposes `M2` as an alias; `brew trust Macaulay2/tap` first on very recent Homebrew) |
| Ubuntu (official M2 PPA — always latest) | `sudo add-apt-repository ppa:macaulay2/macaulay2 && sudo apt install macaulay2` |
| Windows | Not supported in v0.1 (macOS and Ubuntu are the tested platforms; WSL2 untested) |

## Why a tap / PPA, and how to undo it

Both prereq commands add a package repository maintained by the Macaulay2 developers (a Homebrew *tap* / an APT *PPA*) — needed because `macaulay2` is not in Homebrew core and Ubuntu's own package is outdated. Recent Homebrew versions ask to *trust* a third-party tap before installing from it; trust entries live in `~/.homebrew/trust.json` and are reversible at any time:

```sh
brew untrust --tap Macaulay2/tap                     # drop trust
brew untap Macaulay2/tap                             # remove the tap (after brew uninstall macaulay2)
sudo add-apt-repository --remove ppa:macaulay2/macaulay2   # remove the PPA
```

## uv itself

On macOS the official uv script (`curl -LsSf https://astral.sh/uv/install.sh | sh`, installing to `~/.local/bin`) works equally well — the README's snippets use plain `uvx`, so either install route is fine.

## Environment settings

If M2 lives in a non-standard place, set `M2_BIN=/path/to/M2` in the client's environment for the server. The only other settings are `MACAULAY2_MCP_JOURNAL` (journal location / `off`, see [Reading the journal](journal.md)) and `MACAULAY2_MCP_OS_ALLOW` (comma-separated M2 OS-symbols to unblock, see [The OS-access gate](os-access-gate.md)); v0.1 intentionally has no others.

## passagemath-macaulay2 wheels (a fully pip-sourced stack)

- [passagemath-macaulay2](https://pypi.org/project/passagemath-macaulay2/) — PyPI wheels shipping a prebuilt Macaulay2 1.26 kernel plus its full documentation tree; part of [passagemath](https://github.com/passagemath/passagemath), the SageMath fork led by Matthias Köppe
- One command, no system install: `uvx --with passagemath-macaulay2 macaulay2-mcp` — or `uv pip install passagemath-macaulay2` into an existing environment
- Discovery priority: an official installation (PATH / brew tap / Ubuntu PPA) always wins; the wheel is the fallback; `M2_BIN` forces the wheel on dual-install machines
- Provenance: the first `m2_evaluate` result carries a one-time `NOTE(kernel)` naming the source (official vs wheel FALLBACK) and path; `selftest` prints the same line
- Platforms: macOS 13+ and Linux x86_64 verified (the latter on mybinder's fleet); Linux arm64 — some passagemath dependencies build from source, install `gcc` first
- Known upstream quirk, handled here: the Linux wheel's `M2` wrapper points `LD_LIBRARY_PATH` at a directory that does not exist in the wheel (the libraries sit in a sibling `passagemath_macaulay2.libs/`; the binary has no RPATH); this server prepends the correct path for wheel-sourced binaries — reported on issue #2, tracked upstream as [passagemath#3002](https://github.com/passagemath/passagemath/issues/3002) (open as of 2026-11-07: the wrapper is byte-identical in the 10.8.14rc1 rebuild, so the workaround stays necessary)
- Until 10.8.13 the Linux x86_64 wheel shipped an `M2-binary` compiled with AVX-512 (10,936 `zmm` instructions) and died with SIGILL on CPUs lacking AVX-512 — e.g. mybinder's AMD fleet. Fixed upstream by a baseline ("fat binary") rebuild ([passagemath#3001](https://github.com/passagemath/passagemath/issues/3001), [PR #3004](https://github.com/passagemath/passagemath/pull/3004)), shipped in 10.8.14rc1 (2026-11-05). Verified 2026-11-07: the rc1 disassembly has 0 `zmm` instructions (ymm 11,157 → 199, SSE2 baseline preserved); `macaulay2-mcp` and `passagemath-macaulay2` co-install in one environment with no resolver conflict; this server's full kernel + protocol test suite passes against the rc1 wheel kernel (54/54). The stable (non-rc) release is pending
- Adoption: as of [PR #3003](https://github.com/passagemath/passagemath/pull/3003) (merged 2026-11-02), macaulay2-mcp is itself an optional package in the [passagemath build system](https://github.com/passagemath/passagemath/tree/passagemath-10.8.x/build/pkgs/macaulay2_mcp) — their users can install server and Macaulay2 kernel together through their packaging
- Undo: `uv pip uninstall passagemath-macaulay2`, or simply drop the `--with` flag
