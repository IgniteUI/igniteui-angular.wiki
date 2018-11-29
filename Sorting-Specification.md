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
**As a developer, I want to:**
* be able to display a clear sorting indication (down arrow on hover over the column name label) for columns on which sorting can be applied
* be able to apply changes on the column name label style when the column is being sorted 

**As an end user, I want to:**
* know on which columns I can apply sorting 
* know which columns are currently sorted/unsorted

## <a name='functionality'>4. Functionality</a>

## <a name='end-user-experience'>4.1. End User Experience</a>
## <a name='user-interface'>4.2. User Interface</a>
If the column width is enough to display both full label and sorting arrow on hover/active, then:
![](https://user-images.githubusercontent.com/13866657/42693560-3351dff4-86b8-11e8-9fb9-da68d8adb188.gif)
- on hover is displayed a down arrow (indicating that sorting can be performed) at gray.600 and the column label changes to gray.900
- on active both up/down arrow and label are displayed at gray.900

If the width of the column is not enough to display the full column label and the sorting arrow, then:
![](https://user-images.githubusercontent.com/13866657/42697542-0e2992ba-86c4-11e8-8f96-992521d428f7.gif)
- when sorting can be performed but is not applied, **on hover state** is displayed the column label partially plus a sorting down arrow (indicating that sorting can be applied); column label is at gray.900, down arrow is at gray.600

- when sorting is being applied - **on active state** the column label is maximum displayed, without a sorting arrow (even sorted), but the column label is changed to gray.900; **on hover** is displayed the column label partially plus a sorting up/down arrow (down or up arrow depends on the last performed sorting), both at gray.900

**Styling:**
*Sorting arrow appears on hover on applicable header cells (but still not sorted) at gray.600
*Sorting arrow and column label color on active state (sorting is being applied) at gray.900

_Hover_
![](<a href="https://ibb.co/f8dZptG"><img src="https://i.ibb.co/f8dZptG/Screen-Shot-2018-11-29-at-11-43-31-AM.png" alt="Screen-Shot-2018-11-29-at-11-43-31-AM" border="0"></a>)

_Active_
![](<a href="https://ibb.co/QMfMpMD"><img src="https://i.ibb.co/QMfMpMD/Screen-Shot-2018-11-29-at-11-42-56-AM.png" alt="Screen-Shot-2018-11-29-at-11-42-56-AM" border="0"></a>)

## <a name='navigation'>4.3. Navigation</a>
## <a name='api'>4.4. API</a>

## <a name='aria-support'>5. ARIA support</a>

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>

## <a name='test-scenarios'>7. Test Scenarios</a>