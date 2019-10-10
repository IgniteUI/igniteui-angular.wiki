# Dock Manager Specification 

### Contents

1. [Revision History](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
    1. [End User Experience](#end-user-experience)
    2. [Developer Experience](#developer-experience)
4. [Functionality](#functionality)
    1. [User Interface](#user-interface)
    2. [Globalization/Localization](#globalization)
    3. [Navigation](#navigation)
    4. [API](#api)
5. [Acceptance criteria](#acceptance)
6. [Accessibility](#accessibility)
7. [Internationalization](#i18n)
8. [Assumptions and Limitations](#assumptions-and-limitations)
9. [Test Scenarios](#test-scenarios)
10. [References](#references)

- [ ] Konstantin Dinev | Date:
- [ ] Radoslav Mirchev | Date:
- [ ] Stefan Ivanov | Date:

## <a name='revision-history'>1. Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Stefan Ivanov   | Oct 11, 2019      | Initial draft           |


## <a name='revision-history'>2. Overview</a>
The dock manager provides a framework for complex layouts splitting the view into multiple smaller ones. This can be done recursively in order to create arbitrary layouts that can be manipulated and adjusted at runtime.

## <a name='user-stories'>3. User Stories</a>

### Notes
content control
docked left-right-bottom-top
each section can be split to provide two or more view in a docked area
content area that is left out from the docked areas
docked areas are recursive in the way that they support nested docking
joystick ui (docking indicator) that allows as you drag to select where to dock
minimum threshold vertical/horizontal
it is a tree layout structure
each content area contains tab items
unpinning a docked item moves it in a sidebar tray from which you should be able to dock it again somewhere
tray is fly-out that upon tap expands to show the contents
there are global docking indicators for the 4 edges of the component
VS Code / Options -> tabs and windows settings
layout persistence
https://golden-layout.com/

### <a name='end-user-stories'>End User Stories</a>
As an end user:
* I want to be able to create groups of filters (expression) that are applied on selected grid columns. I want to be able to add interactively group of filters having predefined logical operation (AND, OR).

### <a name='developer-stories'>Developer Stories</a>
As a developer:
* I want to be able to define the initial state of the Advanced Filter Dialog expressions tree.

## <a name='functionality'>4. Functionality</a>

### <a name='user-interface'>User Interface</a>

**Design Hands-Off:**

1. A

#### Inputs

| Name            | Description                                       | Type                        |
|-----------------|---------------------------------------------------|-----------------------------|
|                 |                                                   |                             |


### Methods

| Name        | Description                | Return type                                     | Parameters           |
|-------------|----------------------------|-------------------------------------------------|----------------------|
|             |                            |                                                 |                      
    |

### Outputs

|Name             | Description               | Cancelable                                      | Arguments            |
|-----------------|---------------------------|-------------------------------------------------|----------------------|
|                 |                           |                                                 |                      
       |

## <a name='acceptance'>5. Acceptance criteria </a>

A

## <a name='accessibility'>6. Accessibility </a>

A

### <a name='keyboard'>6.1 Keyboard Navigation </a>

A

### <a name='aria'>6.2 ARIA Support </a>

A

## <a name='i18n'>7. Internationalization </a>

A

### <a name='rtl'>7.1 RTL Support </a>

A

## <a name='assumptions-and-limitations'>8. Assumptions and Limitations </a>

A

## <a name='test-scenarios'>9. Test Scenarios </a>

### Automation

#### Initial view

* S

#### Interaction

* S

#### Keyboard Navigation/Interaction

* S
#### API <-> UI updates

* A
#### Localization

* S
### Manual

* S
