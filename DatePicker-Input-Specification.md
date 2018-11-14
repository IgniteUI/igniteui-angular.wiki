# Date Picker Input Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)


## <a name='overview'>1. Overview</a>
The `igx-date-picker` component should provide an option to enter a date through a text field. Currently, the control’s input field is read-only and when clicked, a modal dialog containing calendar appears.

If the input field is editable, the user can type date or select one from the calendar that appears below the input field.

## <a name='user-stories'>2. User Stories</a>
Developer:

 - As a developer, I want to specify whether the date picker is editable or read-only.

End user:

 - As an end user, I want to edit date in a text input.
 - As an end user, I want to select a date from calendar.
 - As an end user, I want to clear the entered text using clear button.

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**


## <a name='functionality'>3. Functionality</a>

3.1. End User Experience 

If the date picker is editable, when the user clicks on the input - he will be able to type date. He can select a date from calendar if he clicks on the calendar icon on the right. He can also delete the text input value using clear button.

3.2. Developer Experience 

The develop will be able to specify if the date picker is editable or readonly.

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. User Interface

> **Include a diagram linking the elements with the visual representation of the feature**

3.5. Keyboard Navigation

* `Alt + Down Arrow` - Open the drop-down calendar and focus the calendar
* `Alt + Up Arrow` - Close the drop-down and focus the input field
* `Esc` - Close the drop-down and focus the input field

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

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>6. References</a>
 - [Angular Material Datepicker](https://material.angular.io/components/datepicker/overview)

