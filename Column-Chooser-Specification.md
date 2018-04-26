# Overview
igxColumnChooser provides the means to alter grid's layout by changing columns' visibility in runtime.
## Objectives
igxColumnChooser should be a component that can be associated with the igxGrid. It should be customizable and should support toggling columns' visibility via checkboxes.
# User Stories
## Developer
As a developer, I want: 
- to be able to programatically show and hide igxColumnChooser;
- to be able to control which columns are listed;
- to change the igxColumnChooser title;
- to allow/disallow users to search through the list of columns;
- to allow/disallow users to hide columns in run time.

## End user
As an end user, I want to:
- show and hide grid columns via UI;
- be able to search through the list of columns;
- know how many columns are hidden at any given moment.
- easily toggle the visibility of all columns.

# API
## Options
### Properties
- columnItems - a collection of ColumnChooserItems representing grid columns.
Type: ColumnChooserItem[]
- columns - the grid columns.
Type: QueryList<IgxColumnComponent>
- enableFilter - whether a filter input should be shown.
Type: boolean
- filterColumnsPrompt - the prompt to be displayed in the filter input.
Type: string
- title - should set the Column Chooser title. 
Type: string

### Methods
- hideAllColumns - should uncheck all checkboxes and change columns' visibility to hidden.
- showAllColumns - should check all checkboxes and change columns' visibility to visible.
## Events
- onColumnVisibilityChanged - it should be triggered when a column's visibility changes via the Column Chooser.
- onColumnChooserOpening - triggered before the Column Chooser is opened.
- onColumnChooserClosing - triggered before the Column Chooser is closed.

# Test Scenarios
## Automation
* Column chooser lists all columns of the associated grid in the same order
* Column chooser title property controls what title would be displayed ("Column Chooser" by default)
* Checkboxes' checked state reflects each column's visibility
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
* Columns list gets filtered while typing the in the filter input on every stroke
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
