# General Selection Specification

### Contents

0. [References](#references)
1. [Overview](#overview)
2. [Functionality](#functionality)
2. [User Stories](#user-stories)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)


## Revision History

| Version | User             | Date           | Notes                                     |
|--------:|------------------|----------------|-------------------------------------------|
| 0.1     | Zdravko Kolev    | July 15, 2019  | Initial Draft                             |

## References
[Row Selection](https://github.com/IgniteUI/igniteui-angular/wiki/Row-Selection-(Grid-feature))

[Multi-cell Selection](https://github.com/IgniteUI/igniteui-angular/wiki/Grid-Multi-cell-selection-Specification)

## Overview
Different selection scenarios should be supported by the igxGrid.

### Objectives
1. Each selection type (row/cell) should have the ability to be disabled.
2. Both selection types should be working simultaneously.
..

## Functionality
Provide a way to configure different selection scenarios with the usage of just one `selection` @Input. This input will accept Enumeration value with five different types:
1. `None` - Row and Cell selections would be disabled for the Grid
2. `Single-cell selection` - Selection of only one cell within the grid would be available.
3. `Single-cell and single-row selection` - when a cell is clicked, the cell and row will be both selected, different styling will be applied to both row and cell element
4. `Multi-cell selection` - Currently, this is the default state of the selection in the grid. Multi-cell selection is available by mouse dragging over the cells, after a left button mouse click.
5. `Multi-row selection` - Cell selection won't be possible, multi-row selection would be available by using a key combination like `ctrl`+`click`, or by pressing the `space` key once a cell is focused.

### Limitations and concerns
- Simultaneous Multi-cell and multi-row selection - If we want to have both multi-cell and multi-row selection, `rowSelectable` should be `true` and `multiCell` selection should be set.
- `Selection` is set to `none` along with `rowSelectable=true` - in this case, you will have multi-row selection with checkboxes, we are not going to prevent the selection.
- `Selected rows` should be exposed as a collection in the `Copy Clipboard functionality`
- Integration of the new Selection with MRL and KB navigation
- Consider removing of the `focus` on a cell - Note: KB navigation will benefit from this

### End User Experience
[To be updated with action images after the design meeting]

### Developer experience

------------------------------------------------------------------------------------------
**(Alternative approach)**
We should provide two different @Inputs with Enumeration selection types:
- `rowSelectable` - none, multi (will have checkboxes), single (will have checkboxes)
- `cellSelectable` - none, multi, single
------------------------------------------------------------------------------------------

## User Stories
## ARIA support
## Assumptions and Limitations
## Test plan

