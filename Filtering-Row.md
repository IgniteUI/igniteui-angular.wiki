# Filtering Row
## Overview
The filtering row is UI that exposes an input and default filtering condition, for each column it has been enabled on, to the end user. The filtering row reads and modifies the collection of igxGrid filtering conditions, and reacts to changes in the filtering conditions. Each filter in the filtering row reacts when filtering condition/s has been set externally for its corresponding column. The filtering row exposes to the end user a subset of filtering operations that can be applied to the whole grid. The filtering row should replace the current column filter, but should not limit or reduce its functionality, and should enable us to take back the space taken by the filtering icon in each column header for other usage - e.g. Operations UI. The filtering row is not exclusive to a feature-rich grid query UI (advanced filtering UI) and also such other UI should not be exclusive to the filtering row. 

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

As an end user I want to be able to quickly clear my filter (via a clear button in the input field)

As an end user I want to be able to input only allowed characters for the filter term that apply to the data container (input is masked according to the data container)

As an end user I want the filter to persist after any other operations - paging, grouping, sorting etc.

As an end user I want to be notified if the filter has no results.

### Dev Stories

As a developer I want to constrain the user to filter only certain columns.

As a developer I want to have a default filtering condition set by corresponding types e.g. the first condition for number = Equals / string = Contains etc.

As a developer I want to be able to programmatically set filtering conditions that override the default ones.

As a developer I want to have preset option for the type of filters that I can apply on data (numeric, string, boolean)

As a developer I expect that if I specify a complex filtering expression through the API or the end-user creates one through advanced filtering mechanisms e.g. (A and B) or (C and D) the filter row is hidden as it can neither define nor visualize such complex filtering expressions. 

------------------------------------------------

_In terms of the grid:_
I want to apply filtering as a filtering row.

I want to apply filtering on the entire grid.

As a developer I want to create custom filtering conditions.


### UX Solution - **PENDING, NEED FNAL REVIEW!**
**User journey**
The user journey starts from Idle state where no filter are applied on the filter row.



1. **Idle state (no filters applied)**

<a href="https://ibb.co/hHdwc9"><img src="https://preview.ibb.co/bEzf4p/Idle.png" alt="Idle" border="0"></a>
As an end user, before applying any filters on idle state, I can see on which columns filters can be applied. The columns on which filters can be applied include transparent chip labeled "No filters applied". The chip set can be cropped if the column width is too small. 



2. **Input value edit**

