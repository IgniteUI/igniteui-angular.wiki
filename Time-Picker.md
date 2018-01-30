The `Time Picker` is the editor for selecting the time portion of a date. It accepts as input a properly formatted combination of Hours, Minutes and Seconds.

***

### User Stories

#### As an end user, I want to

* select the date from a dropdown list with preset times, ?? from a dropdown with incrementable time portions ??, or from a dropdown with touch-friendly incrementable time portions
* be able to increment each portion of the time separately i.e. Hours, Minutes and Seconds
* be able to increment the time portion where the caret currently is
* be able to increment when scrolling the mouse wheel up and decrement when scrolling the mouse wheel down
* be able to increment with the keyboard arrow up key and decrement with the arrow down key
* be able to use the keyboard navigation available in other inputs and pickers
* clear the time I have entered all at once
* have a clear visual indication when the `Time Picker` is allowing/disallowing user interaction
* have a visual cue about the portion of the time that is currently in focus

### User Interface
![](https://image.ibb.co/kYAb16/Angular_Time_Picker.png)

### Developer Stories

#### As a developer, I want to

* be able to switch the `Time Picker` between one of the following states: `enabled`, `disabled`, `read-only`
* be able to select the time picking interaction between the following modes: `dropdown list` and `dropdown increments`
* be able to set the default time which is rendered as a hint
* use the time format according to the user locale
* have support for 12H/24H + Meridian labels also based on locale
* be able to override the user locale
* be able to enable/disable the single digit hours to be prefixed with a 0 e.g. 9:03:32 or 09:03:32
* be able to set a custom step for incrementing each portion of the time, different than the default 1
* set whether increments carry over or not e.g. incrementing the minute portion from 59 to 00 also moves the hour to the next value
* have the time automatically set to the default value when the user clears the time
* set a time the time which would limit the user selection of the time portions in just that range
* be able to embed a time picker within another component e.g. in a grid with a date column that is formatted to only show time or a list used as a collection of settings

***

## Limitations

* timezone info 

http://www.onlinecode.org/angular-material-datetimepicker-demo/

https://danielykpan.github.io/date-time-picker/

https://angular-ui.github.io/bootstrap/#!#timepicker

https://getuikit.com/v2/docs/timepicker.html
