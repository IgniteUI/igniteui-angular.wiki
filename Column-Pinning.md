# Column Pinning Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)


## Revision History
## <a name='overview'>1. Overview</a>
Pinned Column are visible all the time. Horizontal scrolling is applied to the rest of the columns.

| Version | User             | Date             | Notes                                     |
|--------:|------------------|------------------|-------------------------------------------|
| 0.1     | Stamen Stoychev  | March 6, 2018    | API draft                                 |
| 0.2     | Stamen Stoychev  | March 7, 2018    | API changes, developer experience notes   |
| 0.3     | Stanka Bozalieva | March 8, 2018    | Screenshots, stories updates              |
| 0.4     | Stamen Stoychev  | March 12, 2018   | Removing right pinning, stories fixes     |
| 0.5     | Stamen Stoychev  | October 25, 2019 | Removing pinning limitations              |
| 0.6     | Petko Bozhinov   | February 17, 2020| Adds information about IPinningConfig     |
| 0.7     | Deyan Kamburov   | February 19, 2020| Add right pinning and update spec         |
| 0.8     |Maya Kirova   | August 8, 2025| Add column pinning from both sides and update spec         |

### Objectives
Allow the developer the programmatically pin one or more columns to one of the sides(left or right) of the grid.

## <a name='user-stories'>2. User Stories</a>


Developer:

 - Story 1: As a developer, I want to programmatically pin/unpin a column, so that I can provide pinned columns for the user.
 - Story 2: As a developer, I want to have a sufficient API, so that I can provide a custom UI for the end-user.
 - Story 3: As a developer, I expect out of the box UI in the toolbar dropdown for column pinning to pin/unpin all columns at once.


End user:

 - Story 1: As an end user, I want to have one or more columns **pinned**, so that I can see them all the time.
 - Story 2: As an end user, I want to visually identify pinned columns, so that I can differentiate them from the rest of the grid.
 - Story 3: As an end user, I want to have the horizontal scroll next to the pinned columns area, so that I can scroll the corresponding area.
 - Story 4: As an end user, I want a browser scroll to be applied to the entire grid if the view-port is below the min width of the grid, so that I can see the pinned columns pinned.
 - Story 5: As an end user, I want a pager to be applied to the entire grid, so that I can see the pinned columns pinned.
 - Story 6: As an end-user, I want summaries for pinned columns to be styled as part of the pinned column, so that I can see them as such.
 - Story 7: As an end-user, I want summaries/column headers and all appropriate for pinned columns to be styled as part of the pinned column so that I can see them as such.
 - Story 8: As an end-user, I don't want to pin a column a part a multi-column group, so that I can see them as part of a group. I want to pin the entire group.
 - Story 9: As an end-user, I want to be able to filter pinned columns, so that I can interact with them as the rest of the columns.
- Story 10: As an end-user, I want to be able to see all the pinned columns within the grid view-port and at the same time see the horizontal scroll, so that I can horizontally scroll the rest of the unpinned columns.
- Story 11: As an end-user, I want to pin all columns but two, so I need a pin all button that would "check" all dropdown items and let me uncheck the two I want to leave unpinned.
- Story 12: As an end-user, I want to unpin all the currently pinned columns so that my grid content is fully scrollable.


_TO CONSIDER_
 - Story 13: As an end user, I want to be able to resizing/move/groupby/hide/exportable pinned columns, so that I can interact with them as the rest of the columns.? or we can lock them?



### Acceptance criteria 

1. Programmatically pin columns to the left. Adding more than one pinned columns positions them to the right of the already fixed column.
2. Have pinned Columns always on top while horizontal scrolling is applied.
3. Provide API for custom UI.
4. Set width of the total pinned columns (auto).

## <a name='functionality'>3. Functionality</a>


3.1. End User Experience

End users are able to pin and therefore leave columns always visible while scrolling the grid horizontally achieving greater usability of the control. All features that are available for unpinned columns are available for pinned columns as well.

End users should be able to see at unpinned columns as at least 20% of the entire grid width, so that they are able to see the horizontal scroll. But the pinning feature won't refuse to pin a column even if the unpinned area becomes too small or invisible.

The toolbar provides UI for pinning columns. The columns don't own specific UI to be pinned. Developers should supply their own UI for pinning and unpinning.

