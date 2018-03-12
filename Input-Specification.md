# Input Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)


### Objectives
Provides implementation of a simple common case, yet customisable input fields. 


## <a name='user-stories'>2. User Stories</a>


Developer:

* As a citizen developer, I want to add an  input of different html **types**(date, datetime-local, email, month, number, password, search, tel, text, time, url, week) so that the user can enter different information in the app.
* As a developer, I want to add a **single-line** input, so that the user has an example of the input needed. 
* As a developer, I want to add a **label** (floating-animated, fixed), so that the user would know what to enter. 
* As a developer, I want to add a **placeholder**, so that the user has an example of the input needed. A placeholder can be used without or with a fixed label.
* As a developer, I want to add a **hint** (left or/and right aligned), so that the user would have more details and updates (hints/errors) about this field.  The hint text can contain text or/and icons.
* As a developer, I want to add a **line input or/and text-field box**, so that the user would know where to enter the text. 
* As a developer, I want to add a **required*** input, so that the user wouldn’t miss those fields. 
* As a developer, I want to add a **prefix and suffix**, so that I can make a compound input. 
* As a developer, I want to have **states** and corresponding styles (enabled: idle & empty, hover, press, focus, idle & filled, error, disabled, read-only, valid/invalid, empty/filled )applied the entire input’s elements (divider, label, placeholder, hint text, line, field-box) so that I the user would know the state they are it. 
* As a developer, I want to let the user **submit** the input, so that I can process the data. 
* As a developer, I want to let receive events in every input, so that I can timely update the user (hint).
* As a developer, I want to be able to make the prefix and suffix **actionable**, so that the user can further interact with it
* As a developer, I want to implement a **multi-line** input, so that the user can enter multiple lines of text.
* As a developer, I want to be able to add more properties and **customise** the input in terms of: max-min (length) values, read-only, add patterns so that I can adjust it to my needs. 
 

End user:
* As an end user, I want enter characters in field, so that I can enter custom values in the application.
* As an end user, I want to have visual indicator such as **input-line and field-box**, so that I will know where I can enter the characters.
* As an end user, I want to have **states** such, so that I how I can interact with it.
* As an end user, I want to a **label**, so that I know what I can enter in it. I want the label to have the corresponding properties to my needs.(floating, fixed)
* As an end user, I want to a **placeholder**, so that I have an example of what to enter. I want the placeholder to hide on focus, so that I can enter my value.
* As an end user, I want to have a **hint**, so that I have updates on my input such as counter, error messages etc. I want the hint to be aligned to the left or/and right accordingly.
* As an end user, I want to have an **asterisk** glyph in the label, so that I would know that the input is required.
* As an end user, I want to have prefix or/and suffix in the input, so that I would have more context.
* As an end user, I want to have the prefix or/and suffix actionable in the input, so that I can perform quick action on the input.(clear input)
* As an end user, I want to multiple lines of text in the input, so that I can add more characters and see them at the same time the input. I want to be able to resize my input so that I can reveal the entire text or hide parts of it.


### Acceptance criteria 

1. Have input that is focusable.
2. Handle events like blur and focus.
3. Have input that provides a way to type characters.
4. Have prefix**/-infix/**-suffix options.
5. Provide label, hint text, placeholder.
6. Corresponding animations and interactions.
7. Support line input and text-field box.
8. **Resizing the the input box**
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
https://codepen.io/simeonoff/pen/dmyQqw
https://material.io/guidelines/components/text-fields.html#text-fields-field-variations
