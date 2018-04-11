# Overview
igxColumnChooser provides the means to alter grid's layout by changing columns' visibility in runtime.
## Objectives
igxColumnChooser should be a component that can be associated with the igxGrid. It should be customizable and should support toggling columns' visibility via checkboxes and/or drag and drop.
# User Stories
## Developer
As a developer, I want: 
- to be able to programatically show and hide igxColumnChooser;
- to be able to control which columns are listed;
- to change the igxColumnChooser title;
- to allow/disallow users to search through the list of columns;
- to control the way columns are hidden (via drag & drop or checkboxes);
- to allow/disallow users to hide columns in run time.

## End user
As an end user, I want to:
- show and hide grid columns via UI;
- be able to search through the list of columns;
- know how many columns are hidden at any given moment.

# API
## Options
### Properties
- columns - a collection of ColumnChooserItems representing grid columns.
Type: ColumnChooserItem[]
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
- onColumnChooserOpening - it should be triggered before the Column Chooser is opened.