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
**Zdravko Kolev - Phoenix**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Stefan Ivanov | Date: 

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

**End-user stories**
* Story 1: As an end-user, I want to know on which columns I can apply sorting so that I can distinguish them from the rest.
* Story 2: As an end-user, I want to know which columns are currently sorted/unsorted so that I can have a clear understanding of the current state of the grid.
* Story 3: As an end-user, I want to be able to distinguish whether ascending or descending order of the sorting is applied so that I have a clear understanding at a glance of the order in a particular column.
* Story 4: As an end-user, I want to know the sequence in which columns have been sorted, when sorting spans more than one column so that I can have a clear understanding of the current state of the grid.


## <a name='functionality'>3. Functionality</a>

3.1. End-User Experience

If the column width is enough to display both full label and sorting arrow on hover/active, then:
![](https://user-images.githubusercontent.com/13866657/42693560-3351dff4-86b8-11e8-9fb9-da68d8adb188.gif)
- on hover is displayed an up arrow (indicating that the column is sortable) at gray.600 and the column label changes to gray.900. If we have filtering row inactive, the sorting action is triggered on click on the whole column header cell. 

_Filtering row is inactive, sorting is idle._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/JkXTn44/Sorting-inactive-row-sorting-idle.png" alt="Sorting-inactive-row-sorting-idle" border="0"></a>

_Filtering row is inactive, sorting is on hover._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/mvW8nRX/Sorting-inactive-row-sorting-hover.png" alt="Sorting-inactive-row-sorting-hover" border="0"></a>

On inactive filter row, on hover, the up/down arrow is at gray.600 and label is at gray.900

_Filtering row is inactive, sorting is applied._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/tHsHmFh/Sorting-inactive-row-sorting-active.png" alt="Sorting-inactive-row-sorting-active" border="0"></a>

On inactive filter row, on applied sorting the up/down arrow is at secondary.500 and label is at gray.900




- If we have filtering row active, the sorting action is triggered on click only on the icon.

_Filtering row is active, sorting is idle._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Z6XS63X/Sorting-active-row-sorting-idle.png" alt="Sorting-active-row-sorting-idle" border="0"></a>

_Filtering row is active, sorting is on hover._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/pxkSsd1/Sorting-active-row-sorting-hover.png" alt="Sorting-active-row-sorting-hover" border="0"></a>

On active filter row, on hover the up/down arrow is at gray.600 and label is at gray.900

_Filtering row is active, sorting is applied._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/7Wv31JK/Sorting-active-row-sorting-active.png" alt="Sorting-active-row-sorting-active" border="0"></a>

On active filter row, on applied sorting the up/down arrow is at secondary.500 and label is at gray.900




If the width of the column is not enough to display the full column label and the sorting arrow, then:
![](https://user-images.githubusercontent.com/13866657/42697542-0e2992ba-86c4-11e8-8f96-992521d428f7.gif)
- when sorting can be performed but is not applied, **on hover state** is displayed the column label partially plus a sorting up arrow (indicating that sorting can be applied); column label is at gray.900, up arrow is at gray.600

If Excel Style Filtering is also enabled for a sortable column, triggering the sorting from the ESF dialog will cause the sorting icon to reflect that and the indicator to show the sequence number accordingly [prototype](https://cloud.indigo.design/share/wz318rh7u41u)

The display density does not affect the sorting indication, it respects the paddings defined otherwise in the header cell for the icons that appear.
![](https://i.ibb.co/0ZfFC36/Screenshot-2020-07-15-at-19-49-41.png)

In rare cases when a grid has many columns and sorting is applied on an arbitrary number of them, the indicator may need to be a two-digit number. Then, the background color of the numeral will result in part of the icon being cut off like below.
![](https://i.ibb.co/vZGFjP7/Screenshot-2020-07-15-at-19-49-38.png)

The following [handoff](https://i.ibb.co/MBPdy9p/Screenshot-2020-07-15-at-19-49-29.png) defines the relationship and styling characteristics of the sorting indicator with respect to the sort icon and the grid header cell.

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
|  |  |  |  |  |

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
|  |  |  |  |

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
|  |  |  |  |

## <a name='test-scenarios'>4. Test Scenarios</a>

## <a name='accessibility'>5. Accessibility</a>

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>

## <a name='references'>7. References</a>