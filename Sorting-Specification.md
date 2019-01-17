# Sorting Specification

### Contents
1. [Revision history](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
4. [Functionality](#functionality)

    [4.1. End User Experience](#end-user-experience)

    [4.2. User Interface](#user-interface)

    [4.3. Navigation](#navigation)

    [4.4. API](#api)

5. [ARIA support](#aria-support)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [Test Scenarios](#test-scenarios)

## <a name='revision-history'>1. Revision history</a>

| Version   | User                | Date         | Notes         |
| --------: | ------------------- | ------------ | ------------- |
| 0.1       | Stefan Ivanov       | 28.11.18     | Created Spec  |
| 0.2       | Danail Marinov      | 16.01.19     | Updated Spec  |
| 0.3       | Danail Marinov      | 17.01.19     | Updated Spec  |


## <a name='overview'>2. Overview</a>

## <a name='user-stories'>3. User Stories</a>
**As a developer, I want to:**
* have a clear sorting indication displayed out of the box for columns on which sorting can be applied (up arrow on hover over the column name label)
* have ellipsis applied out of the box on the column name label when the column is too narrow and becomes sorted 

**As an end user, I want to:**
* know on which columns I can apply sorting 
* know which columns are currently sorted/unsorted
* whether ascending or descending sorting is applied

## <a name='functionality'>4. Functionality</a>

## <a name='end-user-experience'>4.1. End User Experience</a>
## <a name='user-interface'>4.2. User Interface</a>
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


## <a name='navigation'>4.3. Navigation</a>
## <a name='api'>4.4. API</a>

## <a name='aria-support'>5. ARIA support</a>

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>

## <a name='test-scenarios'>7. Test Scenarios</a>