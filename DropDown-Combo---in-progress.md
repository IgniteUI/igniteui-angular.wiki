# DropDown

## Description

The `DropDown` allows you to choose between multiple options. Consists of an anchor and a container that can be anything.
 
## User Stories 

#### As an end user, I want to:

* open a menu, choose from and close it. /toggable/
* container to be properly positioned base on the anchor point and viewport.
 

## User Interface


### As a developer, I want to:
* implement a hidden container.
### _Toggle_
* open a container on an anchor selection. An anchor can be any UI element - an icon, a button, an input.
* close on selection within the container or _anchor selection or lose focu_s, (selection outside the container)

* always have the dropdown on top of visible UI, prioritized.
* define a dropdown orientation. Only Up, only down, false on up and down.
* define position opening based on viewport, so that the dropdown is always visible. /screenshots/
* define position based on anchor
* define min/maxH and min/maxW, when exeeded a scroll appears.**autoW**
* make the dropdown read only or disabled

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



