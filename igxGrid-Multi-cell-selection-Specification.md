# [In Progress] igxGrid Multi-cell Selection Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Test Scenarios](#testing)
6. [References](#references)


## Revision History

| Version | User             | Date             | Notes                                     |
|--------:|------------------|------------------|-------------------------------------------|
| 0.1     | Zdravko Kolev    | January 11, 2019 | Initial draft                             |
| 0.2     | Zdravko Kolev    | January 14, 2019 | Adding all remaining sections of the spec |
| 0.3     | Zdravko Kolev    | January 18, 2019 | Finalyzing spec |

## <a name='overview'>1. Overview</a>

igxGrid multi-cell selection feature enables range selection of cells in the grid. This feature will be useful for highlighting of cell data and copying data to the Clipboard.

### Objectives

The feature includes the following:

**Variety of multi-cell selection capabilities:**

1. `By mouse drag` - Click the left mouse button and drag over another cell, on releasing of the mouse a range will be created between the two cells. **Note:** The selection should be `rectangular`.

2. `By Ctrl key press and Mouse drag` - Performing mouse drag action while `Ctrl key` is pressed, will create a new range selection. **Note:** Any other existing cell selection will be persisted (multiple cell selections).

3. `Instand multi-cell selection` by using `Shift key`. Select single cell and select another single cell by holding the `Shift key`. Cell range between the two cells will be selected. **Note:** If another `second` cell is selected while holding `Shift key` the cell selection range will be updated based on the `first` selected cell position (starting point).

4. `Keyboard multi-cell selection` by using the `Arrow keys` while holding `Shift key` **Note:** Multi-cell selection range will be created based on the focused cell.

5. Continuous multiple cell selection is available, by clicking with the mouse and dragging outside the grid.

6. Clicking with the left mouse key while holding Ctrl key will add single cell ranges into the selected cells collection.

## <a name='user-stories'>2. User Stories</a>

Developer:

- Multiple cell selection shoud be available by default.
- Should be able to `add` multi/single selection with the API.
- Should be able to `get` multi/single selection with the API.
- Should be able to `clear` multi/single selection with the API.
- Should be able to handle multi-selection `change` event.

[TODO - Design Team] End user:

- Should be able to **select** multipe cells with mouse dragging.
- Should be able to **deselect** multiple cells with mouse dragging.
- Should be able to select/deselect range of cells by long-pressing `Shift key` and using the Arrow keys. The selection should be `rectangular`.
- Should be able to select single cell and range of cells by long-pressing `Ctrl key` and clicking with the left mouse key on the cells.

### Acceptance criteria 

## <a name='functionality'>3. Functionality</a>

### [TODO - Design team] 3.1. End User Experience

[To be updated with action images after the design meeting]

### 3.2. Developer experience 

Multiple cell selection will be available by default, no need to use `Input`

```typescript
<igx-grid #grid1 [data]="data">
    <igx-column *ngFor="let c of columns" [field]="c.field" [groupable]="true">
    </igx-column>
</igx-grid>
```


**Get/Set selected cells:**

Get:
```typescript
this.grid.selectedRanges();
```

Returns array of Objects based on the Cell values.

Set:
```typescript
this.grid.selectedRanges({
      rowStart: 4, // `number|IgxGridRowComponent` start row index
      rowEnd: 8, // `number|IgxGridRowComponent` end row index
      columnStart: "FirstName", // `string|IgxColumnComponent` Column of the starting column
      columnEnd: "Age" // `string|IgxColumnComponent` Column of the ending column
   });
```

**Clear multi-cell selection:**

```typescript
this.grid.selectedRanges([]);
this.grid.selectedRanges(null);
```

Clears all selected cells.

### 3.3. Other igxGrid features integration
The selection is index based (DOM elements selection).

`getSelected()` will return all visible cells based on the data operation.

* Sorting - When sorting is performed selection **should not be cleared**. It will leave currently selected cells the same while sorting ascending or descending.
* Paging - On paging selected cells **should not be cleared**. Selection will be persisted across pages.
* Filtering - When filtering is performed selection **should not be cleared**. `getSelected()` will return only the visible cells on filterin. If filtering is cleared it will return the initially selected cells.
* Resizing - On column resizing selected cells **should not be cleared**.
* Hiding - Should **should not clear** the selected cells. If column is hidden, the cells from the next visible column will be selected.
* Pinning - Selected cell **should not be cleared**. Same as hiding
* Group by - On column grouping selected cells **should not be cleared**.

### 3.4. [TODO - Design team] User Interface

### 3.5. Keyboard Navigation

**Cover the following keyboard interactions while Shift key is pressed**
- <kbd>Shift</kbd> + <kbd>Arrow Up</kbd> to select the cell above the focused cell.
- <kbd>Shift</kbd> + <kbd>Arrow Down</kbd> to select the cell below the focused cell.
- <kbd>Shift</kbd> + <kbd>Arrow Left</kbd> to select the cell on the left of the focused cell.
- <kbd>Shift</kbd> + <kbd>Arrow Right</kbd> to select the cell on the right of the focused cell.

**When Ctrl key is clicked keyboard navigation functionality [stays the same](https://github.com/IgniteUI/igniteui-angular/wiki/igxGrid-Specification#kb-navigation)**

### 3.6. API

**IgxGridComponent**

**Outputs**

| Name                 | Description                 |
| -------------------- | --------------------------- |
| Event emitters       | Notify for a change         |
| onRowSelectionChange | Used when row selection has changed, emits when the cell selection has been changed. | 
| onCellSelectionChange| Used when cell selection has changed, emits when the cell selection has been changed. |

**Methods**

| Name                 | Description                 |
| -------------------- | --------------------------- |
| selectedRanges       | Gets/Sets the selected cells, returns array of selected Objects |

## 4. ARIA Support

## <a name='testing'>5. [TODO - Phoenix team] Test Scenarios</a>

### Automation

#### Basic

*
*
*

#### Integration

* Sorting
* Paging
* Virtualization
* Filtering
* Selection
* Row Selection
* Resizing
* Summaries
* Hiding
* Pinning
* Updating

### Manual

#### Basic

#### Integration

## <a name='references'>6. References</a>
> **Specify all referenced external sources.**