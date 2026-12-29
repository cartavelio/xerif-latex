# Dual-notes runtime receipt

> Historical slice receipt for commit `38e1b505e342c7eb43e247e162fe2465ed8bd515`.
> `cocotex.cls` remains unchanged at the digest below; for the subsequent
> regeneration of `coco-notes.sty` from maintained CoCoTeX
> `b2900db1890afcf29a5fe96ce0f7926301b0036b`, see the
> [table-footnote receipt](table-footnotes.md).

This update regenerates the CoCoTeX-generated runtime files `cocotex.cls` and
`coco-notes.sty` from
[the maintained CoCoTeX dual-notes change](https://github.com/cartavelio/CoCoTeX/pull/3)
(`45963196309a03a8eea46320bd6124d5fdfb540c`), while preserving the maintained
float-anchor runtime `coco-floats.sty` from
[the float-anchor receipt](float-anchors.md) and leaving all other companion
outputs and repository helper files unchanged.

In `cocotex.cls`, the class declares and forwards `dualnotes`,
`resetfootnotesperchapter`, and `resetendnotesperchapter` options to
`coco-notes`. In `coco-notes.sty`, `dualnotes` keeps footnotes and endnotes as
independent concurrent streams without overwriting `\footnote` with `\endnote`,
adds independent per-chapter reset toggles, and binds `\label` inside endnote
bodies via `\tpEndnoteLabel` while keeping the default behavior unchanged when
`dualnotes` is not enabled.

## Source and runtime pairing

| Role | Revision |
| --- | --- |
| Original CoCoTeX source | `9c71be6ff1075b9535d13ddacc894a11e236b1af` |
| Prior maintained CoCoTeX source (startup class) | `f76c3103f2ce500a89ee3bc6a125409bbcfd68e9` |
| Prior maintained CoCoTeX source (float anchors) | `229e059eb6bf274419ba098d7764710f4914a497` |
| Maintained CoCoTeX source (startup class + float anchors + dual notes) | `45963196309a03a8eea46320bd6124d5fdfb540c` |
| Runtime base and retained helper tree | `ed41b568accfed686f30d3e0d83324e59c0235f9` |
| Prior maintained runtime (startup class slice) | `338c8fa4ef9cd2a56873966a0ab077dc5819da4f` |
| Prior maintained runtime (float-anchor slice) | `85b6f044dcb9bf6c021a8eb29a0979c1debee38b` |
| Effective runtime | The commit containing this receipt; identify it with `git rev-parse HEAD` in the paired checkout |

The original runtime (`ed41b568accfed686f30d3e0d83324e59c0235f9`) contains 78
tracked files. Across the maintained runtime updates, 74 original files retain
the base revision's exact bytes and modes, `cocotex.cls`, `coco-floats.sty`,
and `coco-notes.sty` are generated from
`45963196309a03a8eea46320bd6124d5fdfb540c` while retaining Git mode `100755`,
and `README.md` plus `provenance/**` and `.github/**` hold documentation,
receipts, and CI parity checks.

The release installer emits thirteen files (`cocotex.cls`,
`coco-accessibility.lua`, and eleven `coco-*.sty` modules). All thirteen match
the source digest manifest `lib/install/generated.sha256` at
`45963196309a03a8eea46320bd6124d5fdfb540c`: `coco-floats.sty` matches
`85b6f044dcb9bf6c021a8eb29a0979c1debee38b`, ten companion outputs match
`ed41b568accfed686f30d3e0d83324e59c0235f9`, and only `cocotex.cls` and
`coco-notes.sty` change in this update.

## SHA-256 receipt

| Artifact | SHA-256 |
| --- | --- |
| Original runtime `cocotex.cls` | `92d12d8996fa239f3db8f9169427da2bb87ca7164236c9142636d22201e9737e` |
| Prior maintained `cocotex.cls` | `29ac17c9be114cec94af6d661d01eae0e4ea732ab8c1a106f36b909dbf17cfc2` |
| Generated runtime `cocotex.cls` | `25bbf547c59a3e65203e175c591455178f3bd0fdb7e9fa270550390ca3f88b7a` |
| Original runtime `coco-notes.sty` | `0e4c507f0f6189b463cbffb891d7e667b0849d77464aa0e381b57e161d8a81b2` |
| Generated runtime `coco-notes.sty` | `6126370576cbe23d60f1ca433be9d075089930481351eca8c07c8c8d4e8b4ae1` |
| Retained maintained `coco-floats.sty` | `5a8087a00713688c6d2f6a2add1bc44b4f7db1d902f208e8ab633e6472997864` |
| Maintained `src/cocotex.dtx` | `1ba1e7ae6167a8d87bb0646903f7b7b12f3152025d609cb7c20a9e77d235669f` |
| Maintained `src/coco-notes.dtx` | `2431090394b943dc603b1f05fa2ceedb73dd91b898b11c36fb08ece4beb64257` |
| Retained `src/coco-floats.dtx` | `512a1fdd9ee05fad8807c42f320653d7b55abd9fedeac98c5275eec615ce2200` |
| `lib/install/cocotex.ins` | `dccfa0563b9575e553f036e42da45d959f5802c5baa999f2efdb78f3da3e0a23` |
| `lib/install/generated.sha256` | `1c131c57aa6e14d15cba9809f749e1b289e1b196ce2075cdec28f3076125f7d9` |
| Merged `cocotex.dtx` | `f01c55fe1f00f1b2d28c26c6a99d0b74b2112d327157b6c6cb1b96c957d36032` |

The source version remains `0.4.0`, dated `2024/01/29`.

## Reproduction

Use Ruby 3.1.7 with Bundler, TeX Live (`texlive-latex-extra` on Debian/Ubuntu),
and Python with `pypdf`, and set `runtime` to this checkout's absolute path.
Work in a disposable source checkout:

```bash
set -euo pipefail
: "${runtime:?Set runtime to the paired xerif-latex checkout}"
scratch=$(mktemp -d)
git clone https://github.com/cartavelio/CoCoTeX.git "$scratch/source"
git -C "$scratch/source" checkout --detach 45963196309a03a8eea46320bd6124d5fdfb540c
(
  cd "$scratch/source"
  # The release front end sources this optional integration environment hook.
  touch source.sh
  export BUNDLE_APP_CONFIG="$scratch/bundle-config-build"
  export BUNDLE_PATH="$scratch/gems"
  ( cd lib/ruby && BUNDLE_FROZEN=false bundle install )
  ./build.sh build --keep-temp --no-color
  ( cd build && sha256sum --check "$scratch/source/lib/install/generated.sha256" )
  for file in cocotex.cls coco-accessibility.lua coco-{accessibility,common,floats,frame,headings,kernel,lists,meta,notes,script,title}.sty; do
    cmp "build/$file" "$runtime/$file"
  done
)
mkdir -p "$scratch/notes-check"
cp "$scratch/source/lib/install/notes-regression.tex" "$scratch/notes-check/"
(
  cd "$scratch/notes-check"
  TEXINPUTS="$runtime:" pdflatex -recorder -no-shell-escape -halt-on-error -interaction=nonstopmode notes-regression.tex > notes-pass1.stdout
  TEXINPUTS="$runtime:" pdflatex -recorder -no-shell-escape -halt-on-error -interaction=nonstopmode notes-regression.tex > notes-pass2.stdout
  grep -Fx "INPUT $runtime/coco-notes.sty" notes-regression.fls
)
```

Preserve mode `100755` on `cocotex.cls`, `coco-floats.sty`, and
`coco-notes.sty`, and do not overwrite the repository's retained helper tree.

## Validation evidence

All thirteen generated outputs extracted from the merged `cocotex.dtx`
(`f01c55fe1f00f1b2d28c26c6a99d0b74b2112d327157b6c6cb1b96c957d36032`) using
TeX Live 2026 LuaHBTeX / DocStrip v2.6c passed `sha256sum --check --strict`
against `lib/install/generated.sha256` at
`45963196309a03a8eea46320bd6124d5fdfb540c` and matched the runtime worktree
byte for byte, with `coco-floats.sty` and all ten other companion outputs
unchanged from `85b6f044dcb9bf6c021a8eb29a0979c1debee38b`.

Against the updated runtime mounted read-only via `TEXINPUTS`, the source
dual-notes regression (`lib/install/notes-regression.tex`) compiled cleanly
over two passes with LuaHBTeX (TeX Live 2026) and `-recorder` verified
`coco-notes.sty` loaded directly from the runtime checkout. A class-option
smoke document loading `\documentclass[main=english,pubtype=mono,dualnotes,resetfootnotesperchapter,resetendnotesperchapter]{cocotex}`
verified `cocotex.cls` and `coco-notes.sty` loaded from the runtime checkout,
confirmed all three note options (`dualnotes`, `resetfootnotesperchapter`,
`resetendnotesperchapter`) were recognized (not reported among unused global
options), and emitted independent footnote and endnote stream labels.

The `Runtime parity` GitHub Actions workflow pins
`45963196309a03a8eea46320bd6124d5fdfb540c`, runs the unmodified Ruby 3.1.7
release builder to regenerate all thirteen outputs, verifies their exact file
set and digests against `lib/install/generated.sha256`, compares every
generated file byte for byte against the pull-request head, compiles both
`float-regression.tex` (with `check-floats.py`) and `notes-regression.tex`
directly against the runtime files with `-recorder` path verification, and
checks retained runtime bytes and Git modes (`100755` for `cocotex.cls`,
`coco-floats.sty`, and `coco-notes.sty`) against
`ed41b568accfed686f30d3e0d83324e59c0235f9`.

## Source and notices

Matching source, including its original notices, is available at
[CoCoTeX `45963196309a03a8eea46320bd6124d5fdfb540c`](https://github.com/cartavelio/CoCoTeX/tree/45963196309a03a8eea46320bd6124d5fdfb540c).
Keep that source with distributions of the generated runtime. The generated
files' existing source/distribution and modified-filename notices are preserved
verbatim. The source repository's licence is reproduced in
[CoCoTeX-LICENSE](CoCoTeX-LICENSE).
