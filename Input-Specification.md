# {Feature name} Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)


### Objectives
Provide means for the citizen developers to implement a simple common case, yet customisable input fields with minimal efforts. 


## <a name='user-stories'>2. User Stories</a>


Developer:

* As a citizen developer, I want to add text-type input, so that the user can enter information in the app.
* As a citizen developer, I want to add a text input, so that the user can enter information in the app.
* As a citizen developer, I want to add an e-mail input, so that the user would enter e-mail address.
* As a citizen developer, I want to add a password input, so that the user can enter his/her password in a masked. 
* As a citizen developer, I want to add a search, so that the user would search a list. 
* As a citizen developer, I want to add a URL, so that the user would enter url. 
* As a citizen developer, I want to add a number counter, so that the user would set a number using up and down arrows. 
* As a citizen developer, I want to add a disabled input, so that the user would know that this is not an active field yet. 
-------
* As a citizen developer, I want to add a placeholder, so that the user has an example of the input needed. 
* As a citizen developer, I want to add a label (floating, animated, fixed), so that the user would know what to enter. 
* As a citizen developer, I want to add a required* input, so that the user wouldn’t miss those fields. 
* As a citizen developer, I want to add a hint text, so that the user would have more details and updates (hints/errors) about this field. 
* As a citizen developer, I want to add a reset, so that the user would go back to the initial values or clear the input. (search) 
* As a citizen developer, I want to add (in-line) autocomplete, so that the user would search faster. (search) 
* As a citizen developer, I want to add a prefix-/-infix-/-suffix, so that I can make a compound input. 
* As a citizen developer, I want to add a character counter, so that I can track the number of characters. 
* As a citizen developer, I want to have states applied the input’s divider, label, placeholder, hint text, so that I the user would know if the input is valid or not. 
* As a citizen developer, I want to let the user submit the input, so that I can process the data. 
* As a citizen developer, I want to be able to add more properties the input in terms of: max-min (length) values, read-only, add patterns so that I can adjust it to my needs. 

End user:

 - Story 1: As an end user, I want…, so that I can…

### Acceptance criteria 

1. Have input that is focusable.
2. Have input that provides a way to type characters.
3. Handle events like blur and focus.
...

## <a name='functionality'>3. Functionality</a>

An input is a text field where users enter specific information of different types. The inputs can be validated. Hints, placeholders, and visual states can be updated accordingly upon string input/interaction and data can be submitted. 

 Always include visual mock-up**


3.1. End User Experience 

3.2. Developer Experience 

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. User Interface

> **Include a diagram linking the elements with the visual representation of the feature**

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

## <a name='aria-support'>4. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>6. References</a>

https://material.angular.io/components/input/overview
