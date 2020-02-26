# Column Selection Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)

## Revision History

| Version | User           | Date              | Notes                                     |
|--------:|----------------|-------------------|-------------------------------------------|
| 0.1     | Stefan Ivanov  | February 11, 2020 | Initial Draft                             |
| 0.2     | Stefan Ivanov  | February 18, 2020 | Adding samples and finalizing behavior    |

## <a name='overview'>1. Overview</a>

### Objectives
The `igx-grid` should support the selection of one or more columns.

The `igx-grid` should support the selection of one or more columns, through an API that would provide a way for developers to determine how to allow column selection to be performed. It will also be included in the Excel Style Filtering dialog within the context of other column-related operations.

## <a name='user-stories'>2. User Stories</a>

#### As an end-user, I want to
* to select/deselect grid columns
* to have a clear visual indication of the selected columns
* my selection to be preserved, even the selected rows are scrolled out of sight
* be able to select a range of columns by clicking on one end of the range and then SHIFT-clicking to specify the other end of the range
* to select/deselect a particular column via its Excel Style Filter dialog
![Excel Style Filter with Column Selection](https://i.ibb.co/ckSFJ4W/ESF.png)

### Developer Stories

#### As a developer, I want to
* get/set selected columns using their identifiers
* select/deselect single column via the API
* select/deselect all columns via the API
* be notified, when the selection has changed
* determine which columns can be selected e.g. I may only let users select visible columns
* persist which columns are selected and save/load the column selection state

## <a name='functionality'>3. Functionality</a>

3.1. End-User Experience

Initially, users see an ordinary grid in the normal state even though some columns are selectable.
![Initial state](https://i.ibb.co/8YP5r6z/Feature-default-behavior-1.png)

Upon hovering on a selectable column, its background is changed to reflect that it is possible to interact with the header to select the column, similar to MS Excel. This cannot be experienced on touch devices.
![Hover on a selectable header](https://i.ibb.co/gVWV70b/Feature-default-behavior-2.png)

Upon clicking on the header the column gets selected and both header and column cell backgrounds get updated accordingly.
![Select a column](https://i.ibb.co/yWQdV5V/Feature-default-behavior-3.png)

If the user was to hover on a header for a column that is not defined as selectable, its background would not change.
![Hover on a not-selectable header](https://i.ibb.co/YRgf2vC/Feature-default-behavior-1.png)

Below are two more states reflecting hovering and selecting a second column in a similar fashion as above.
![Hover on another selectable header](https://i.ibb.co/6NDPfb1/Feature-default-behavior-4.png)
![Select a second column](https://i.ibb.co/HFBL7vS/Feature-default-behavior-5.png)

3.2. Integration with other features

If the row filter is enabled and the user has activated its UI to filter the records of a given column, then column selection should be blocked until the user exits row filter mode.
![Hover on another header when the row filter UI is activated](https://i.ibb.co/5L99VqH/Row-Filter.png)

Here is how selecting a set of columns arranged in a multi-column header organization would look like:
![Column selection and multi-column headers](https://i.ibb.co/8sh9V7F/Multi-Column-Headers.png)

Here is how selecting a column that is part of a multi-row layout would look like:
![Column selection and multi-row layouts](https://i.ibb.co/PCzxbGt/Multi-Row-Layouts.png)

Column resizing and moving are not affected by whether a column is selected or not.
![Column moving of a selected column](https://i.ibb.co/g99wKhg/Column-Moving.png)


3.3. Developer Experience

Enabling the column selection behavior in the grid is as easy as:



3.4. Other igxGrid features integration
   - Filtering
   - Hiding
   - Pinning

Column selection should preserve selection, during data operations, like the ones above. If a selected column is hidden or pinned this should not affect its selected state. Also, column selection should be integrated with the Excel Style Filtering within the template for column operations.

3.5. Keyboard Interaction


3.6 API
### Properties

1. `IgxGridComponent`

   | Name            | Description                                       | Type                        |
   |-----------------|---------------------------------------------------|-----------------------------|
   | rowSelectable   | Enable row selection for the grid                 | boolean                     |

### Methods

1. `IgxGridComponent`

   | Name     | Description                | Return type                                       | Parameters           |
   |----------|----------------------------|---------------------------------------------------|----------------------|
   | selectedRows | Get current selection state    | `Array<any>`- array with selected rows' ID (primaryKey or rowData)| |
   | selectRows   | Select specified rows by ID      | `bool`- whether the select was successful or not | `Array<any>`, clearCurrentSelection: `boolean`    |
   | deselectRows | Deselect specified rows    | `bool`- whether the deselect is successful or not| `Array<any>` |
   | selectAllRows| Select all rows            | `bool`- whether the select is successful or not  |                          |
   | deselectAllRows| Select all rows          | `bool`- whether the deselect is successful or not|                        |

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| onRowSelectionChange | Emitted when selection is changing, before the selection completes. | true | { oldSelection: `Array<any>`, newSelection: `Array<any>`, row?: IgxRowDirective, event: Event }|

*Note:* igx-grid selection API methods will trigger this event

*Note:* cell selection will trigger onSelection and not onRowSelectionChange

3.6 Samples

1. Create a sample with a header template with a check icon that upon clicking toggles the selection state of the column
![Header Template for Column Selection](https://i.ibb.co/B3164M0/Application-Sample-Templated-Header.png)
![Header Template with One Selected Column](https://i.ibb.co/h1GFZq7/Application-Sample-Templated-Header-3.png)

2. Create a sample with a toolbar with dropdown for selected columns, similar to how hidden columns are displayed via a drop-down in the samples
![Toolbar with Column Selection Dropdown](https://i.ibb.co/47LN8kj/Application-Sample-Toolbar-Dropdown.png)

## <a name='aria-support'>4. ARIA Support</a>
The following components gets the corresponding aria attributes
*  row - aria-selected
*  header checkbox - aria-checked, aria-label="(De)Select all"/"(De)Select all filtered"
*  row checkbox - aria-checked, aria-label="(De)Select row with key ${primaryKey}"/"(De)Select row"; when primary key is omitted, then it's not possible to describe row as a string

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>

Following the Material Design Guidelines the following setting where omitted, to allow easy configuration of the feature.
All the below can be achieved, using the row selection API.

* the only mode of selection will be multiple
 - single selection will be achieved using the onSelection event and its arguments that are holding not only the cell but also the row data.
* the only way to select a row, will be through the checkbox.
* checkbox will be always rendered (along with the header one)

## <a name='references'>6. References</a>
[igxGrid Column Selection Issue](https://github.com/IgniteUI/igniteui-angular/issues/6578)