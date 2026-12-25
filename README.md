# KnotJoinBerth

[配布ZIPをダウンロード](./KnotJoinBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Keep a piecewise cubic Bezier profile exactly the same while reducing redundant B-spline knot multiplicities.**

A procedural line-art/CAD profile may arrive as separate cubic Bezier spans even where joins are much smoother than C0. Simply converting each join to a triple knot retains unnecessary control poles. Approximate fitting or ordinary knot removal tolerances can change geometry or parametrization. KnotJoinBerth uses exact rational arithmetic, determines the highest actual derivative continuity at each original parameter join, and constructs the minimum-pole protected clamped cubic polynomial B-spline.

## Run

Python 3.10+, standard library only. No API, network or paid software.

```sh
python3 knot_join.py examples/case00.json spline.json receipt.json
```

Both result paths must be new. Exit 0 writes spline data and receipt; 2 holds with receipt if minimum exceeds pole budget; 3 rejects invalid/unsupported or I/O failure. Partial new files may remain after I/O failure; do not use them. Original input is unchanged.

Input: `breaks` (global increasing parameter boundaries), `spans` (four planar control points per span), `protected` (1-based join index as string→minimum multiplicity 1–3), `max_poles` (0–25). Integers/rational string n/d, no decimal floats. Protected joins preserve at least the selected knot multiplicity; not particular old control pole locations or separate editable Bezier sub-segments. Output degree 3, periodic false, rational false (unit weights), unique knots/multiplicities/rational poles. Receipt gives continuity, theoretical minimum, protection and selected multiplicity.

A native FCStd may be produced using installed FreeCAD Python bindings (example tested on Linux):

```sh
PYTHONPATH=/usr/lib/freecad-python3/lib /usr/bin/python3 export_fcstd.py examples/case00.json spline.json profile.FCStd
```

This saves the original Bezier spans, original full-multiplicity B-spline and minimized B-spline as separate Part features, and reopens/evaluates them. In the FreeCAD tree toggle feature visibility to inspect overlapping curves. Native documents for all 28 approved synthetic cases are included.

## Scope and optimum

1–8 polynomial nonrational cubic XY spans, strictly x-increasing control points (minimum gap 0.001), exact C0 connections, global parameter range [-64,64], gaps ≥1/16, bounded rational point values and denominator. No loops, discontinuities, periodic curves, rational weights, higher degree, arbitrary CAD import, approximate smoothing or G1/G2-only criterion. Models are open decorative profiles, not machining/tolerance certification.

Compare actual left/right derivatives with each span's own duration. For cubic C^k at a join with k=0,1,2,3, minimum multiplicity is respectively 3,2,1,0. When C3 all polynomial coefficients agree on the translated parameter domain, no knot is required. A geometrically aligned tangent alone is not C1 if parameter speeds differ. Raise each minimum to the protected lower bound. For this fixed degree/clamped polynomial spline with original joins as candidate knots, control count is 4 + sum interior multiplicities, so the minimum is additive. Solve exact rational Cox-de Boor basis equations at four distinct interior parameter points per original span; both functions cubic there, so all coefficients agree. Independent Boehm insertion restores each original triple knot and recovers all original Bezier control points exactly. No tolerance used for the symbolic result; actual FreeCAD uses floating-point double precision.

Hero case00: six spans, natural continuity [C3,C2,C1,C0,C3], protected minimums 2 and 1 at the first and fifth joins; selected multiplicities [2,1,2,3,1], 19→13 poles. Other examples remove fully redundant knots entirely.

## Verified

- 31 synthetic profiles, 28 approved / 3 pole-budget holds; 140 approved spans, 448→316 control poles, 24 protected joins. Actual continuity classes: 31 C0, 35 C1, 20 C2, 26 C3.
- Independent shifted power polynomials + exhaustive multiplicity choices + exact Boehm insertion: 671 cases, 131,054 multiplicity candidates, 7,308 recovered Bezier control points, 1,447 exact insertion operations; 15 invalid cases rejected.
- Actual FreeCAD 1.0.0/OpenCascade: source Bezier curves, source full-multiplicity spline, compact spline. Generated and saved/reopened checks each cover 4,620 positions and 4,340 interior derivative samples against independent analytic reference (three representations per sample). Max position error 1.137e-13 coordinate units, source/compact difference 2.274e-13, derivative 1.990e-13. Coordinates in mm for native shapes; derivative units are mm per parameter unit. All native edges valid. Native negative single pole y+0.1mm causes 0.044412mm sampled position difference, detected. Mathematically exact output JSON separate from finite native floating-point precision.
- Native FCStd files contain original spans/full/minimized and negative control. Pinned hashes of 29 original files, actual reopen. No human GUI live edit, renderer screenshot, other CAD kernel, physical manufacturing or demand claim.

## Reproduce

Core and oracle require standard library. Native proof requires installed FreeCAD bindings. On recorded Linux environment:

```sh
bash tests/verify_release.sh "$(pwd)/../knot-fresh-proof"
```

This regenerates all inputs/results, compares all exact JSON, reruns exhaustive oracle, actual native generation and FCStd reopen, and reopens archived pinned FCStd files. Native FCStd metadata may differ on regeneration; semantic curve identities/sampled evaluations, and original hashes, are checked separately. See SOURCES.md. MIT.
