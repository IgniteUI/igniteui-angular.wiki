# Filtering per column Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [ARIA support](#aria-support)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)


### Objectives

Provide filtering per column and correspoding user interface.

## <a name='user-stories'>2. User Stories</a>


> **Elaborate more on the multi-facetted use cases**

As a citizen developer, I want:

 - to be able to provide filtering per column, so that the users can operate with the data in the grid. 
 - to be able to provide second condition to the column, so that the users can have complex filtering. 
 - to be able to provide a way to change logic operator between conditions, so that the users can have the exact results they need.

As an user, I want to:

- have a filtering UI, so that I can filter the data in the grid.
- access that UI from the header icon corresponding to the column I want to filter.
- have immediate filtering, so that I won't need to click once more to filter.
- have default conditions applied, so that I can filter faster.
- have conditions to choose from, so that I can make a more precise filtering depending on my needs.
- have the input on focus, if there is an input to а chosen condition, so that I can make an input right away.
- be able to quickly clear the input, using a clear icon in the input.
- have a one condition UI, so that I can filter depending on my needs.
- have a non selected exclusive AND / OR toggle options after the first condition that toggle a second condition.
- have the second condition removed/cleared if I deselect a selected toggle button.
- having Reset Button so that I can reset all conditions at once.
- have a Reset button inactive when there is no filter applied, since there is nothing to reset.
- to have an option to have a Close button so that I can close it without clicking outside the toggle.



### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1.
2.
3.
...

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**
![4](https://user-images.githubusercontent.com/23053821/40231148-9b72f63c-5aa2-11e8-9482-7e105df1210a.png)


3.1. End User Experience 

The component offers filtering by two conditions with or without values. As the user chooses to apply filters on the grid they have to choose the first condition, input custom value if needed. 

If they need a second condition to be applied the user chooses the condition on/and from a toggle button and the second condition group appears. Untoggling one of the condition buttons (AND / OR) deactivates and resets the second condition.

The filter is applied instantly. The entire filter can be reset or the dropdown closed.


3.2. Developer Experience 

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. User Interface

![1](https://user-images.githubusercontent.com/23053821/40230145-2f61e4ce-5a9f-11e8-838d-455a735c2e60.png)
![2](https://user-images.githubusercontent.com/23053821/40230144-2f20f4fa-5a9f-11e8-9d2a-fa3fe684c7c7.png)
![3](https://user-images.githubusercontent.com/23053821/40231143-984a110c-5aa2-11e8-926a-bcfedc6c7d87.png)
![4](https://user-images.githubusercontent.com/23053821/40231148-9b72f63c-5aa2-11e8-9482-7e105df1210a.png)
![5](https://user-images.githubusercontent.com/23053821/40230139-2ea7465a-5a9f-11e8-85f3-cca8357a4092.png)
![6](https://user-images.githubusercontent.com/23053821/40230138-2e87616e-5a9f-11e8-827b-cb5d2bf97dc1.png)

3.5. Navigation

3.6. API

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
### Automation
* One or more conditions can be applied to a single column:
  - number column; 
  - string column;
  - date column;
* Two conditions can be applied to two columns at once
* Clicking And or Or button shows second select and input for adding second condition
* After filling the first condition the grid is filtered, then after adding the second condition the grid is updated
* Clicking Reset button clears all conditions for column
* Unselecting And/Or:
  - hides second condition UI
  - removes the second filter expression
  - preserve the values in the second condition UI

### Manual
* Adding two conditions to a single column through API correctly updates the filter dialog
* Clearing filter through API clears UI too
* After edit/remove first or second condition the grid is updated

## <a name='aria-support'>5. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**
