# Credits and provenance

## Original work

[pstack](https://github.com/cursor/plugins/tree/main/pstack) was created by **Lauren Tan ([poteto](https://github.com/poteto))** and is distributed under the [MIT license](https://github.com/cursor/plugins/blob/e5136d82418d2db3165ea1050d17577cd618cc05/pstack/LICENSE).

This collection is an unofficial, independent adaptation. It is not endorsed by or affiliated with the original author or the upstream repository's owner. The original copyright and license notices are retained in the adapted skill directories and the root license.

The public release baseline records review through commit [`837719080ab799afe01f1ed142f0feb64a6302bf`](https://github.com/cursor/plugins/tree/837719080ab799afe01f1ed142f0feb64a6302bf/pstack). Individual skills identify the source used for their adaptation through `metadata.upstream`, `metadata.upstream-commit`, and, where present, `metadata.upstream-update`. Release fingerprints describe the distributed LF files.

## Portable adaptation

Maintained by [MatiasFrangolini](https://github.com/MatiasFrangolini).

The adaptations remove mandatory editor APIs and fixed model/effort defaults, add capability discovery and honest fallbacks, make arena/swarm explicit-only, and retain authorization and evidence boundaries. `pstack-update` is locally authored for selective maintenance; it has no assumed upstream counterpart.

The source-to-adaptation table and excluded capabilities are documented in [README.md](README.md). The public release baseline contains source catalog data, review outcomes, and fingerprints of the distributed files.

## Optional installer

NPX installation uses the separate, open-source [skills CLI](https://github.com/vercel-labs/skills). The library's core instructions do not depend on that installer or its vendor. It is not copied or vendored here.
