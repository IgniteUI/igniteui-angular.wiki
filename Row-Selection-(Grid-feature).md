# Row Selection Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)

## Revision History

| Version | User             | Date           | Notes                                     |
|--------:|------------------|----------------|-------------------------------------------|
| 0.1     | Nikolay Alipiev  | March 22, 2018 | Initial Draft                             |
| 0.2     | Nikolay Alipiev  | March 27, 2018 | API Renaming                              |

## <a name='overview'>1. Overview</a>

### Objectives
The `igx-grid` should support selection of one or more rows.

The `igx-grid` should support selection of one or more rows, through a checkbox that is preceding all other columns in the row. Clicking the checkbox will select/deselect the row, and selection will not happen when clicking any other cell in the row. Checkbox column will be fixed, which will leave it visible, even a horizontal scrollbar is presented.

## <a name='user-stories'>2. User Stories</a>

#### As an end user, I want to
* to select/deselect grid rows, using a checkbox
* to select/deselect checkbox, using space key
* the checkbox column to be always the first column
* the checkbox column to be always visible
* to have checkbox in header that will select/deselect all visible rows
* preserver selection, even the selected rows are out of visual scope

### Developer Stories

#### As a developer, I want to
* get/set selected rows collection
* select/deselect all rows
* be notified, when selection has changed
* be able to cancel selection that is in progress

## <a name='functionality'>3. Functionality</a>

3.1. End User Experience

Users are able to select and deselect row, using a checkbox, that is pinned at the start of the row.

3.2. Developer Experience

Enabling the row selection behavior in the grid is as easy as:

```html
<igx-grid #grid [data]="localData" [rowSelectable]="true"></igx-grid>
```

Developers are able to programmatically select/deselect rows. The identification of the rows, happen according the the grid primaryKey.

Selection of rows is as easy as:

```typescript
this.grid.selectRows([row1,row3,row5]);
```

Developers can also subscribe to an event emitted before the row selection is copmleted:

```html
<igx-grid #grid [data]="localData" [rowSelectable]="true" (onRowSelection)="rowSelection($event)"></igx-grid>
```

```typescript
public rowSelection(event) {
    const grid = event.row.grid;
    grid.deselectAllRows();
    grid.selectRows([event.row]);
}
```

3.3. Keyboard Interaction

As far as the default way to select a row is using, the checkbox, then focusing the checkbox and using the Space, will toggle the selection.

3.4 API
### Properties

1. `IgxGridComponent`

   | Name            | Description                                       | Type                        |
   |-----------------|---------------------------------------------------|-----------------------------|
   | rowSelectable   | Enable row selection for the grid                 | boolean                     |

### Methods

1. `IgxGridComponent`

   | Name     | Description                | Return type                                       | Parameters           |
   |----------|----------------------------|---------------------------------------------------|----------------------|
   | selectedRows | Get current selection state    | `Array<IgxRowComponent>`- array with selected rows| |
   | selectRows   | Select specified rows      | `bool`- whether the select was successful or not | `Array<IgxRowComponent>`, clearCurrentSelection: `boolean`    |
   | deselectRows | Deselect specified rows    | `bool`- whether the deselect is successful or not| `Array<IgxRowComponent>` |
   | selectAllRows| Select all rows            | `bool`- whether the select is successful or not  |                          |
   | deselectAllRows| Select all rows          | `bool`- whether the deselect is successful or not|                          |

2. `IgxGridRowComponent`

   | Name    | Description       | Return type                                        | Parameters |
   |---------|-------------------|----------------------------------------------------|------------|
   | isSelected  |             | `bool` - whether the row is selected or not        |            |
   | select  | Select this row   | `bool` - whether the select is successful or not   |            |
   | deselect| Deselect this row | `bool` - whether the deselect is successful or not |            |

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| onRowSelection | Emitted when selection is changed, before the selection completes. | true | row: `IgxGridRowComponent`, selection: `Array<IgxRowComponent>`|

## <a name='aria-support'>4. ARIA Support</a>

Add aria attribute for the selected row.

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>

Following the Material Design Guidelines the following setting where omitted, to allow easy configuration of the feature.
All the below can be achieved, using the row selection API.

* the only mode of selection will be multiple
* the only way to select row, will be through the checkbox.
* checkbox will be always rendered (along with the header one)

## <a name='references'>6. References</a>