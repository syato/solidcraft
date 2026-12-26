## Change

A weld procedure (WPS) carries a sketch of the joint with every pass numbered in the order it is welded. SolidCraft already lays a groove weld out in passes, but there was no way to get that sketch out. This adds one read-only command, `weld.pass_diagram`: give it a weld's `id` and it returns the weld's section, cut square half way along the joint, as an SVG at 1:1, or writes it to a `path`. Nothing in the design changes. This is the first of the two parts agreed in #40133: the command and the picture, no UI.

What is drawn:

- The weld's saved layout, also while the weld is shown as one bead, else the one it lays by itself. Another layout can be drawn with `passes` without saving it. No size is given per pass.
- The passes in the weld's colour, light and dark layer by layer; every part the plane cuts in grey, hatched. A backing strip appears only if it is a part of the design. Outlines and numbers are black, and the tints stay light, so the picture still reads on a black and white copy.
- A number that does not fit in its pass stands beside the drawing with a line to it. The line underneath gives the thickness, layers and passes.

It draws straight grooves welded from one side. Grooves prepared or welded from both sides (X, K, double U, double J), a T joint's groove with a root bead behind the stem (melt-through or a backing run), a groove with an added fillet, welds round a pipe or bend, flare grooves and other weld types are refused with the reason, and no file is written.

`Section::passes` is now two steps: the passes as plane regions, then a body from each. The picture uses the first step alone. The passes of one weld are worked out beside each other on threads, which also shortens the ordinary build of a weld shown in passes. The new section code sits beside the pass code it shares, in `feature-weld`; `cargo xtask app-geometry` and `layers` pass, and I can move it into solidcore if you would rather have it there.

Changes a default: no

Part of #40133

### Speed

Release build, 4 cores (Xeon, 2.1 GHz), median of 15, 35° single bevel. "4 passes" is 16 mm plate in 3 layers, "23 passes" 60 mm plate in 12 layers.

| ms | 4 passes | 23 passes |
|---|---|---|
| Before: the only way to the passes, the weld built with a body for each | 160 | 901 |
| The picture's section, weld on an open root | **39** | **127** |
| The picture's section, weld saved on a backing strip | **53** | **136** |
| The same weld with its bodies, after this change | 160 | 709 |

23 passes are within the 150 ms you asked for. 4 passes are not at 20 ms. Where the 39 ms go: 18 ms find the groove on the parts, 16 ms work out the passes in the plane, the rest cuts the parts.

- Finding the groove is the weld's own code, unchanged here. A weld of one bead takes 20 ms in all, so it alone is about the whole budget.
- The passes in the plane need one region boolean for each layer, one for each pass and one for each pair of passes that overlap: 11 for the 4 passes, about 3 ms each and 33 ms in turn. On threads the longest chain is 4 of them, about 12 ms. For the 23 passes the work in turn is 319 ms, so 80 ms is the least 4 cores can do; it takes 90 to 106.

So going lower needs a faster plane region boolean or a faster groove read, and either would help every weld. I left both alone here.

A black and white version could be an option later if you want one; it is not in this PR.

## Validation

- New engine tests: 35° bevel, 7 mm gap, backing strip, ten thicknesses from 19 to 60 mm (4 to 23 passes). Layers, passes and order match the layout given; the pass areas add up to the weld's section within 1e-6; every number lies inside its own pass and no other, by exact region booleans.
- After the thickness parameter changes from 19 to 25 mm the next export draws 25 mm. An export leaves the design, its undo list and its saved state as they were.
- X and K grooves, a weld made from both sides, a fillet, a suppressed weld, an empty or zero layout and a path that is not `.svg` are refused with the reason, and no file is written.
- The SVG read by another renderer (resvg) at 200 dpi measures what the reply says, and 6 % of the paper copies black: the lines and figures. Chromium also shows it at its real size.
- In `feature-weld`: the regions drawn have the areas the pass bodies' volumes give, and layers laid upright are drawn upright.
- Added with the second commit, after the first review: a model behind the design is evaluated before it is drawn; an export cancelled before the write leaves the old file, and one cancelled after it still says the file was written; the saved layout is drawn while the weld is shown as one bead; a T joint's groove with melt-through or a backing run behind the stem is refused; with a `path` a plugin needs the `file` group, and a dry-run batch refuses the command.
- All library tests of the crates changed by the second commit: `feature-weld` 825 passed, `mcp` 326 passed, `engine` 13,831 passed and 1 failed: `fillet_fit_taper_closes_to_a_point`, which is in `tests/KNOWN_FAILING_TESTS`. Five of the engine's passed on a second run alone: the first time they stopped for lack of free memory beside a Clippy build. The `engine` and `mcp` runs were made just before the last edit, which only reworded the refusal of the T joint's groove and added its melt-through test in `feature-weld`. `io` is changed by the first commit only: 1605 passed there.
- `cargo xtask ci`: steps 1 to 17 pass (format, licences, layers, app-geometry, lists, Clippy and the others). `cargo xtask wasm` passed on the first commit (61 crates) and was not run again. I did not run the whole-workspace test step, so that is left to CI.

A new weld takes at most a 4 mm gap for a single bevel and no backing strip as its root, so the 7 mm cases are tested as welds saved by earlier versions.

## Screenshots of the behavior

Written by the command itself for 25 mm and 60 mm plate with a 4 mm gap (MAG 135, PA). The layouts are the ones SolidCraft lays by itself, which split a layer wider than AWS D1.1 Table 5.3 allows. The strip underneath is an ordinary part of the design.

<img src="https://raw.githubusercontent.com/syato/solidcraft/4aaec5a7a3eb6d512f41b60761936fb90d46719d/weld-pass-diagram/auto25.png" width="308" alt="25 mm plate, 5 layers, 7 passes"> <img src="https://raw.githubusercontent.com/syato/solidcraft/4aaec5a7a3eb6d512f41b60761936fb90d46719d/weld-pass-diagram/auto60.png" width="438" alt="60 mm plate, 10 layers, 21 passes">

The 25 mm picture reduced to pure black and white at 200 dpi:

<img src="https://raw.githubusercontent.com/syato/solidcraft/4aaec5a7a3eb6d512f41b60761936fb90d46719d/weld-pass-diagram/auto25-bw.png" width="308" alt="The 25 mm picture in black and white only">

## Integration status

Built and tested on upstream `main` at 47d91ba1d8. It merges cleanly with `main` at fa917fb481, where none of the files changed here differ. I found no open PR that covers this.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01WTTtWJf2J4z386b6adNTh3
