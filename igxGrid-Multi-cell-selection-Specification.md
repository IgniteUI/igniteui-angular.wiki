# igxGrid Multi-cell Selection Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [Test Scenarios](#testing)
7. [References](#references)


## Revision History

| Version | User             | Date             | Notes                                     |
|--------:|------------------|------------------|-------------------------------------------|
| 0.1     | Zdravko Kolev    | January 11, 2019 | Initial draft                             |

## <a name='overview'>1. Overview</a>

igxGrid multi-cell selection feature enables range selection of cells in the grid. This feature will be useful for highlighting of cell data and copying data to the Clipboard.

### Objectives

The feature includes the following:

**Variety of multi-cell selection capabilities:**

1. `By mouse drag` - Click the left mouse button and drag over another cell, on releasing of the mouse a range will be created between the two cells. **Note:** Any other existing cell selection will be cleared.

2. `By Ctrl key press and Mouse drag` - Performing mouse drag action while `Ctrl key` is pressed, will create a new range selection. **Note:** Any other existing cell selection will be persisted.

3. `Instand multi-cell selection` by using `Shift key`. Select single cell and select another single cell by holding the `Shift key`. Cell range between the two cells will be selected. **Note:** If another `second` cell is selected while holding `Shift key` the cell selection range will be updated based on the `first` selected cell position.

4. `Keyboard multi-cell selection` by using the `Arrow keys` while holding `Shift key` **Note:** Multi-cell selection range will be created based on the focused cell.
## <a name='user-stories'>2. User Stories</a>
