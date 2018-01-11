# DropDown

## Description

The `DropDown` allows you to choose between multiple options in a togglable container. Consists of an anchor and a container that can hold anything.
 
## User Stories 

#### As an end user, I want to:

* open a dropdown, choose from it and close it.
* open a dropdown when I select an anchor point.
* close the dropdown when I make a selection withing the container or and selection outside the container, selection on the anchor /have single and multiple selection and the same time/
* container to see the container I choose from on top of the other UI I have. properly positioned base on the anchor point and viewport.
 

## User Interface


### As a developer, I want to:
* implement a hidden container.

* open the dropdown container on an anchor selection. An anchor can be any UI element - an icon, a button, an input etc.
* close the dropdown on second anchor selection or and lose focus (selection outside the container).
* close the dropdown on selection within the container by default. /multiple property for an object disables closing the container./
* provide multiple and single selection in the container.

* always have the open dropdown container on top of visible UI (prioritized). / scheme /
* define position based on anchor./container and anchor angles and middle points, MD overlaps Simo?/
default would be:  / scheme /
* define position opening based on view, so that the dropdown is always visible. e.g. the anchor is moved to a view boundary, and if open by default it would not be visible. / scheme /

* define min/maxH and min/maxW, when exceeded a scroll appears.**autoW**
* have the dropdown read only or disabled
* apply animation

----------------

## Acceptance criteria 
The `component` should provide intuitive defaults which allow end users to:
1. 

## Limitations:
Following the https://material.io/guidelines/components/buttons.html#buttons-dropdown-buttons


### ARIA

**### Keyboard navigation**

### API
* Events
*  Selection changed
*  Drop down open 
*  Drop down closed



