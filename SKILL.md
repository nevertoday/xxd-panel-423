---
name: xxd-panel-423
description: "XXD Panel 423｜Cutout Doodle Poster: turns a photo into a vertical diptych with the original photographic scene above and a warm-white editorial design below. The lower half isolates a precise vertical crop of the main subject and places it within enlarged geometric circles, with the subject's colors carried into soft pastel accents. Hairline frames and free doodle lines cross the crop edge, joining the photograph to the page; a central-axis arrangement, diagonal counterweight and circles bleeding off the edge keep the layout asymmetrical. Large black title lettering overlaps a pale slender display word, with a small exhibition caption at lower right; the title names a visible object, action or place. The open areas stay clear. Outputs PNG top-bottom comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-423 or asks for a photo-crop, single-line doodle and relaxed lifestyle editorial poster from a photo."
---

# XXD Panel 423

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph in its true photographic look. The lower half is a warm-white editorial design built around a precise vertical rectangular crop of the photo's core subject, with its outer contour abstracted into enlarged geometric circles. The crop and circles occupy much of the lower composition, arranged around a central axis; circles bleed off the page and diagonal elements answer them for an asymmetric balance. Hues come from the photograph, with soft pastel accents and black as the only dark colour. Hairline frames and free doodle lines run past the crop edge onto the ground, interlocking with the photograph at the boundary. Image and lettering fill most of the lower half, while empty areas remain undecorated. Across the upper part of the design, the largest title overlaps one pale, slender display word; it names a specific object, action or place in the photograph, with no reflective musings. A single line of small exhibition-label text sits at the lower right. Text may be in any language; Chinese is in simplified characters. Reject a full-bleed decorative background, extra ornament in empty areas, a title expressing a feeling, and lettering that does not name something concrete in the photo.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-423/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-423-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
