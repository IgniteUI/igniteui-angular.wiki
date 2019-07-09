# Grid Paging Specification

### Contents

1. [Revision History](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
4. [Functionality](#functionality)
    1. [End User Experience](#end-user-experience)
    2. [Developer Experience](#developer-experience)
    3. [Globalization/Localization](#globalization)
    4. [User Interface](#user-interface)
    5. [Navigation](#navigation)
    6. [API](#api)
5. [ARIA support](#aria-support)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [Test Scenarios](#test-scenarios)
8. [References](#references)

## <a name='revision-history'>1. Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Danail Marinov  | July 3, 2019      | Initial draft           |


- [ ] Stefan Ivanov | Date:
- [ ] Simeon Simeonoff | Date:
- [ ] Konstantin Dinev | Date:


## <a name='overview'>2. Overview</a>
The Grid Paging Component is used to:
- inform the user on which Grid page he is currently on
- allow navigation to the previous/next and first/last pages of the Grid content
- to inform the user how many records are being displayed per page and to let him select number of records to be displayed per page


## <a name='user-stories'>3. User Stories</a>

As an end user:
- I want to see how many records are currently being displayed per page
- I want to be able to select the number of records displayed per page
- I want to see on which Grid page I am currently on
- I want to know what is the total number of pages according to the number of records displayed
- I want to be able to navigate to the first/last Grid page through the icon button 
- I want to be able to navigate to the next/previous Grid page through the icon button


As a developer:
- I want to be able to set the number of records shown per page
- I want to be able to set Grid Paging display density 
- I want to be able to enable/disable Pager buttons and Dropdown
- I want to be able to apply theme on the Paging according to the Grid theme


## <a name='Functionality'>4. Functionality</a>
**4.1 Overview:**
The Grid Paging component is attached to the Grid bottom and if the Grid includes Summary, then Paging row is placed after the Summaries. As an end user, I can change the number of records displayed per page through the dropdown that by default is positioned in the left end of the Paging row. Changing the number of records displayed per page may result in change of the total number of Grid pages. As an end user, I can move to the first/last or next/previous page through the icon buttons that are by default placed in the right end of the Paging row.


**4.2 Display density - Comfortable, Cozy and Compact**

Comfortable

<a href="https://ibb.co/Zg43gF8"><img src="https://i.ibb.co/6t92tTP/Comfortable.png" alt="Comfortable" border="0"></a>

Cozy

<a href="https://ibb.co/t8RyNL9"><img src="https://i.ibb.co/3BKt8Rn/Cosy.png" alt="Cosy" border="0"></a>


Compact

<a href="https://ibb.co/FY6HdK9"><img src="https://i.ibb.co/t2BL14S/Compact.png" alt="Compact" border="0"></a>


**4.3 Pagination with a Tree Grid **

When pagination is integrated with Tree Grid, the number of displayed items includes all rows regardless of the level they belong to. Because of that, if I, as an end user, collapse/expand some of the rows that have nested items, that would affect the total number of pages within the grid. Minimum number of pages is displayed when all top level rows are collapsed. Maximum number of pages is displayed when all available rows are expanded. 
<a href="https://ibb.co/Dw1RX5M"><img src="https://i.ibb.co/JrcsL5p/Tree-Grid.png" alt="Tree-Grid" border="0"></a>

**4.4 Pagination with a Hierarchical Grid **


### Acceptance criteria 

## <a name='aria-support'>5. ARIA Support</a>
