# General Selection Specification

### Contents

1. [References](#references)
2. [Overview](#overview)
3. [Functionality](#functionality)
    [3.1. End User Experience](#end-user-experience)
    [3.2. API](#api)
4. [User Stories](#user-stories)
5. [ARIA support](#aria-support)
6. [Assumptions and Limitations](#assumptions-and-limitations)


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

Provide a way to configure different selection scenarios with the usage of one `selectionMode` @Input. 

### <a name='end-user-experience'>3.1 End User Experience</a>  

This input will accept Enumeration value with five different types:
1. `None` - Row and Cell selections would be disabled for the Grid
2. `Single-cell selection` - Selection of only one cell within the grid would be available.
3. [Remove] `Single-cell and single-row selection` - when a cell is clicked, the cell and row will be both selected, different styling will be applied to both row and cell element
4. `Multi-cell selection` - Currently, this is the default state of the selection in the grid. Multi-cell selection is available by mouse dragging over the cells, after a left button mouse click.
5. `Multi-row selection` - Cell selection won't be possible, multi-row selection would be available by using a key combination like `ctrl`+`click`, or by pressing the `space` key once a cell is focused
6. `Multi-row and multi-cell selection`- Simultaneously select cells and rows, Row checkboxes will be available for the row selection
7. [Add] `Single row, multi-cell` -

Use `hideRowSelectors` in order to hide the Row selectors on row selection (old property name was `rowSelectable`), the default value is `false`, which means that when the user sets `selectionMode` to **single-cell and single-row selection**, **multi-row selection** or **multi-row and multi-cell selection** Row selectors will be visible (checkboxes). The end user should explicitly set `hideRowSelectors` to `true` in order to hide them.

### <a name='api'>3.1 API</a> 

|Name|Type|Description|
|:---|:--|:--|
| selectionMode | Enumeration | Set selection mode type - `None`, `Single-cell selection`, `Single-cell and single-row selection`, `Multi-cell selection`, `Multi-row selection`, `Multi-row and multi-cell selection` |
| hideRowSelectors| Boolean | Hide `Row selectors`, default value is `false` |

### Limitations and concerns
- `Selected rows` should be exposed as a collection in the `Copy Clipboard functionality`.
- Integration of the new Selection with MRL and KB navigation.
- Consider removing of the `focus` on a cell - Note: KB navigation will benefit from this.

### End User Experience
[To be updated with action images after the design meeting]

### Developer experience
## User Stories
## ARIA support
## Assumptions and Limitations
## Test plan

