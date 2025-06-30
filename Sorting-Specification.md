# Sorting Specification

### Contents
1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**Phoenix**

**Developer Name**

**Stefan Ivanov**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [x] Stefan Ivanov | Date: 24 Jul 2020

### Signed off by
- [ ] Radoslav Mirchev | Date: 
- [ ] Radoslav Karatoaivanov | Date: 

## Revision history

| Version   | User                | Date         | Notes         |
| --------: | ------------------- | ------------ | ------------- |
| 0.1       | Stefan Ivanov       | 28.11.18     | Created Spec  |
| 0.2       | Danail Marinov      | 16.01.19     | Updated Spec  |
| 0.3       | Danail Marinov      | 17.01.19     | Updated Spec  |
| 2         | Stefan Ivanov       | 15.07.20     | Adding sort order indication  |
| 2.1       | Hristo Anastasov    | 19.10.2021   | Adding `sortingOptions` input property |
| 2.2       | Hristo Anastasov    | 22.03.2022   | Decoupling sorting from grouping |


## <a name='overview'>1. Overview</a>

### Objectives
The sorting functionality of the grid allows the user to define the order of records in the grid by sorting a column in ascending/descending order via a sort icon in the grid header. It is also possible to sort the grid by more than one column, where a numeric indication on the icon is used to show the order in which columns have been sorted [prototype](https://cloud.indigo.design/share/8x0dhf358uwn)

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1.
2.
3.
...

## <a name='user-stories'>2. User Stories</a>

**Developer Stories**
* Story 1: As a developer, I want to be able to mark columns as sortable/not sortable, so that I have control over the columns that end-users may sort.
* Story 2: As a developer, I want to be able to sort columns in ascending/descending order programmatically so that I can define an initial state of the grid.
* Story 3: As a developer, I want to have ellipsis applied out of the box on the column name label when the column is too narrow and becomes sorted so that the sort icon is clearly visible.
* Story 4: As a developer, I want to be able to easily choose between single and multiple sorting modes by using an input property. If I  want to be able to further customise any options for sorting, i.e. choose between Three-state or Two-state sorting, I want to be able to use the same input property.
* ~Story 5: As a developer, I want to be able to set sorting and grouping expressions separately, without the one affecting the other. If grouping/sorting expressions are in a conflict, grouping expressions should take precedence. Example: Column 'OrderDate' is grouped and in the grouping expressions the sort direction is 'ASC'. Trying to programatically sort the 'OrderDate' column in direction 'DESC' will apply a descending sorting indicator, but the column will be actually sorted by 'ASC'.~
* Story 6: As a developer, I want to be able to disregard the sorting MODE option, by working directly with the API. Example: If sorting mode is single, I still want to be able to apply multiple sorting via API.

**End-user stories**
* Story 1: As an end-user, I want to know on which columns I can apply sorting so that I can distinguish them from the rest.
* Story 2: As an end-user, I want to know which columns are currently sorted/unsorted so that I can have a clear understanding of the current state of the grid.
* Story 3: As an end-user, I want to be able to distinguish whether ascending or descending order of the sorting is applied so that I have a clear understanding at a glance of the order in a particular column.
* Story 4: As an end-user, I want to know the sequence in which columns have been sorted, when sorting spans more than one column so that I can have a clear understanding of the current state of the grid. Edit: sorting sequence will not be displayed while in single sorting mode.
* Story 5: As an end user, I want to be able to group and sort columns separately, without having the one action affect the other. Examples:
    - Column A is grouped. I am no longer able to sort column A though the UI. Column A will be missing the sorting indicator in its header.
    - Column A is grouped. I sort Column B by UI. If sorting sequence is displayed, Column B is the 1st sorted column
    - Column A is grouped. Clearing the sorting expressions does not clear the grouping and Column A is still grouped.
    - Sorting mode is single. I still want to be able to group by multiple columns.



## <a name='functionality'>3. Functionality</a>

3.1. End-User Experience

Unfiltered headers display an up arrow (indicating that the column is sortable) at grays,600 and when filtering is applied the arrow is colorized with secondary,500 and its direction indicates the current sort order i.e. pointing up for ascending and down for descending sort order.

![](https://i.ibb.co/JkP3RQy/Screenshot-2020-07-16-at-14-38-59.png)

_Filtering row is inactive, sorting is idle._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/mvW8nRX/Sorting-inactive-row-sorting-hover.png" alt="Sorting-inactive-row-sorting-hover" border="0"></a>

On inactive filter row, the up/down arrow is at grayс,600

_Filtering row is inactive, sorting is applied._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/tHsHmFh/Sorting-inactive-row-sorting-active.png" alt="Sorting-inactive-row-sorting-active" border="0"></a>

On inactive filter row, on applied sorting the up/down arrow is at secondary,500

_Filtering row is active, sorting is idle._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/pxkSsd1/Sorting-active-row-sorting-hover.png" alt="Sorting-active-row-sorting-hover" border="0"></a>

On active filter row, the up/down arrow is at grayс,600

_Filtering row is active, sorting is applied._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/7Wv31JK/Sorting-active-row-sorting-active.png" alt="Sorting-active-row-sorting-active" border="0"></a>

On active filter row, on applied sorting the up/down arrow is at secondary,500

If the width of the column is not enough to display the full column label and the sorting arrow, then:
![](https://i.ibb.co/TTthKpg/Screenshot-2020-07-16-at-14-39-11.png)

If Excel Style Filtering is also enabled for a sortable column, triggering the sorting from the ESF dialog will cause the sorting icon to reflect that and the indicator to show the sequence number accordingly [prototype](https://cloud.indigo.design/share/wz318rh7u41u)

The display density does not affect the sorting indication, it respects the paddings defined otherwise in the header cell for the icons that appear.
![](https://i.ibb.co/0ZfFC36/Screenshot-2020-07-15-at-19-49-41.png)

In rare cases when a grid has many columns and sorting is applied on an arbitrary number of them, the indicator may need to be a two-digit number. Then, the background color of the numeral will result in part of the icon being cut off like below.
![](https://i.ibb.co/vZGFjP7/Screenshot-2020-07-15-at-19-49-38.png)

When sorting mode is Single, indicator will not be displayed.

The following [handoff](https://i.ibb.co/4PZwrtb/Screenshot-2020-07-22-at-16-02-14.png) defines the relationship and styling characteristics of the sorting indicator with respect to the sort icon and the grid header cell.

3.2. Developer Experience 

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. Keyboard Navigation

|Name|Description|
|----|-----------|
| Ctrl + Arrow up | sorts the column in ASC order (if already sorted in ASC order it unsorts the column) |
| Ctrl + Arrow down | sorts the column in DSC order (if already sorted in ASC order it unsorts the column) |

3.5. API

### Options

|Name|Description|Type|Default value|Valid values|
|--|--|--|--|--|
| sortingOptions | An object providing a `Mode` property to enable choosing between single or multiple column sorting. | ISortingOptions | Mode: Multi|  Mode: Single/Multi (will be enum) |

```html
<igx-grid [sortingOptions]="sortingOptions"....>
```

```typescript
export class AppComponent {
    public sortingOptions: ISortingOptions;
    this.sortingOptions = { Mode: SortingMode.Single }
}
```

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
|  |  |  |  |

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
|  |  |  |  |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1:
* scenario 2:

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

The Grid headers (elements with `role="columnheader"`) should also reflect sorted state using [`aria-sort`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-sort) with `ascending/descending` values where those are active respectively.
For multiple sorted columns, despite the current description of the ARIA attribute, per https://github.com/w3c/aria/issues/283#issuecomment-2922899029 we'll still reflect the sorted state on each sorted column as the direction going forward is to lift that limitation and plenty SRs seem to not enforce it too.

As to announcing multiple sort total state/order, that is currently not clearly specified - we might consider a live area or description either built-in or as an addon (extras) in the near future, but also definitely keep an eye on the issue above as it can affect our consideration.


> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**