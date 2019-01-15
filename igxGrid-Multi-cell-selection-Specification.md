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

## <a name='overview'>1. Overview</a>

igxGrid multi-cell selection feature enables range selection of cells in the grid. This feature will be useful for highlighting of cell data and copying data to the Clipboard.

### Objectives

The feature includes the following:

**Variety of multi-cell selection capabilities:**

1. `By mouse drag` - Click the left mouse button and drag over another cell, on releasing of the mouse a range will be created between the two cells. **Note:** Any other existing cell selection will be cleared. The selection should be `rectangular`.

2. `By Ctrl key press and Mouse drag` - Performing mouse drag action while `Ctrl key` is pressed, will create a new range selection. **Note:** Any other existing cell selection will be persisted.

3. `Instand multi-cell selection` by using `Shift key`. Select single cell and select another single cell by holding the `Shift key`. Cell range between the two cells will be selected. **Note:** If another `second` cell is selected while holding `Shift key` the cell selection range will be updated based on the `first` selected cell position (starting point).

4. `Keyboard multi-cell selection` by using the `Arrow keys` while holding `Shift key` **Note:** Multi-cell selection range will be created based on the focused cell.

**Copy From/To Microsoft Excel**

1. Select multi-cell range from the `igxGrid` and press `Ctrl + C`. Open `Excel file` and press `Ctrl + V` to paste the selected cells.

2. Select multi-cell range from the `Excel file` and press `Ctrl + C`, select `igxGrid` cell and press `Ctrl + V`. **Note:** If multiple cells are selected, different than the copied cells range, the Paste procedure will be successful as well.

## <a name='user-stories'>2. User Stories</a>

Developer:

- Should be able to set single or multiple cell selection type.
- Should be able to `add` multi/single selection with the API.
- Should be able to `get` multi/single selection with the API.
- Should be able to `clear` multi/single selection with the API.
- Should be able to handle multi-selection `change` event.

End user:

- Should be able to **select** multipe cells with mouse dragging.
- Should be able to **deselect** multiple cells with mouse dragging.
- [To Be Discussed] Should be able to see status of the selected cells like min, max, sum, count etc. in the summaries area.
- Should be able to select/deselect range of cells by long-pressing `Shift key` and using the Arrow keys. The selection should be `rectangular`.
- Should be able to select/deselect **single** cell by long-pressing `Ctrl key` and clicking with the left mouse key on the cells. _Note:_ Selection of **multiple cell ranges** is not possible while holding `Ctrl key`. Only single cell could be selected with `Ctrl key`.

### Acceptance criteria 

## <a name='functionality'>3. Functionality</a>

### [TODO - Design team] 3.1. End User Experience

[To be updated with action images after the design meeting]

### 3.2. Developer experience 

The ability to enable multi-cell selection from the UI is by enabling `multiCellSelectable` property.

```typescript
<igx-grid #grid1 [data]="data" [multiCellSelectable]="true">
    <igx-column *ngFor="let c of columns" [field]="c.field" [groupable]="true">
    </igx-column>
</igx-grid>
```

`multiCellSelectable` for consistency with `rowSelectable`

This peroperty will `enable` the multi-selection to all columns/rows of the grid.

Both `select` and `deselect` capabilities are controllable through the grid's API.

**Get selected cells:**

```typescript
this.grid.selectedCells();
```

Returns array of the selected IgxGridCellComponent (IgxGridCellComponent {gridAPI: IgxGridAPIService, selection: IgxSelectionAPIService, cdr: ViewRef_, element: ElementRef..)

**Set multi-cell selection(single and multi):**

```typescript
this.grid.setSelectedCells({
      rowStart: 4, // `number|IgxGridRowComponent` start row index
      rowEnd: 8, // `number|IgxGridRowComponent` end row index
      columnStart: "FirstName", // `string|IgxColumnComponent` Column of the starting column
      columnEnd: "Age" // `string|IgxColumnComponent` Column of the ending column
   });
```

**Clear multi-cell selection:**

```typescript
this.grid.clearSelectedCells();
```

Clears all selected cells.

### 3.3. Other igxGrid features integration

* Sorting- When sorting is performed selection **should be cleared**.
* Paging - On paging selected cells **should remain selected**.
* Virtualization - Selected cells **should remain selected** on scrolling. On continuos dragging of selected cells, the grid should scroll on multi-cell selection.
* Filtering - When filtering is performed selection **should be cleared**.
* Row Selection - When `rowSelectable` property is set to `true`, cell selection should work appropriately.
* Resizing - Selected cells **should remain selected**.
* Summaries - Should calculate different functions of the selected range. When GroupBy is enabled, cell selection should ignore SummaryCells and not select them.
* Hiding - **Should deselect the cell** which is part of the hidden column.
* Pinning - Selected cell **should remain selected**.
* Updating - Selected cell **should remain selected**.

### 3.4. [TODO - Design team] User Interface

### 3.5. Keyboard Navigation

**Cover the following keyboard interactions while Shift key is pressed**
- <kbd>Shift</kbd> + <kbd>Arrow Up</kbd> to select the cell above the focused cell.
- <kbd>Shift</kbd> + <kbd>Arrow Down</kbd> to select the cell below the focused cell.
- <kbd>Shift</kbd> + <kbd>Arrow Left</kbd> to select the cell on the left of the focused cell.
- <kbd>Shift</kbd> + <kbd>Arrow Right</kbd> to select the cell on the right of the focused cell.

### 3.6. API

**IgxGridComponent**

**Inputs**

| Name               | Type | Description                 |
| ------------------ | ---- | --------------------------- |
| multiCellSelectable | bool | Enable multi-cell selection | 

**Outputs**

| Name                 | Description                 |
| -------------------- | --------------------------- |
| Event emitters       | Notify for a change         |
| onRowSelectionChange | Used when row selection has changed, emits when the cell selection has been changed. | 
| onCellSelectionChange| Used when cell selection has changed, emits when the cell selection has been changed. |

**Methods**

| Name                 | Description                 |
| -------------------- | --------------------------- |
| selectedCells        | Get the selected cell/cells, returns a list of selected objects |
| clearSelectedCells   | Clears the cell selection   |
| setSelectedCells     | Sets new cell selection     |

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