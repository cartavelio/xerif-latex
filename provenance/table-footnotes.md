# Table-footnote runtime receipt

This update regenerates the CoCoTeX-generated runtime file `coco-notes.sty`
from [the maintained CoCoTeX table-footnote fix](https://github.com/cartavelio/CoCoTeX/pull/4)
(`b2900db1890afcf29a5fe96ce0f7926301b0036b`), while leaving `cocotex.cls`,
`coco-floats.sty`, all other companion outputs, and the repository helper
files (including `htmltabs.sty`) unchanged.

In `coco-notes.sty`, when `htmltabs` is loaded, each deferred table footnote
stores its displayed mark and `hyperref` destination. Previously the displayed
mark was passed back as a counter value, so alphabetic, roman, and symbol marks
stopped the run, and linked notes lost their own destinations.

## Source and runtime pairing

| Role | Revision |
| --- | --- |
| Original CoCoTeX source | `9c71be6ff1075b9535d13ddacc894a11e236b1af` |
| Prior maintained CoCoTeX source (startup class) | `f76c3103f2ce500a89ee3bc6a125409bbcfd68e9` |
| Prior maintained CoCoTeX source (float anchors) | `229e059eb6bf274419ba098d7764710f4914a497` |
| Prior maintained CoCoTeX source (dual notes) | `45963196309a03a8eea46320bd6124d5fdfb540c` |
| Maintained CoCoTeX source (all of the above + table footnotes) | `b2900db1890afcf29a5fe96ce0f7926301b0036b` |
| Runtime base and retained helper tree | `ed41b568accfed686f30d3e0d83324e59c0235f9` |
| Prior maintained runtime (startup class slice) | `338c8fa4ef9cd2a56873966a0ab077dc5819da4f` |
| Prior maintained runtime (float-anchor slice) | `85b6f044dcb9bf6c021a8eb29a0979c1debee38b` |
| Prior maintained runtime (dual-notes slice) | `38e1b505e342c7eb43e247e162fe2465ed8bd515` |
| Effective runtime | The commit containing this receipt; identify it with `git rev-parse HEAD` in the paired checkout |

The release installer emits thirteen files (`cocotex.cls`,
`coco-accessibility.lua`, and eleven `coco-*.sty` modules). All thirteen match
the source digest manifest `lib/install/generated.sha256` at
`b2900db1890afcf29a5fe96ce0f7926301b0036b`. Only `coco-notes.sty` changes in
this update; the other twelve match
`38e1b505e342c7eb43e247e162fe2465ed8bd515`.

## SHA-256 receipt

| Artifact | SHA-256 |
| --- | --- |
| Original runtime `coco-notes.sty` | `0e4c507f0f6189b463cbffb891d7e667b0849d77464aa0e381b57e161d8a81b2` |
| Prior maintained `coco-notes.sty` | `6126370576cbe23d60f1ca433be9d075089930481351eca8c07c8c8d4e8b4ae1` |
| Generated runtime `coco-notes.sty` | `e1e29df6c5686280d7395f18b11f960a8def89afa9b4648a9626a4dea87e74a6` |
| Retained maintained `cocotex.cls` | `25bbf547c59a3e65203e175c591455178f3bd0fdb7e9fa270550390ca3f88b7a` |
| Retained maintained `coco-floats.sty` | `5a8087a00713688c6d2f6a2add1bc44b4f7db1d902f208e8ab633e6472997864` |
| Retained `htmltabs.sty` | `f5e5eba489db063b54a5cbe4b1685b4ddbcf6c97b3a3b6ad18cbbf4a4bdbd57c` |
| Maintained `src/coco-notes.dtx` | `14135f623017cf43fea264cc145326cf554acf65178b74997e716a6679619677` |
| Retained `src/cocotex.dtx` | `1ba1e7ae6167a8d87bb0646903f7b7b12f3152025d609cb7c20a9e77d235669f` |
| Retained `src/coco-floats.dtx` | `512a1fdd9ee05fad8807c42f320653d7b55abd9fedeac98c5275eec615ce2200` |
| `lib/install/cocotex.ins` | `dccfa0563b9575e553f036e42da45d959f5802c5baa999f2efdb78f3da3e0a23` |
| `lib/install/generated.sha256` | `28ea6a061386882055c476425c62092998509700d1c88736d9eab780cbc44d3f` |
| Merged `cocotex.dtx` | `b8646f5d28ebcec71a856fe3302262c9e2bbe46a483f70c6363c29a9986b2505` |

The source version remains `0.4.0`, dated `2024/01/29`.

## Reproduction

Use Ruby 3.1.7 with Bundler and TeX Live (`texlive-latex-extra` on
Debian/Ubuntu), and set `runtime` to this checkout's absolute path. Work in a
disposable source checkout:

```bash
set -euo pipefail
: "${runtime:?Set runtime to the paired xerif-latex checkout}"
scratch=$(mktemp -d)
git clone https://github.com/cartavelio/CoCoTeX.git "$scratch/source"
git -C "$scratch/source" checkout --detach b2900db1890afcf29a5fe96ce0f7926301b0036b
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
```

The `Runtime parity` workflow contains the matching PDF behavior checks.
Preserve mode `100755` on `coco-notes.sty`, and do not overwrite the
repository's retained helper tree.

## Validation evidence

Two independent extractions of the merged `cocotex.dtx` with TeX Live 2026
pdfTeX / DocStrip were byte-identical, passed `sha256sum --check --strict`
against the source digest manifest, and matched the runtime checkout byte for
byte. No normalization was applied. The merge used the source project's own
`Template` class under JRuby rather than the full release front end; the
`Runtime parity` workflow runs the unmodified Ruby 3.1.7 release builder.

Against the updated runtime, `float-regression.tex`, `notes-regression.tex`,
and the four table-footnote variants (`hyperref` before or after `coco-notes`,
and `htmltabs` before or after `coco-notes`) each compiled over two passes with
`-recorder` confirming the runtime files were loaded. The table-footnote
variants also passed the source's own mark, page, and link-target assertions.
The same table-footnote check fails with `Missing number` against the prior
runtime `38e1b505e342c7eb43e247e162fe2465ed8bd515`.

The `Runtime parity` workflow pins
`b2900db1890afcf29a5fe96ce0f7926301b0036b`, compares all thirteen generated
outputs with the pull-request head, runs the float, dual-notes, and
table-footnote checks directly against the runtime files, and checks retained
runtime bytes and Git modes against
`ed41b568accfed686f30d3e0d83324e59c0235f9`.

## Source and notices

Matching source, including its original notices, is available at
[CoCoTeX `b2900db1890afcf29a5fe96ce0f7926301b0036b`](https://github.com/cartavelio/CoCoTeX/tree/b2900db1890afcf29a5fe96ce0f7926301b0036b).
Keep that source with distributions of the generated runtime. The generated
files' existing source/distribution and modified-filename notices are preserved
verbatim. The source repository's licence is reproduced in
[CoCoTeX-LICENSE](CoCoTeX-LICENSE).
