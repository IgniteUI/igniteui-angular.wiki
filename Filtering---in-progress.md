# Filter

## Filters data based on a specific criteria.

### User Stories

As an user I want to search the data (simple filter - contains).

As an end user I want to filter data on one or more data containers. 

As an user I want to choose the filtering criteria I want to do:


* String
  * startsWith
  * endsWith
  * contains
  * doesNotContain
  * Is empty
  * Is not empty
  * CaseSensitive
  * Equals to
  * Does not equals to
  * Is null
  * Is not null

* Number
  * greaterThan
  * lessThan
  * greaterThanOrEqualTo
  * lessThanOrEqualTo
  * between
  * Is empty
  * Is not empty
  * Equals to
  * Does not equals to
  * Is null
  * Is not null

* Bolean/ Object
  * null
  * notNull
  * empty
  * notEmpty


As an user I want to type in a criteria in an input.

As an user I want to have a default filtering condition set.

As an user I want to choose the type of filtering.

As an user I want to apply my filter immediately or on a selection.

As an user I want to have my input autocompleted.

As an user I want to be able to quickly clear my filter.

As an user I want if I input a filter criteria that does not apply to the data container to get a notification.(if the user inputs a string but the data container consists only of numbers)

As an user I want the filter to persist after any other operations - paging, grouping, sorting etc.

As an end user I want to be notified if the filter has no results.

As an user I want to create a custom filter.


### Dev Stories

As I developer I want to enable the user to filter one or multiple data container.

As I developer I want to quickly apply the type of filtering based on the type of the data in the container.
e.g. If it’s numeric it should apply numeric type of filtering.

How our the filtering know the type of data that it is applied to, and what if there are multiple types of a data, like if you apply the filtering to an entire grid.

As I developer I want to have preset option of type of filters that I can apply to data (numeric, string, boolean)


As I developer I want to disable filters or make them inactive.

_In terms of the grid:_
I want to apply filtering as a filtering row.

I want to apply filtering on the entire grid.

I want to apply filtering in an OperationUI toggle container.


As I developer I want to create custom filtering.

From J:
We should add a mode where the grid items are actually filtered out, as well as highlighted … we added this in Windows Forms as an option based on customer feedback



 