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
The sorting functionality of the grid allows the user to define the order of records in the grid by sorting a column in ascending/descending order by clicking an icon in the grid header. It is also possible to sort the grid by more than one column when a numeric indication on the icon is used to show the order in which columns have been sorted [prototype](https://cloud.indigo.design/share/8x0dhf358uwn)

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1.
2.
3.
...

## <a name='user-stories'>2. User Stories</a>

**Developer Stories**
* Story 1: As a developer, I want to have a clear sorting indication displayed out of the box so that the columns on which sorting is/can be applied are obvious.
* Story 2: As a developer, I want to have ellipsis applied out of the box on the column name label when the column is too narrow and becomes sorted so that the sort icon is clearly visible.

**End-user stories**
* Story 1: As an end-user, I want to know on which columns I can apply sorting so that I can distinguish them from the rest.
* Story 2: As an end-user, I want to be able to distinguish whether ascending or descending order of the sorting is applied so that I have a clear understanding of the order defined by a particular column.
* Story 3: As an end-user, I want to know which columns are currently sorted/unsorted so that I can have a clear understanding of the current state of the grid.
* Story 4: As an end-user, I want to know the order in which columns are sorted so that I can have a clear understanding of the current state of the grid.


## <a name='functionality'>3. Functionality</a>

## <a name='end-user-experience'>3.1. End User Experience</a>
## <a name='user-interface'>3.2. User Interface</a>
If the column width is enough to display both full label and sorting arrow on hover/active, then:
![](https://user-images.githubusercontent.com/13866657/42693560-3351dff4-86b8-11e8-9fb9-da68d8adb188.gif)
- on hover is displayed an up arrow (indicating that the column is sortable) at gray.600 and the column label changes to gray.900. If we have filtering row inactive, the sorting action is triggered on click on the whole column header cell. 

_Filtering row is inactive, sorting is idle._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/JkXTn44/Sorting-inactive-row-sorting-idle.png" alt="Sorting-inactive-row-sorting-idle" border="0"></a>

_Filtering row is inactive, sorting is on hover._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/mvW8nRX/Sorting-inactive-row-sorting-hover.png" alt="Sorting-inactive-row-sorting-hover" border="0"></a>

On inactive filter row, on hover the up/down arrow is at gray.600 and label is at gray.900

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


## <a name='navigation'>3.3. Navigation</a>
## <a name='api'>3.4. API</a>

## <a name='test-scenarios'>4. Test Scenarios</a>

## <a name='accessibility'>5. Accessibility</a>

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>

## <a name='references'>7. References</a>