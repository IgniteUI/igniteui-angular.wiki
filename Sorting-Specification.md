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



## <a name='overview'>2. Overview</a>

## <a name='user-stories'>3. User Stories</a>
![](https://user-images.githubusercontent.com/13866657/42693560-3351dff4-86b8-11e8-9fb9-da68d8adb188.gif)
**As a developer, I want to:**
* be able to display a clear sorting indication (down arrow on hover over the column name label) for columns on which sorting can be applied
* be able to apply changes on the column name label style when the column is being sorted 

**As an end user, I want to:**
* know on which columns I can apply sorting 
* know which columns are currently sorted/unsorted

## <a name='functionality'>4. Functionality</a>

## <a name='end-user-experience'>4.1. End User Experience</a>
## <a name='user-interface'>4.2. User Interface</a>
If the width of the column is not enough to display the full column label and the sorting arrow, then:
![](https://user-images.githubusercontent.com/13866657/42697542-0e2992ba-86c4-11e8-8f96-992521d428f7.gif)
* on idle state is displayed only the column label fully or partially (depending on the column and label width), without a sorting arrow
* on hover state is displayed the column label partially plus a sorting arrow

**Styling:**
*Sorting arrow appears on hover on applicable header cells at gray.600
*Change font color of a header cell on hover to gray.900
*Sorting arrow and column label color on active state are gray.900

## <a name='navigation'>4.3. Navigation</a>
## <a name='api'>4.4. API</a>

## <a name='aria-support'>5. ARIA support</a>

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>

## <a name='test-scenarios'>7. Test Scenarios</a>