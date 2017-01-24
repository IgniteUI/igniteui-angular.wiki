# Progress Bar

The Progress Bar provides an ability to display a progress bar and its state changes. The value property determines the load state. The size of the filed-in part is calculated on the basis of a maximum value specified by the max property.

`igx-linear-bar` and `igx-circular-bar` indicators should always fill from 0% to 100% and never decrease in value.

## Objectives
Both `igx-linear-bar` and `igx-circular-bar` should be able to display progress value or to change it dynamically. They should be highly customizable and should support multiple user scenarios.

## User Stories 

### Developer
As a developer I want to be able to provide a way to display certain progress for concrete action. Using [] binding.

```html
<igx-linear-bar [striped]="false" [value]="currentValue" [max]="200">
</igx-linear-bar>

<igx-circular-bar (onProgressChanged)="f($event)" [value]="currentValue">
</igx-circular-bar>
```

* progress bar could be used to indicate success, warning or one of the others states, which change only the color of the bar
* indicates the completion of action

### End user
As a end user, I want to:
* configure the progress bar to show certain state change
* change the progress value

## API
### Options
You should be able to configure the `igx-linear-bar` and `igx-circular-bar` by passing an Options object to it. It should be able to override methods of Options object.

* `igx-linear-bar` properties
 * `max` - should set maximum value that can be passed.
 * `type` - should Set type of the linear bar. Possible options - `default`, `success`, `info`, `warning` and `danger`. 
 * `value` - should set value that indicates the completed bar position.
 * `stripped` -should set bar to have striped style.

* `igx-linear-bar`
 * `max` - set maximum value that can be passed. Default `max` value is 100. 
 * `value` - set value that indicates the completed bar position. 

* Common Methods
 * `getValue()` - get the progress value.
 * `getPercentValue()` - get the value in percentage.
* Events
 * `onProgressChanged` - exposed event, that could be handled to track progress changing 



