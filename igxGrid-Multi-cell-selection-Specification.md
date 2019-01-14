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

## <a name='overview'>1. Overview</a>

igxGrid multi-cell selection feature enables range selection of cells in the grid. This feature will be useful for highlighting of cell data and copying data to the Clipboard.

### Objectives

The feature includes the following:

**Variety of multi-cell selection capabilities:**

1. `By mouse drag` - Click the left mouse button and drag over another cell, on releasing of the mouse a range will be created between the two cells. **Note:** Any other existing cell selection will be cleared.

2. `By Ctrl key press and Mouse drag` - Performing mouse drag action while `Ctrl key` is pressed, will create a new range selection. **Note:** Any other existing cell selection will be persisted.

3. `Instand multi-cell selection` by using `Shift key`. Select single cell and select another single cell by holding the `Shift key`. Cell range between the two cells will be selected. **Note:** If another `second` cell is selected while holding `Shift key` the cell selection range will be updated based on the `first` selected cell position.

4. `Keyboard multi-cell selection` by using the `Arrow keys` while holding `Shift key` **Note:** Multi-cell selection range will be created based on the focused cell.

**Copy From/To Microsoft Excel**

1. Select multi-cell range from the `igxGrid` and press `Ctrl + C`. Open `Excel file` and press `Ctrl + V` to paste the selected cells.
2. Select multi-cell range from the `Excel file` and press `Ctrl + C`, select `igxGrid` cell and press `Ctrl + V`. **Note:** If multiple cells are selected, different than the copied cells range, the Paste procedure will be successful as well.

## <a name='user-stories'>2. User Stories</a>

Developer:

- Should be able to set single or multiple cell selection type.
- Should be able to `add` range/single selection with the API.
- Should be able to `get` range/single selection with the API.
- Should be able to `clear` range/single selection with the API.
- Should be able to handle multi-selection change event.

End user:

- Should be able to select multipe cells with mouse, by dragging and by using keyboard.
- Should be able to deselect multiple cells with mouse, by dragging and by using keyboard.
- Should be able to see status of the selected cells like min, max, sum, count etc. in the summaries area.


### Acceptance criteria 

## <a name='functionality'>3. Functionality</a>

### 3.1. End User Experience

**To be updated with action images after the design meeting**

### 3.2. Developer experience 

The ability to enable multi-cell selection from the UI is by enabling multiCellSelection property.

<igx-grid #grid1 [data]="data" multiCellSelection="true">
    <igx-column *ngFor="let c of columns" [field]="c.field" [groupable]="true">
    </igx-column>
</igx-grid>

This peroperty will enable the multi-selection to all columns/rows of the grid.

Both `select` and `deselect` capabilities are controllable through the grid's API.

Add multi-cell selection(single and multi):

```typescript
this.grid.addSelection({
      rowStart: 4,
      rowEnd: 8,
      columnStart: "FirstName",
      columnEnd: "Age"
   });
```

Clear multi-cell selection:

```typescript
this.grid.clearSelection();
```

### 3.3. Globalization/Localization

> Describe any special localization requirements such as the number of localizable strings, regional formats

### 3.4. User Interface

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
| multiCellSelection | bool | Enable multi-cell selection | 

**Outputs**

**Methods**

## 4. ARIA Support

## <a name='testing'>5. Test Scenarios</a>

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