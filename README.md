# setup-asm198x

A GitHub Action that installs [Asm198x](https://github.com/asm198x/asm198x),
the 198x family's assembler and disassembler for 1980s home computers and
consoles, and puts `asm198x` on the PATH.

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: asm198x/setup-asm198x@v1
    with:
      version: 0.0.92
  - run: asm198x --dialect pasmonext game.asm -o game.bin
```

It downloads the release built for the runner, checks it against a SHA-256
digest, and adds it to the PATH. Assembler errors in later steps appear as
annotations on the line that caused them.

It runs on GitHub's Linux, macOS and Windows runners: x86-64 and ARM64 on
Linux, Apple silicon on macOS, and x86-64 on Windows. An Intel Mac runner can
install Asm198x 0.0.106 and older; later versions have no package for it.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `version` | `latest` | The release to install: `latest`, or a version such as `0.0.92`. |
| `sha256` | none | The SHA-256 the release archive for this runner must have. |
| `revision` | none | A full commit SHA of `asm198x/asm198x` to build from source, in place of a release. |
| `token` | the workflow's token | Reads the release list when `version` is `latest`. |

## Outputs

| Output | What it holds |
|---|---|
| `version` | The release tag or commit that was installed. |
| `path` | The folder holding the binary. |
| `sha256` | The SHA-256 of the release archive. Empty for a source build. |

## Choosing what to pin

**`latest`** suits a project that wants new dialect support and fixes as they
arrive. A new release can change your output, so it does not suit a build
whose bytes are checked.

**A version** holds the assembler still. Without `sha256`, the archive is
checked against the digest the release itself publishes, which catches a
damaged download.

**A version and `sha256`** also hold the exact bytes of the assembler you
tested with. Each runner type has its own archive and so its own digest; they
are listed in `sha256.sum` on every
[release](https://github.com/asm198x/asm198x/releases). The action's `sha256`
output gives the digest it installed, if you want to record it.

**`revision`** builds a commit that has not been released, with
`cargo install`, and caches the result for later runs. It takes a full
40-character SHA, because a branch or short SHA could build something else
tomorrow. GitHub's runners have Rust; a self-hosted runner needs it
installed.

## Licence

GPL-2.0-or-later, the same as Asm198x. See [`LICENSE`](LICENSE).
