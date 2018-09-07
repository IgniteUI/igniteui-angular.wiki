# Filtering Row
## Overview
The filtering row is UI that exposes an input and default filtering condition, for each column it has been enabled on, to the end user. The filtering row reads and modifies the collection of igxGrid filtering conditions, and reacts to changes in the filtering conditions. Each filter in the filtering row reacts when filtering condition/s has been set externally for its corresponding column. The filtering row enables exposes to the end user a subset of filtering operations that can be applied to the whole grid. The filtering row should replace the current column filter, but should not limit or reduce its functionality, and should enable us to take back the space taken by the filtering icon in each column header for other usage - e.g. Operations UI. The filtering row is not exclusive to a future full grid query UI (advanced filtering UI) and also such other UI should not be exclusive to the filtering row. 

### User Stories

As an end user I want to filter the data (simple filter - contains).

As an end user I want to filter data on one or more data containers. 

As an end user I want to choose the filtering condition.

As an end user I want to put multiple filtering conditions in a single column.

## Conditions
### Any
 * Is empty
 * Is not empty
 * Is null
 * Is not null

### String
 * **Contains (default)**
 * Starts With
 * Ends With
 * Does Not Contain
 * Equals to
 * Does Not Equal to

### Number
 * **Equals to (default)**
 * GreaterThan
 * LessThan
 * GreaterThanOrEqualTo
 * LessThanOrEqualTo
 * Between	
 * Does not equals to

### Bolean/ Object
 * **All (default)**
 * True
 * False

### Date

 * **Equals (default)**
 * Before
 * After
 * Between
 * Today
 * Yesterday
 * Tomorrow
 * This month
 * Last month
 * Next month
 * This year
 * Last year
 * Next year

As an end user I want to type in the term to the filtering operation in an input.

As an end user I want to apply my filter immediately.

As an end user I want to be able to quickly clear my filter (via a clear button in the input field ???via the dropdown???)

As an end user I want to be able to input only allowed characters for the filter term that apply to the data container (input is masked according to the data container)

As an end user I want the filter to persist after any other operations - paging, grouping, sorting etc.

As an end user I want to be notified if the filter has no results.



https://indigodesigned.com/share/run/qyx5xvdejr26#f=screen1




### Dev Stories

As a developer I want to constrain the user to filter only certain columns.

As a developer I want to have a default filtering condition set by corresponding types e.g. the first condition for number = Equals / string = Contains etc.

As a developer I want to be able to programmatically set filtering conditions that override the default ones.

As a developer I want to have preset option for the type of filters that I can apply on data (numeric, string, boolean)

------------------------------------------------

_In terms of the grid:_
I want to apply filtering as a filtering row.

I want to apply filtering on the entire grid.

As a developer I want to create custom filtering conditions.


### UX Solution 
**User journey**
The user journey starts from Idle state where no filter are applied on the filter row.

**Step 1**
<a href="https://ibb.co/inLCLK"><img src="https://preview.ibb.co/dmQe0K/idle.png" alt="idle" border="0"></a>
As an end user, before applying any filters on idle state, I can see on which columns filters can be applied. The columns on which filters can be applied include transparent chip labeled "No filters applied". The chip set can be cropped if the column width is too small. 


**Step 2**
(<a href="https://ibb.co/isYGxz"><img src="https://preview.ibb.co/dbCn4e/Focus_on_input.png" alt="Focus_on_input" border="0"></a>)
As an end user, I want to apply filter on Subject column. I can trigger the filter-row edit mode by clicking on the transparent chip with the mouse or by going to the cell that belongs to the filter row and is below the Subject header cell by using the keyboard and pressing ENTER. Triggering the filter row edit mode includes visual change to the Subject column header cell and the whole filter row. These two cells are visually consistent and unified. The filter row extends and overlaps all other cells along the filter row till reaching the both ends of the grid (that reflects even if horizontal scrolling is available). Meaningful animation (e.g. https://storage.googleapis.com/spec-host-backup/mio-design%2Fassets%2F1RJ1TKFFa6qwYLHOlmSvCvBguYlHGSUiM%2F01-tweening.mp4) with base point starts from the filter row cell on focus.
After activating the filter row edit mode, it is being placed an input on focus on the input value. The condition (Contains, Starts with etc.) is predefined with value CONTAINS, but if, as an end user, I want to change it, I can go back using mouse or SHIFT+TAB. The input brings also selector for the condition AND/OR which initially is set to INACTIVE mode. Before applying any changes, the RESET button at the right end of the filter row is set to DISABLED. CLOSE button in the right end of the filter row closes the EDIT mode of the filter row and DO NOT reset the filter row or remove the changes applied so far by the user.


**Step 3**
<a href="https://ibb.co/m5PgEe"><img src="https://preview.ibb.co/jYo8ue/Edit_prefix_condition.png" alt="Edit_prefix_condition" border="0"></a>
The prefix condition (Contains, Starts with etc.) is predefined with value CONTAINS, but if, as an end user, I want to change it, I can go back using mouse or SHIFT+TAB. 




Immediately after activating the filter row, it is placed an input on focus state (focus on input value). The initial prefix icon is set on STARTS WITH as a most preferred by the user option which can be edited by clicking on the prefix icon. The filter row cell that is on focus extends and overlaps  the other cells on the filter row till reaching the both ends of the grid (that reflects even if horizontal scrolling is performed). Meaningful animation with base point starts from the filter row cell on focus. The  input brings also selector for the condition which initially is set to INACTIVE mode.
If the user clicks somewhere on the grid out of the filter row on focus, the filter row goes to FILLED mode and the changes made by the user so far are being applied. The same happens if the user clicks on CLOSE button in the right corner.


### References

> [Per-column Filtering](https://github.com/IgniteUI/igniteui-angular/wiki/Filtering-per-column)