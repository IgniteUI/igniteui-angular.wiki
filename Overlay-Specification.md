# Overlay Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Assumptions and Limitations](#assumptions-and-limitations)
5. [Test scenarios](#tests)
6. [References](#references)

## Revision History

| Version | User               | Date         | Notes                                     |
|--------:|--------------------|--------------|-------------------------------------------|
| 0.1     | Milko Venkov       | May 14, 2018 | Initial Draft                             |
| 0.2     | Plamena Miteva     | May 16, 2018 | Test Scenarios                            |
| 0.3     | Milko Venkov       | May 22, 2018 | Update API                                |
| 0.4     | Milko Venkov       | May 23, 2018 | Update References and API                 |

## <a name='overview'>1. Overview</a>

### Objectives

The `igx-overlay` should be able to display and position provided html element above all other elements.

The `igx-overlay` should be able to handle specific mouse and keyboard interactions.

## <a name='user-stories'>2. User Stories</a>

#### As an end user, I want
* there is no end users stories as `igx-overlay` should be an Angular Action.
### Developer Stories

#### As a developer, I want to
* show a drop down at desired position above all other page elements
* show a date picker at desired position above all other page elements
* show a time picker at desired position above all other page elements
* show context menu at desired position above all other page elements
* show tool tip at desired position above all other page elements
* show dialog at desired position above all other page elements
* be notified, when mouse scroll happens
* be notified, when specific key was pressed
* force an element to show at specific positions (Top start, Top end, Bottom start, Bottom end and so on)
* force an element to show at specific position related to an anchor element (Top, Bottom, Left, Right and so on)
* force the overlay to be or not in modal state
* set some background color to the overlay

## <a name='functionality'>3. Functionality</a>

3.1. End User Experience

3.2. Developer Experience

Developers are able to show a html element at desired position.

3.3. API
### Properties

 `OverlayService`

   | Name               | Description                                         | Type                                |
   |--------------------|-----------------------------------------------------|-------------------------------------|
   |isModal             | Determines if the overlay should be in modal mode   | boolean                             |
   |transparancy        | Determines how transparent should be the overlay    | number                              |

 `PositioningStrategy`

   | Name               | Description                                         | Type                                |
   |--------------------|-----------------------------------------------------|-------------------------------------|
   |relativePosition    | Absolute position where the component will be shown | RelativePosition                    |
   |horizontalAlignment | Determines the horizontal alignment of the component| HorizontalAlignment                 |
   |verticalAlignment   | Determines the vertical alignment of the component  | VerticalAlignment                   |

 `RelativePosition`

   | Name               | Description                                         | Type                                |
   |--------------------|-----------------------------------------------------|-------------------------------------|
   |left                | Absolute distance in px from to the left            | number                              |
   |top                 | Absolute distance in px from to the top             | number                              |

### Methods

`Overlay Service`

   | Name            | Description                | Parameters |
   |-----------------|----------------------------|------------|
   |showComponent    | Creates an instance of the provided component, attaches it to ApplicationRef, and shows it as a child element of OverlayElement                   |component, positioningStrategy?|
   |hideComponent    | Remove the provided component, deattaches it from ApplicationRef, and destroys its Html elements                   
                                                  |component, positioningStrategy?|


### Events

`Overlay Service`

   | Name        | Description                        | Cancelable | Parameters |
   |-------------|------------------------------------|------------|------------|
   |onClick      | Emitted on mouse click             | false      |            |
   |onScroll     | Emitted on mouse scroll            | false      |            |
   |onKeyPress   | Emitted on key press               | false      |            |

## <a name='assumptions-and-limitations'>4. Assumptions and Limitations</a>
Up to now there are no known limitations.

## <a name='tests'>5. Test Scenarios
### Automated
* Combo dropdown is displayed on the default position and over another page elements 
* Combo list items are displayed correctly upon scrolling
* Time picker dropdown is displayed on the default position and over another page elements if any
* Time picker dropdown items are displayed correctly upon scrolling
* Time picker default dialog is displayed on the default position and over another page elements if any
* Time picker default dialog items are displayed correctly upon scrolling the mouse wheel to increment/decrement time portions
* A tool tip is displayed on the default position and over another page elements
* Tool tip text is rendered within the tool tip borders and over the tool tip overlay
* Overlay receives notification on mouse scroll
* Overlay receive notification on every key interaction
* User can change the overlay background color, which does not affect the background color of its child elements
* User can choose the position of the overlay

### Manual
* Modal overlay disables the main window and returns to it after some user interaction

## <a name='references'>6. References</a>
Angular Material CDK - overlay and portal categories
https://material.angular.io/cdk/categories

Angular Material GitHub repository
https://github.com/angular/material2

Angular Material Overlay
https://github.com/angular/material2/tree/master/src/cdk/overlay

Angular Material Portal
https://github.com/angular/material2/tree/master/src/cdk/portal
