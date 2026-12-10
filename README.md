# AuSolveris

AuSolveris develops numerical acoustics and geometry tools for loudspeaker systems. The current development baseline includes bounded simulations of baffled round and rectangular horns driven by an electromechanical driver, with numerical checks on throat loading, mesh sensitivity and directivity on selected cases.

## FreeCAD horn workflow

The [FreeCAD example](examples/freecad/README.md) shows how to export the enclosed **air volume**, specify STL units and cap orientation, load a driver model with lumped chamber volumes, and compute electrical input impedance and on-axis SPL. It includes a six-frequency fixture at 1 V RMS and 1 m and a tool to compare the sweep with measured data.

The fixture uses rigid walls, planar port caps and an equivalent piston in an infinite baffle. Its reference curves and comparisons are numerical. Applying this model to real hardware requires a measured driver, known mounting and chamber conditions, mesh convergence over the frequency range of interest, and comparison with calibrated acoustic and electrical measurements.

See the [voltage-driven horn benchmark notes](repo-docs-pack/docs/50-operations/voltage-driven-round-horn.md) for the numerical cases and their scope.