[Pin/Unpin All Prototype](https://www.sketch.com/s/cc2e4afa-04df-4ac4-bf6b-a37e4849c11d)

3.2. Developer Experience

Developers are able to programmatically pin or unpin columns as long as the API requirements are met and none of the [limitations](#assumptions-and-limitations) apply to the application scenario.

Pinning a column is as easy as:

```typescript
const col = this.grid.getColumnByName(name);
col.pin();
```

Developers can also subscribe to an event emitted before pinning completes to modify the order of the pinned columns. For example if column "Name" should always be pinned first:

```html
<igx-grid #grid [data]="localData" [autoGenerate]="true" (onColumnPinning)="columnPinning($event)"></igx-grid>
```

```typescript
public columnPinning(event) {
    if (event.column.field === "Name") {
        event.insertAtIndex = 0;
    }
}
```
Change the pinning configuration to pin columns to the end:
```html
<igx-grid [pinning]="pinningConfig">
</igx-grid>
```

```typescript
public pinningConfig: IPinningConfig = { columns: ColumnPinningPosition.End };
```
3.3. Globalization/Localization

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. User Interface

![screenshot-2018-3-7 the best fastest angular data grid in the world](https://user-images.githubusercontent.com/23053821/37152315-9c5ae2b0-22e1-11e8-80d5-4f4b237e91e4.png)

3.5. Navigation

Pinning columns modifies their order and in turn requires that navigation takes that into account. A new calculated property `visibleIndex` is introduced for the `IgxGridColumnComponent` that returns the index of the column in the context of the combined collection of pinned and unpinned ones. All navigation routines should use that to determine the next item to the left or right of the current one.

3.6. API

3.7. Initial pinning configuration

The initial pinning configuration uses the `IPinningConfig` interface. That interface allows the developer to choose a predefined pinning configuration, thanks to its properties, which are the following:

 - rows (either Top or Bottom)
 - columns (either Start or End)

 You can also specify the `pinningPosition` for each individual column, so that when pinned it goes either to the `Start` or `End` pin area. 
 This means that you can have columns pinned on both sides.
 
**Note**: The row pinning doesn't allow to apply pinning to the both opposite sides at a time i.e. no top and bottom row pinning are allowed simultaneously.


### Options

1. `IgxGridColumnComponent`

   | Name         | Description                                                                        | Type          | Default value | Valid values    |
   |--------------|------------------------------------------------------------------------------------|---------------|---------------|-----------------|
   | pinned       | Whether the column is pinned or not                                                | bool          | false         | true\|false     |
   | ~~pinnable~~ | ~~Specifies if the column can be pinned by the end-user from the UI~~              | ~~bool~~      | ~~false~~     | ~~true\|false~~ |
   | pinningPosition | Sets the pinning direction of the column. | ColumnPinningPosition | Start | Start/End |

**Note**: `pinnable` should be used to enable UI for the feature. Without UI it should be skipped. Columns will always be pinnable from the API but it may disallow pinning based on grid configuration or other criteria.

### Properties

1. `IgxGridComponent`

   | Name            | Description                                       | Type                        |
   |-----------------|---------------------------------------------------|-----------------------------|
   | pinnedColumns   | (Get) The collection of *visible* pinned columns. | `Array<IgxColumnComponent>` |
   | unpinnedColumns | (Get) The collection of unpinned columns.         | `Array<IgxColumnComponent>` |
   | pinnedWidth     | (Get) The total width of all pinned columns.      | number                      |
   | unpinnedWidth   | (Get) The total width of all unpinned columns.    | number                      |
   | pinning         | The pinning configuration specifying where to pin columns and rows | IPinningConfig |
   | pinnedStartColumns |  (Get) The collection of *visible* pinned column to the start(left). | `Array<IgxColumnComponent>` |
   | pinnedEndColumns |  (Get) The collection of *visible* pinned column to the end(right). | `Array<IgxColumnComponent>` |


2. `IgxGridRowComponent`

   | Name            | Description                                       | Type                        |
   |-----------------|---------------------------------------------------|-----------------------------|
   | pinnedColumns   | (Get) The collection of *visible* pinned columns. | `Array<IgxColumnComponent>` |
   | unpinnedColumns | (Get) The collection of unpinned columns.         | `Array<IgxColumnComponent>` |

3. `IgxGridColumnComponent`

   | Name         | Description                                                                                          | Type   |
   |--------------|------------------------------------------------------------------------------------------------------|--------|
   | visibleIndex | (Get) The visible index of the column including all pinned or unpinned columns before its position.  | number |

### Methods

1. `IgxGridComponent`

   | Name        | Description                | Return type                                     | Parameters           |
   |-------------|----------------------------|-------------------------------------------------|----------------------|
   | pinColumn   | Pin the specified column   | `bool` - whether the pin is successful or not   | columnName: `string`, index?: `number`,pinningPosition?: ColumnPinningPosition |
   | unpinColumn | Unpin the specified column | `bool` - whether the unpin is successful or not | columnName: `string`, index?: `number` |

2. `IgxGridColumnComponent`

   | Name  | Description       | Return type                                     | Parameters |
   |-------|-------------------|-------------------------------------------------|------------|
   | pin   | Pin this column   | `bool` - whether the pin is successful or not   |index - the index in the pin collection to pin at,pinningPosition - the position (Start or End) where the column will pin.|
   | unpin | Unpin this column | `bool` - whether the unpin is successful or not |            |

Pinning and unpinning will be unsuccessful if the columns is already in the desired state.

**Note** - `pin`|`unpin` use the `pinColumn`|`unpinColumn` `igxGridComponent` methods internally

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| onColumnPinning | Emitted when pinning is requested, before the execution completes. Users may edit the arguments.insertAtIndex property to change the position of the column in the pinned area. | | column: `IgxGridColumnComponent`, insertAtIndex: `number` |

## <a name='aria-support'>4. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
| Assumptions | Limitation Notes|
|--|--|
| Column Pinning is only available in grids with horizontal scrollbars | Pinning only makes sense when the grid can be scrolled horizontally |

## <a name='references'>6. References</a>
> **Specify all referenced external sources, incl. competitors’ links. Remove before publishing outside Infragistics**

## <a name='test-pan'>Test Plan Overview</a>

- Grid with different sizes and different column sizes (%, px, null)
- Grid Feature Integration Scenarios
    - Resizing
    - Moving
    - Grouping
    - Search
    - Summaries
    - Hiding
    - Filtering – Test with UI elements rendered in the header ( like Filter row).
    - Multi-column headers
    - Multi-row layout
    - Master-Detail
    - Selection (cell selection, row selection, multi-cell selection)
    - Keyboard navigation
