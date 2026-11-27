# IRIS-6 — a printable mechanical vault
A small hand-operated desk vault with six radially sliding petals driven by a manually rotated cam ring. Sci-fi industrial design, no electronics. A functional CAD benchmark, not a secure safe or sealed container. Goal: build and deliver real parametric CAD, validated digital assembly, printable parts, reproducible source, and practical print/test instructions.

## Master prompt
Act as a senior mechanical engineer, industrial designer, CadQuery/Python specialist, and FDM manufacturing engineer. Read every prompt in prompt_series before beginning. Execute them in order and improve the concept whenever evidence supports a better design. Use CadQuery with a working OpenCASCADE backend and local execution; FreeCAD, MCP, and a graphical editor are optional. Do not stop at text or decorative renders. Create executable source, actual STEP and STL per part, assembly STEP and kinematic visualization, fit coupons, BOM, and a documented build/test workflow. Verify geometry, motion and part printability programmatically and visually. Commit outputs to this repository on an appropriate branch. If execution is unavailable, commit runnable source and clearly state what was not generated or tested. Do not invent physical results or start a printer.

## Target concept
IRIS-6 mechanical vault: nominal 125 mm OD, 55 mm total height, approximately 45–50 mm clear central opening when open, six radial sliders driven by six identical curved cam slots in a captive rotating annulus. Sliding segments are rigid, coplanar, non-overlapping and retract radially into an annular housing. They approximate a closed aperture, not a light-tight optical iris. Central removable cup holds small coins/dice. Positive travel stops and optional click detents; no magnets, electronics, sharp edges or loose hardware required. Aesthetic: graphite housing, teal cam ring and six warm copper/orange petals, radial ribs, engraved OPEN/CLOSE arrows and IRIS-6 marking, optional cutaway demonstrator cover. No weapon or pressure-vessel functions. Bambu A1 Mini 180 mm cube build envelope; 0.4 mm nozzle assumed; each part with orientation and brim must fit. Print each color separately; no AMS required. Use sensible alternate dimensions if needed; document tradeoffs and actual final dimensions. The visual concept is inspiration, not a dimensional drawing.

## Prompt sequence
1. Requirements, concept, kinematics
2. Parametric foundation and manufacturing coupons
3. Mechanism geometry and motion
4. Assembly, aesthetics and functional detail
5. Verification and export
6. Print package, iteration and release

The agent must preserve the user experience of a smooth hand twist causing six coordinated petals to reveal a small compartment. If a six-petal design is geometrically impractical, solve or report limitations before considering alternatives. Prioritize an actually printable mechanism over visual complexity.
