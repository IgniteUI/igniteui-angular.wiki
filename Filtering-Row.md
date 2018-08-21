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
<a href="https://ibb.co/mXsPTK"><img src="https://image.ibb.co/hYfYNe/Screen_Shot_2018_08_21_at_11_32_10_AM.png" alt="Screen_Shot_2018_08_21_at_11_32_10_AM" border="0"></a>

### References

> [Per-column Filtering](https://github.com/IgniteUI/igniteui-angular/wiki/Filtering-per-column)