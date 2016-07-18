Binaries follows three segment versioning: `x.y.z`

# First segment: `x`
This value changes when changes made in `MilpManager` require changes in implementations of solvers' bindings.

# Second segment: `y`
This value changes when changes made in `MilpManager` does not require changes in implementations of solvers' bindings, but there might be API changes requiring recompilation of software using libraries. E.g., new operation, change in naming.

# Third segment: `z`
This value changes whem changes made in `MilpManager` does not break binary or source compatibility with already compiled software. These are mostly bugfixes.

# Warning

Please be aware, that this versioning scheme was not used in versions older than 1.0.0, so there might be changes not conforming to above description.