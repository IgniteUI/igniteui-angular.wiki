The `Time Picker` is the editor for selecting the time portion of a date. 

## Overview
`igx-time-picker` accepts as input a properly formatted combination of Hours and Minutes.

## Objectives

## User Stories

#### As an end user, I want to

* select the time from the default dialog with scrollable time portions or from a dropdown list with preset times
* be able to increment each portion of the time separately i.e. Hours and Minutes
* be able to increment the time portion where the caret currently is
* be able to increment when scrolling the mouse wheel down and decrement when scrolling the mouse wheel up
* be able to increment with the keyboard arrow down key and decrement with the arrow up key
* have my mouse wheel interactions to affect the time portion that is currently below the cursor
* be able to use the keyboard navigation available in other inputs and pickers
* clear the time I have entered all at once
* have a clear visual indication when the `Time Picker` is allowing/disallowing user interaction
* be able to type in values for time portions with the keyboard
* have a visual cue about the portion of the time that is currently in focus through a subtle background coloring
* have a visual cue about the portion of the time that is currently hovered by coloring the text accordingly

### User Interface
![](http://image.ibb.co/id9RTH/Time_Picker.png)

### Developer Stories

#### As a developer, I want to

* be able to switch the `Time Picker` between one of the following states: `enabled`, `disabled`, `read-only`
* be able to select the time picking interaction between the following modes: `dialog picker` and `dropdown input`
* be able to set the default time which is rendered as a hint
* use the time format according to the user locale
* have support for 12H/24H with AM/PM accordingly
* be able to override the user locale with a custom format
* be able to enable/disable(default) the spining when incrementing/decrementing a time portion through a boolean option e.g. limitSpin
* be able to enable/disable the single digit hours to be prefixed with a 0 e.g. 9:03 or 09:03
* be able to set a custom step for incrementing each portion of the time, different than the default 1 for Hours and 1 for Minutes
* set whether increments continue from 59 to 00 for minutes and from 23 to 0 / 12 to 1 && AM to PM (default) for hours or just "stay there as if they have reached a maximum allowable value"
* set whether increments carry over (default) from minutes to hours or not e.g. incrementing the minute portion from 59 to 00 also moves the hour to the next value
* have the time automatically set to the default value when the user clears the time
* set a time range, which would limit the user selection of the time portions so that they fit in just that range
* have my own custom handling if time outside this range is selected through events that are raised accordingly
* be able to embed a time picker within another component e.g. in a grid with a date column that is formatted to only show time or a list used as a collection of settings
* be able to set the number of items in the dropdown of the picker for the `dropdown input` mode only

### API

## ARIA support

## Scenarios not covered by `igx-time-picker`

* Support for dates
* Support for Meridian labels (GMT, EET etc.) based on locale via a separate control

## Sample Scenarios

Google calendar web and mobile apps

http://www.onlinecode.org/angular-material-datetimepicker-demo/

https://danielykpan.github.io/date-time-picker/

https://angular-ui.github.io/bootstrap/#!#timepicker

https://getuikit.com/v2/docs/timepicker.html
