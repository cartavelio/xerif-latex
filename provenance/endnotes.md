# Endnote runtime receipt

This update regenerates `coco-common.sty`, `coco-notes.sty`, and
`coco-title.sty` from maintained CoCoTeX
[`586fda01621e3b7058feb835769fd9b796afba38`](https://github.com/cartavelio/CoCoTeX/tree/586fda01621e3b7058feb835769fd9b796afba38).
It replaces `b2900db1890afcf29a5fe96ce0f7926301b0036b` as the source version of
this runtime and adds the endnote fixes for
[`htmltabs` tables](https://github.com/cartavelio/CoCoTeX/pull/5) and for
[headings, titles, and captions](https://github.com/cartavelio/CoCoTeX/pull/6).

| File | Previous SHA-256 | Generated SHA-256 |
| --- | --- | --- |
| `coco-common.sty` | `6756053a298ffdf95e3866d9e1afc107586aeb2c709513d69d0073cde151296f` | `8dc479d352f7bde4f4cd8860d382815e405f4be60826ac02f975664895167c9d` |
| `coco-notes.sty` | `e1e29df6c5686280d7395f18b11f960a8def89afa9b4648a9626a4dea87e74a6` | `42e97ba635e9695b7c8f94bfeae361a72bf257299dba811765dd9b242c4e74f6` |
| `coco-title.sty` | `149acaef6bff03d303f94e192d5d1e18f94c0d343248ba984a3149064d87a711` | `4648b62801aeac9be03890c718c1c39e0526da3f4bdc2c6b84d0952d948e9e05` |

All thirteen generated files match `lib/install/generated.sha256` at that source
version. To reproduce them, follow the
[table-footnote receipt](table-footnotes.md#reproduction) with this source
version.
