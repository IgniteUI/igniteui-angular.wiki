# Filtering Row

## Filters data based on a specific criteria.

### User Stories

As an user I want to search the data (simple filter - contains).

As an end user I want to filter data on one or more data containers. 

As an user I want to choose the filtering condition :


###  String
 * Starts With
 * Ends With
 * Contains (default)
 * Does Not Contain
 * Equals to
 * Does Not Equal to
 * Is empty
 * Is not empty
 * Is null
 * Is not null

###  Number
 * Contains
 * Does Not Contain
 * GreaterThan
 * LessThan
 * GreaterThanOrEqualTo
 * LessThanOrEqualTo
 * Between	
 * Equals to (default)
 * Does not equals to
 * Is empty
 * Is not empty
 * Is null
 * Is not null

### Bolean/ Object
 * Is empty
 * Is not empty
 * Is null
 * Is not null

### Date

 * Equals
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





As an user I want to have a default filtering condition set.

As an user I want to type in a criteria in an input.

As an user I want to apply my filter immediately, or on leave cell.

As an user I want to have my input autocompleted.

As an user I want to be able to quickly clear my filter./by menu in the dropdown or clear button in the input field/

As an user I want if I input a filter criteria that does not apply to the data container to get a notification.(if the user inputs a string but the data container consists only of numbers)

As an user I want the filter to persist after any other operations - paging, grouping, sorting etc.

As an end user I want to be notified if the filter has no results.



https://indigodesigned.com/share/run/qyx5xvdejr26#f=screen1




### Dev Stories

As I developer I want to enable the user to filter one or multiple data containers.

As I developer I want to be able to programatically set filtering conditions.

As a developer I want to have a default filtering condition set by corresponding types.

e.g. the first condition for number = Equals / string = Contains etc.

As a developer I want to be able to set filtering condition applied by default.

_How the filtering know the type of data that it is applied to, and what if there are multiple types of a data, like if you apply the filtering to an entire grid._

As I developer I want to have preset option of type of filters that I can apply to data (numeric, string, boolean)

As I developer I want to disable filters or make them inactive.

_In terms of the grid:_
I want to apply filtering as a filtering row.

I want to apply filtering on the entire grid.

I want to apply filtering in an OperationUI toggle container.


As I developer I want to create custom filtering.

From J:
We should add a mode where the grid items are actually filtered out, as well as highlighted … we added this in Windows Forms as an option based on customer feedback



 