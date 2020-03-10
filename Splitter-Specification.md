# Splitter Specification 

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
| 0.1       | Stefan Ivanov   | Mar 11, 2020      | Initial draft           |


## <a name='revision-history'>2. Overview</a>
The Dock Manager provides a framework for complex layouts splitting the view into multiple smaller ones. This can be done recursively in order to create arbitrary layouts that can be manipulated and adjusted at runtime.

## <a name='user-stories'>3. User Stories</a>

### <a name='end-user-stories'>End User Stories</a>
As an end-user I want to:
* be able to see two alternative views of the same thing side by side e.g. design surface and code view
* be able to resize the split panes by dragging the splitter element
* be able to focus the splitter element
* be able to use the keyboard to resize the split panes
* be able to scroll the content if it doesn't fit in the pane
* be able to collapse panes

### <a name='developer-stories'>Developer Stories</a>
As a developer I want to:
* define a splitter that lays out panes horizontally, vertically
* define a splitter pane as not resizable
* define an arbitrary content that is rendered in a splitter's pane
* define a splitter that is nested in another splitter's pane
* define a default width/height per pane
* define a min/max width/height per pane

## <a name='functionality'>4. Functionality</a>

### <a name='user-interface'>User Interface</a>

**Design Hands-Off:**

![]()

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

### <a name='keyboard'>6.1 Keyboard Navigation </a>

| Key                             | Result                     |
| ------------------------------- | -------------------------- |
| Shift + Arrow up                | Dock above                 |
| Cmd/Ctrl + Shift + Arrow up     | Dock to global top         |
| Shift + Arrow down              | Dock below                 |
| Cmd/Ctrl + Shift + Arrow down   | Dock to global bottom      |
| Shift + Arrow right             | Dock right                 |
| Cmd/Ctrl + Shift + Arrow right  | Dock to global right       |
| Shift + Arrow left              | Dock left                  |
| Cmd/Ctrl + Shift + Arrow left   | Dock to global left        |
| Space                           | Unpin                      |
| Cmd/Ctrl + F6                   | Focus tab on the right     |
| Cmd/Ctrl + Shift + F6           | Focus tab on the left      |
| Alt + F6                        | Focus right window         |
| Alt + Shift + F6                | Focus left window          |
| Alt + F7                        | Show the window nav dialog |

### <a name='aria'>6.2 ARIA Support </a>

A

## <a name='i18n'>7. Internationalization </a>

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
