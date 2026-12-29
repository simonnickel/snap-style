# Ideas

## Unreviewed

- **Flow layout without a proposed width**: `StyleFlowLayout` treats a missing width as 0, such as with `fixedSize()`, so each item takes a line of its own. An `HStack` places them on one line.
- **Rounding in the flow layout**: `sizeThatFits` and `placeSubviews` of `StyleFlowLayout` compare different sums with the available width. When a line fills it exactly, rounding can let them disagree, so the content extends beyond the reported size.
- **Build warnings**: A clean build is not free of warnings. `StyleListRow.swift` and `StyleListRow+Navigation.swift` use `SnapStyleComponents` without importing it, and `Sources/X-Examples/README.md` is an unhandled file of its target.
- **Wide item in the flow layout**: `StyleFlowLayout` gives each item its ideal size, so an item wider than the layout, such as a long text, extends beyond it instead of wrapping.
- **Reported width of the flow layout**: With an item wider than the proposed width, `StyleFlowLayout` reports the width of that item but breaks the lines at the proposed one. Proposing the reported width can then place more items on a line and change the height.
