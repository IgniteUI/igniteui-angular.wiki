# Overview
igxColumnHiding component provides UI to alter grid's layout by changing columns' visibility in run-time via checkboxes.
## Declare ColumnHidingUI on your page
```html
<igx-column-chooser [columns]="grid1.columnList" [togglable]="false"></igx-column-chooser>
```
## Enable ColumnHidingUI in igxGrid
```html
<igx-grid [data]="data" [columnHiding]="true"></igx-grid>
```
# User Stories
## Developer
As a developer, I want: 
- to be able to programatically show and hide igxColumnChooser;
- to change the igxColumnChooser title;
- to allow/disallow users to search through the list of columns;
- to allow/disallow users to hide columns in run time;
- to be able to host the column chooser out of the grid.

## End user
As an end user, I want to:
- show and hide grid columns via UI;
- be able to search through the list of columns;
- know how many columns are hidden at any given moment.
- easily toggle the visibility of all columns.

# API
## Options
### Inputs
| Name | Type | Description |
| :--- |:--- | :--- |
|columnItems| igxColumnHidingItem[]| The collection of IgxColumnHidingItems representing grid columns.|
|columns| QueryList<IgxColumnComponent>| The collection of grid columns that will be manipulated.|
|columnDisplayOrder|ColumnDisplayOrder(enum); Default: SameAsGrid| Whether the columns should be sorted Alphabetically or displayed in the order they appear in the grid.|
|title| string| The title to display.|
|enableFilter| boolean| Whether a filter input should be shown.|
|filterColumnsPrompt| string| The prompt to be displayed in the filter input.|
|filterCriteria| string| The value to filter the columns list by.|
|togglable| boolean| Whether the Column Hiding UI should be displayed in a Toggle.|
|canHideAll| boolean| Returns whether the Hide All button will be enabled.|
|canShowAll| boolean| Returns whether the Show All button will be enabled.|

### Methods
| Name | Type | Arguments | Description |
| :--- |:--- | :--- | :--- |
|hideAllColumns|void|None| Checks all checkboxes and changes all columns' /whose allowHiding=true/ visibility to hidden.|
|showAllColumns|void|None| Unchecks all checkboxes and changes all columns' /whose allowHiding=true/ visibility to visible.|

## Outputs
| Name | Type | Description |
| :--- |:--- | :--- |
|onColumnVisibilityChanged| EventEmitter<IColumnVisibilityChangedEventArgs>| Triggered when a column's visibility changes via the Column Hiding UI.|

# Test Scenarios
## Automation
* Column chooser lists all columns of the associated grid in the same order
* Column chooser title property controls what title would be displayed ("Column Chooser" by default)
* The order of columns in Column Chooser is controlled by the columnDisplayOrder property
* Checkboxes' checked state reflects each column's visibility (checked if hidden)
* Columns' whose allowHiding is false are shown disabled
* Visibility of columns' whose allowHiding=false cannot be toggled via Column Chooser UI
* Changing columns' allowHiding value is reflected in Column Chooser UI
* Toggling a column checkbox state immediately shows/hides the column from the grid
* Hide All button hides all currently visible columns whose allowHiding is true
* Hide All button gets disabled when there's no column to be hidden:
  - after pressing the button itself; 
  - after unchecking all enabled checkboxes;
  - after setting allowHiding=false for all currently visible columns;
  - initially, when all columns are hidden or their allowHiding=false.
* Show All button shows all currently hidden columns whose allowHiding is true
* Show All button gets disabled when all columns that can be visible are already visible:
  - after pressing the button itself; 
  - after checking all enabled checkboxes;
  - after setting allowHiding=false for all currently hidden columns;
  - initially, when all columns are visible or their allowHiding=false.
* By default, Column Chooser displays a filter input with "Filter columns list … " text
* "Filter columns list … " prompt can be changed via filterColumnsPrompt property
* Columns list gets filtered while typing in the filter input on every stroke
* Clearing the filter textbox restores the initial columns list
* Show All & Hide All buttons operate over the filtered in columns only
* enableFilter property controls whether the filter input is shown
* onColumnVisibilityChanged event is fired with the proper arguments on toggling a column's checkbox
* onColumnVisibilityChanged event is fired for each visible column only on pressing Hide All button
* onColumnVisibilityChanged event is fired for each hidden column only on pressing Show All button
* Grid's onColumnVisibilityChanged event is fired for every change of a column's hidden property value
* Grid's enableColumnChooser property controls whether the Column Chooser button should be shown
* Grid's column chooser button shows the number of hidden columns
* By default, Column Chooser is displayed in a toggle
* Grid's showColumnChooser() method opens Column Chooser toggle when enableColumnChooser is true
* Grid's hideColumnChooser() method closes Column Chooser toggle when enableColumnChooser is true
* Column chooser can be positioned outside the grid
## Manual
* Column chooser loads in a timely manner with a big number of columns (~300)
* Hide All command is executed in a timely manner on a big number of columns (~300)
* Show All command is executed in a timely manner on a big number of columns (~300)
