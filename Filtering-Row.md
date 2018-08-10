# Filtering Row

## Filters data based on a specific criteria.

### User Stories

As an end user I want to filter the data (simple filter - contains).

As an end user I want to filter data on one or more data containers. 

As an end user I want to choose the filtering condition :


###  String
 * **Contains (default)**
 * Starts With
 * Ends With
 * Does Not Contain
 * Equals to
 * Does Not Equal to
 * Is empty
 * Is not empty
 * Is null
 * Is not null

###  Number
 * **Equals to (default)**
 * GreaterThan
 * LessThan
 * GreaterThanOrEqualTo
 * LessThanOrEqualTo
 * Between	
 * Does not equals to
 * Contains
 * Does Not Contain
 * Is empty
 * Is not empty
 * Is null
 * Is not null

### Bolean/ Object
 * **All (default)**
 * True
 * False
 * Is empty
 * Is not empty
 * Is null
 * Is not null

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

As a developer I want to constrain the user to filter only one or enable them to filter multiple data containers.

As a developer I want to have a default filtering condition set by corresponding types e.g. the first condition for number = Equals / string = Contains etc.

As a developer I want to be able to programmatically set filtering conditions that override the default ones.

As a developer I want to have preset option for the type of filters that I can apply on data (numeric, string, boolean)

As a developer I want to disable certain types of filters or make them inactive.

**Cross filtering behavior**: as a developer I want to be able to define the visual treatment of the filtered records i.e. either highlight the filtered set, or **not show the filtered out records (default)**

------------------------------------------------

_In terms of the grid:_
I want to apply filtering as a filtering row.

I want to apply filtering on the entire grid.

I want to apply filtering in an OperationUI toggle container.


As a developer I want to create custom filtering.