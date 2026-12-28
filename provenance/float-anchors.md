# Float-anchor runtime receipt

> Historical slice receipt for commit `85b6f044dcb9bf6c021a8eb29a0979c1debee38b`.
> `coco-floats.sty` remains unchanged at the digest below; for the subsequent
> regeneration of `cocotex.cls` and `coco-notes.sty` from maintained CoCoTeX
> `45963196309a03a8eea46320bd6124d5fdfb540c`, see the
> [dual-notes receipt](dual-notes.md).

This update regenerates the CoCoTeX-generated runtime file `coco-floats.sty`
from [the maintained CoCoTeX float-anchor fix](https://github.com/cartavelio/CoCoTeX/pull/2)
(`229e059eb6bf274419ba098d7764710f4914a497`), while preserving the maintained
modern-LaTeX startup class `cocotex.cls` from
[the startup class receipt](startup-class.md) and leaving all other companion
outputs and repository helper files unchanged.

In `coco-floats.sty`, destinations for numbered floats and subfloats use a
CoCoTeX-scoped namespace (`\tp@captype.cocotex.\the\tp@int@flt@cnt.\the\tpSubFloatCnt`)
and are composed together with labels and list-of entries into
`\tp@flt@metadata` so anchors and page records stay attached to rendered
content (including nonfloating `longtable` objects after their initial
page-break decision and before the first header).

## Source and runtime pairing

| Role | Revision |
| --- | --- |
| Original CoCoTeX source | `9c71be6ff1075b9535d13ddacc894a11e236b1af` |
| Prior maintained CoCoTeX source (startup class) | `f76c3103f2ce500a89ee3bc6a125409bbcfd68e9` |
| Maintained CoCoTeX source (startup class + float anchors) | `229e059eb6bf274419ba098d7764710f4914a497` |
| Runtime base and retained helper tree | `ed41b568accfed686f30d3e0d83324e59c0235f9` |
| Prior maintained runtime (startup class slice) | `338c8fa4ef9cd2a56873966a0ab077dc5819da4f` |
| Effective runtime | The commit containing this receipt; identify it with `git rev-parse HEAD` in the paired checkout |

The original runtime (`ed41b568accfed686f30d3e0d83324e59c0235f9`) contains 78
tracked files. Across the maintained runtime updates, 75 original files retain
the base revision's exact bytes and modes, `cocotex.cls` and `coco-floats.sty`
are generated from `229e059eb6bf274419ba098d7764710f4914a497` while retaining
Git mode `100755`, and `README.md` plus `provenance/**` and `.github/**` hold
documentation, receipts, and CI parity checks.

The release installer emits thirteen files (`cocotex.cls`,
`coco-accessibility.lua`, and eleven `coco-*.sty` modules). All thirteen match
the source digest manifest `lib/install/generated.sha256` at
`229e059eb6bf274419ba098d7764710f4914a497`: `cocotex.cls` matches
`338c8fa4ef9cd2a56873966a0ab077dc5819da4f`, eleven companion outputs match
`ed41b568accfed686f30d3e0d83324e59c0235f9`, and only `coco-floats.sty` changes
in this update.

## SHA-256 receipt

| Artifact | SHA-256 |
| --- | --- |
| Original runtime `coco-floats.sty` | `86e51b17da90f8881c584c086d14da94d6b52b3acbe9aa03f51dbecd463cd8f1` |
| Generated runtime `coco-floats.sty` | `5a8087a00713688c6d2f6a2add1bc44b4f7db1d902f208e8ab633e6472997864` |
| Retained maintained `cocotex.cls` | `29ac17c9be114cec94af6d661d01eae0e4ea732ab8c1a106f36b909dbf17cfc2` |
| Maintained `src/coco-floats.dtx` | `512a1fdd9ee05fad8807c42f320653d7b55abd9fedeac98c5275eec615ce2200` |
| Maintained `src/cocotex.dtx` | `3efbc954f36a8a6575245a5bf2ce401763100a9195ad838ff8c4ac157d6c64ce` |
| `lib/install/cocotex.ins` | `dccfa0563b9575e553f036e42da45d959f5802c5baa999f2efdb78f3da3e0a23` |
| `lib/install/generated.sha256` | `187136c1de2c2f3b093d47528683f74c64f4d3168389fae059c7bdd562480c01` |
| Ruby-builder merged `cocotex.dtx` | `70fc1bf85d5452ab36498b65a9262e315f206f7bf7db7d495941dbcfa5c2e911` |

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
git -C "$scratch/source" checkout --detach 229e059eb6bf274419ba098d7764710f4914a497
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
mkdir -p "$scratch/float-check"
cp "$scratch/source/lib/install/float-regression.tex" "$scratch/float-check/"
(
  cd "$scratch/float-check"
  TEXINPUTS="$runtime:" pdflatex -recorder -no-shell-escape -halt-on-error -interaction=nonstopmode float-regression.tex > float-pass1.stdout
  TEXINPUTS="$runtime:" pdflatex -recorder -no-shell-escape -halt-on-error -interaction=nonstopmode float-regression.tex > float-pass2.stdout
  grep -Fx "INPUT $runtime/coco-floats.sty" float-regression.fls
)
python3 "$scratch/source/lib/install/check-floats.py" "$scratch/float-check"
```

Preserve mode `100755` on `cocotex.cls` and `coco-floats.sty` and do not
overwrite the repository's retained helper tree.

## Validation evidence

The unmodified CoCoTeX Ruby release builder ran with Ruby `3.1.7p261`, Bundler
`2.3.27`, `thor` `1.5.0`, `tomlib` `0.7.3`, and `bigdecimal` `4.1.4`, extracting
through pdfTeX `1.40.24` / TeX Live 2022 (Debian), LaTeX2e `2022-11-01` patch
level 1, and DocStrip v2.6b (`2022-09-03`). All thirteen generated outputs
passed `sha256sum --check` against `lib/install/generated.sha256`.

A second DocStrip extraction of the retained merged `cocotex.dtx` using
LuaHBTeX `1.24.0` / TeX Live 2026, LaTeX2e `2026-06-01`, and DocStrip v2.6c
(`2024-12-23`) reproduced all thirteen outputs byte for byte.

Against the updated runtime mounted read-only via `TEXINPUTS`, the source
float regression (`lib/install/float-regression.tex` + `lib/install/check-floats.py`)
compiled cleanly with LuaHBTeX `1.24.0` / TeX Live 2026 and passed all checks
(verified via `-recorder` to load the updated `coco-floats.sty`, `coco-common.sty`,
and `coco-kernel.sty` from this checkout). The same fixture run as a negative
control against pre-update commit `338c8fa4ef9cd2a56873966a0ab077dc5819da4f`
failed immediately with duplicate `table.1`/`table.2`/`table.3` destinations
and `! Modern anchors used legacy primitive.`.

A LuaHBTeX `1.24.0` / LaTeX2e `2026-06-01` startup smoke check loading
`\documentclass[pubtype=mono,main=english,french,hebrew]{cocotex}` together
with `\usepackage{coco-floats}` from the updated runtime passed cleanly with
no `kvoptions-patch` warnings.

The `Runtime parity` GitHub Actions workflow pins
`229e059eb6bf274419ba098d7764710f4914a497`, regenerates all thirteen outputs,
verifies their exact file set and digests against `lib/install/generated.sha256`,
compares every generated file byte for byte against the pull-request head, runs
`float-regression.tex` and `check-floats.py` directly against the runtime files
with `-recorder` path verification, and checks retained runtime bytes and Git
modes (`100755` for `cocotex.cls` and `coco-floats.sty`) against
`ed41b568accfed686f30d3e0d83324e59c0235f9`.

## Source and notices

Matching source, including its original notices, is available at
[CoCoTeX `229e059eb6bf274419ba098d7764710f4914a497`](https://github.com/cartavelio/CoCoTeX/tree/229e059eb6bf274419ba098d7764710f4914a497).
Keep that source with distributions of the generated runtime. The generated
files' existing source/distribution and modified-filename notices are preserved
verbatim. The source repository's licence is reproduced in
[CoCoTeX-LICENSE](CoCoTeX-LICENSE).