<a href="https://ibb.co/c7D7jp"><img src="https://preview.ibb.co/fTq9x9/Focus_on_input.png" alt="Focus_on_input" border="0"></a>
As an end user, I want to apply filter on Subject column. I can trigger the filter-row edit mode by clicking on the transparent chip with the mouse or by going to the cell that belongs to the filter row and is below the Subject header cell by using the keyboard and pressing ENTER. Triggering the filter row edit mode includes visual change to the Subject column header cell and the whole filter row. These two cells are visually consistent and unified. The filter row extends and overlaps all other cells along the filter row till reaching the both ends of the grid (that reflects even if horizontal scrolling is available). Meaningful animation (e.g. https://storage.googleapis.com/spec-host-backup/mio-design%2Fassets%2F1RJ1TKFFa6qwYLHOlmSvCvBguYlHGSUiM%2F01-tweening.mp4) with base point starts from the filter row cell on focus.
After activating the filter row edit mode, it is being placed an input on focus on the input value. The condition (Contains, Starts with etc.) is predefined with value CONTAINS, but if, as an end user, I want to change it, I can go back using mouse or SHIFT+TAB. The input brings also selector for the condition AND/OR which initially is set to INACTIVE mode. Before applying any changes, the RESET button at the right end of the filter row is set to DISABLED. CLOSE button in the right end of the filter row closes the EDIT mode of the filter row and DO NOT reset the filter row or remove the changes applied so far by the user. If as an end user, I click somewhere out of the filter row or move the focus on a cell out of the filter row by the keyboard arrows, the changes made so far on the filter row are being applied. The same applies also if I click on CLOSE button.



3. **Edit of the input prefix condition**

<a href="https://ibb.co/ibvL4p"><img src="https://preview.ibb.co/eO1Gc9/Edit_prefix_condition.png" alt="Edit_prefix_condition" border="0"></a>
The prefix condition (Contains, Starts with etc.) is predefined with value CONTAINS, but if, as an end user, I want to change it, I can go back using mouse or SHIFT+TAB. After change of the prefix condition, the previous typed input value DOES NOT change.



4. **Condition selector edit**

<a href="https://ibb.co/eY37jp"><img src="https://preview.ibb.co/n1ayqU/Focus_on_AND_and_OR_selector.png" alt="Focus_on_AND_and_OR_selector" border="0"></a>
After editing the input value, if as an end user, I press TAB, the focus is moved to the first option AND of the condition selector AND/OR. Choice between AND/OR is confirmed by pressing ENTER. If as an end user, I confirm my choice with ENTER, another input component + AND/OR selector appears (Check 5. **Adding more filters**). This is because if I select AND or OR it means that I have intention to add more filters. Otherwise, I have to close the EDIT mode of the filter row which would state that I want to apply only one filter.
If as an end user, I press tab (after finishing editing of the input value) three times instead of confirming my choice between AND or OR condition, the focus is moved to RESET button. That is performed if I, as an end user, DO NOT want to add more filters.



5. **Adding more filters**

<a href="https://ibb.co/hvcGep"><img src="https://preview.ibb.co/fztpzp/Adding_more_filters.png" alt="Adding_more_filters" border="0"></a><br /><a target='_blank' href='https://deleteacc.com/hulu'>delete hulu account</a><br />
If I want to add more filters, as an end user I have to select between AND and OR condition and to confirm my selection by pressing ENTER. After confirmation, the AND/OR selector goes to selected state indicating my selection and another input and AND/OR selector appear. The focus is on the input value. The user story from now on is the same like in step 2. **Input value edit** If I, as an end user, want to remove one from several filters, I can just remove the input value typed. Then after removing the focus from that input, it disappears as well as the AND/OR condition placed after it. 



6. **Finish adding filters**

<a href="https://ibb.co/hN204p"><img src="https://preview.ibb.co/cyxYPp/Finished_editing_filter_row.png" alt="Finished_editing_filter_row" border="0"></a>
If I, as an end user, DO NOT want to add more filters and want to close filter row EDIT mode, I have to press CLOSE or navigate to that button by using keyboard and pressing ENTER. Then the filter row goes to FILLED state, the input turns to chip that indicates:
- the prefix condition (Contains, Ends with etc.)
- the input value (e.g. M)
- the chip includes also EDIT action icon



7. **Reset filter row**

<a href="https://ibb.co/ifY7jp"><img src="https://preview.ibb.co/cPCdqU/Reset_filter.png" alt="Reset_filter" border="0"></a>
If I, as an end user, want to reset all changes made so far on the filter row, I have to navigate to RESET button using the keyboard or mouse. Then, the filter row removes all changes made so far and goes back to its initial state. 



8. **Applying filters on another column**

<a href="https://ibb.co/k8whH9"><img src="https://preview.ibb.co/nfWGc9/Applying_filters_on_another_column.png" alt="Applying_filters_on_another_column" border="0"></a>
If I, as an end user, want to apply filter(s) to another column, first I have to CLOSE the edit mode of the filter row for the current column. Then,  I have to select or navigate using keyboard to the chip for the column that I want to edit. The user journey from now on is the same like from step 2. **Input value edit** As an end user, I can close the EDIT mode of the filter row also by clicking somewhere on the grid out of the filter row.



9. **Filter row on FILLED mode**

<a href="https://ibb.co/jH09x9"><img src="https://preview.ibb.co/mxKf4p/Filter_row_in_filled_mode.png" alt="Filter_row_in_filled_mode" border="0"></a>

After applying filters on different columns, we have two possible scenarios shown on the columns named Subject and Assign to. On the first scenario, we can see multiple filters and AND/OR conditions applied. Then, only the selected condition (AND or OR) is displayed. An action icon VIEW MORE indicates if there are more filters that have to be visualized but there is not enough space. Clicking on the VIEW MORE icon turns the cell into filter row in EDIT MODE. The VIEW MORE icon indicates that there more filters applied but they are not visible because of the lack of space. There is icon for deleting selected chip from VIEW mode. After adding more than one filter and going to FILLED (closing the EDIT mode of the filter row) mode keeps the focus on last edited filter. Chips in FILLED MODE and inputs in EDIT MODE are always left aligned. If there is applied filter in very narrow column, it is displayed like it is shown on column named Status (cropped).



### References

> [Per-column Filtering](https://github.com/IgniteUI/igniteui-angular/wiki/Filtering-per-column)