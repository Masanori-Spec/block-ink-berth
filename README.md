# BlockInkBerth

[配布ZIPをダウンロード](./BlockInkBerth-v1.0.1.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Freeze the visible color context of nested decorative DXF blocks while retaining editable top-level block placement.**

A block's layer 0, BYLAYER and BYBLOCK colors can depend on its containing insertion. A drawing exchange workflow may need these inherited colors made explicit, yet exploding every placement destroys reuse. BlockInkBerth takes a small declarative drawing model, generates the original nested DXF, and produces flat, shared, explicitly styled block variants. Identical ordered local line payloads share one definition; selected placements remain independent. The original context's geometry, draw order, effective layers and ACI colors are preserved.

## Run offline

Python 3.10+ and installed ezdxf 1.4.5 (free library), no network or paid API. Planner itself uses stdlib.

```sh
python3 block_ink.py examples/case00.json output
```

Use a new output directory. Exit 0 creates source.dxf, specialized.dxf, specialized.json, receipt.json. Exit 2 means minimum variants exceed budget; only source.dxf and receipt are created. Exit 3 rejects malformed/unsupported or I/O failure; a failure during writing may leave a partial newly created directory. Original model never overwritten. Open the two actual DXF documents with a compatible CAD/Draw viewer. `examples/case00.json` documents the model fields.

Model:
- `layers`: name→explicit ACI 1–255. Layer 0 required.
- `blocks`: name→{base:[x,y], entities:[...]}. LINE contains a,b,layer,color; INSERT contains block,at,rot,scale,layer,color. LINE and nested INSERT color 0=BYBLOCK, 256=BYLAYER, 1–255=explicit. Layer "0" inherits containing insertion layer.
- `instances`: ordered top-level INSERTs, each with unique id. Top-level color must be explicit or BYLAYER (root BYBLOCK intentionally rejected).
- `exclusive`: each listed instance gets a dedicated variant even when otherwise equal. `max_variants`: cap.

### Scope and optimum

This is a **declarative JSON→DXF workflow**, not an arbitrary existing DXF import/rewrite tool. Small planar decorative line motifs only: 1–16 source blocks, max 5 nested levels, 1–32 placements, exact integer 2D points/base/translation, rotations 0/90/180/270, positive uniform scale 1–3, visible layers with ACI palette, CONTINUOUS linework/0.25mm width. No circles, text, attributes, dynamic blocks, XREF, external scripts, hidden layers, nonuniform/negative transforms, clipping, 3D or arbitrary metadata. Bounded expansion 1,024 line entities per placement/8,192 total. Source JSON remains the parametric original; output specialized JSON may exceed source constraints and is included as an inspection receipt rather than a new supported input format.

Recursively resolve each entity's effective layer (nearest nonzero ancestor) and explicit ACI (BYBLOCK inherits parent insert color, BYLAYER uses resolved layer). Transform nested geometry around each block base into coordinates relative to root base. Ordered signature is every (start,end,effective layer,ACI), retaining line direction and order. All and only identical signatures can share a specialized definition, with each exclusive placement in its own group. Therefore the number of variants is exact minimum in this frozen flat-block model. The original root insertion point/rotation/scale/layer/color remain; specialized base=0. Reusing across two different original block names is allowed when definitions resolve identically. Future recoloring/re-layering of a root insert does **not** propagate the old inheritance rules; that's why this is a freeze/export and the original declarative source is retained. Not a guarantee about future editing, original hierarchical minimum, compressed DXF size, or all CAD palettes.

Hero: A/B/C/G share a variant, D/E differ by inherited color/layer, F is exclusive. See receipt for exact mapping. Nonzero nested base points and quarter rotations are resolved. DXF model-space extents and view are set so exchange applications can scale the drawing sensibly.

## Verified

- 31 synthetic motifs, 28 approved / 3 variant-budget holds. Approved 165 top-level placements →114 shared explicit variants; 1,459 total expanded lines →1,026 stored variant lines (vs one flat definition per placement). Original nested source has 91 definitions; specialization can increase definition count in exchange for explicit styles. No claim of smaller than original nested source.
- Independent ancestral lookup and complex-number affine transforms, exhaustive partitions: 671 cases, 64,689 partitions, 17,931 expanded line signature probes (approved fixtures + randomized cases); 15 malformed cases rejected.
- Actual ezdxf 1.4.5 reload/audit/drawing frontend recorder: 1,459 source/target line pairs, 5,836 endpoint-coordinate probes, max error vs integer oracle 7.11e-14; max pair error 5.69e-14. Effective layer, native ACI pen, color, width and order match exactly. Native SVG rendered by actual Inkscape 1.4: 7,168,000 RGBA pixel positions, zero differences. 
- Actual LibreOfficeDev 26.8.0.0.alpha0 direct DXF→PDF across all 28 pairs, 2,918 stroke segments, same path/color, 14,051,296 RGB pixel positions at 72dpi (MuPDF), zero differences. This is not byte equality of native PDF. Wrong explicit color in one shared hero variant changes four placed line colors in actual ezdxf, detected.
- Inkscape's direct DXF import could not complete in the installed environment: extension missing tinycss2, no SVG produced. No software installed to bypass it; Inkscape rendered actual ezdxf-generated SVG instead. LibreOffice provided independent direct DXF import. Other CAD versions/palettes, interactive edits and market demand are untested.

Included source JSON, all source DXFs, supported specialized DXFs and model/receipt JSON, native hero source/specialized PDF+SVG+PNG, wrong-color DXF, verification source/results, MIT and overview PDF. Native artifacts have pinned hashes.

## Reproduce

Optional proof dependencies: installed ezdxf, Pillow, PyMuPDF, Inkscape, LibreOffice soffice (versions above).

```sh
bash tests/verify_release.sh "$(pwd)/../block-fresh-proof"
```

Generates original inputs and actual output files, checks deterministic DXF class declarations across Python hash seeds, reruns exhaustive oracle and native app checks, reads archived DXFs, checks pinned example PDF/SVG/PNG/negative artifact against regenerated native evidence. Native PDF/container metadata need not byte-match; raster/path and pinned original bytes are checked separately. See SOURCES.md.
