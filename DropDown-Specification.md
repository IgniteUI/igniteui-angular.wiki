# Dropdown Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)


### Objectives
> Allows the user to make a single selection from a list. The list itself consists of dropdown items.
Тhe dropdown uses the [Toggle Box](https://github.com/IgniteUI/igniteui-angular/wiki/Toggle-Box) properties.

Тhe dropdown should display a scrollable list of items which may be visually grouped. Clicking or tapping an item should select the item and should close the drop down. 

The dropdown should appear above all other in-app UI elements.

## <a name='user-stories'>2. User Stories</a>


As a Developer I want to:

* be able to implement the dropdown to any kind of anchor.

* have the open the dropdown within the viewport.

* set max(min) width of the dropdown.

* set max  height, and if it is exeeded a vertical scroll schould appear.

* have verticall scroll if the dropwdown reaches a viewport edge.

* save the **last selected item**, or pre-select an item.


* be able to select from **different animations or disable** all animation for the dropdown opening, so that the interaction is meaningful.

* default **opening positions** (Top start, Top end, Bottom start, Bottom end, attempt to vertically align the currently selected anchor with the list item.)

* be able to customize the opening position by **anrchor margins** (Top, Bottom, Left, Right) in pixels.

* add a **separator** in the dropdown items so that I can organize them better.


As an End user I want to:

 * know the current **state** of the dropdown is active, disabled, readonly or in focus, so that I would I can interact with it.

* **select a value** (multiple ? combo) from a dropdown list, so that I can make a choice.

* have a default selection already made,(empty one, a custom one, or the first one in the list), so that I have an set example.

* have a **last selected item**, so that I won't need to pre-scroll to find it. 

* change the selected values indefinitely, so that I can change my choice.

* have or not animations on dropdown open, so that I have a meaningful interactions.

* have dropdown **opening positions** that are meaningful and dependent on my needs. 

* have **separators** in the dropdown list, so that I have the items organized depening on my needs.

* have **different templates** in the dropdown items, so that I have the items depening on my needs:

  * title
  * checkbox and title
  * title and right or left aligned icon (nested menus)


* have to access the dropdown using just keyboard.

* be able to choose values from the dropdown using **keyboard** and **loop selection**. 
e.g. Based on the alphabetical order of items a B keypress selects the first item that starts with a B.

On following B keypresses after reaching the last item that starts with a B, the selection loops back to the first

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1.
2.
3.
...

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End User Experience 

3.2. Developer Experience 

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. User Interface

> **Include a diagram linking the elements with the visual representation of the feature**

3.5. Navigation

Down Arrow: Focus next option

Up Arrow: Focus previous option

Enter or Space: Select focused item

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

## <a name='aria-support'>4. ARIA Support</a>

https://www.w3.org/TR/wai-aria-1.1/#aria-selected

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>6. References</a>

https://material-components-web.appspot.com/select.html
https://material.angular.io/components/select/overview
https://material.angular.io/components/menu/overview
https://material.io/guidelines/components/menus.html#menus-simple-menus
