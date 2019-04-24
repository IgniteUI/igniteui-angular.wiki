# Slider Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Behavior](#behavior)
4. [Anatomy](#anatomy)
5. [States](#states)
6. [Dev Stories](#dev-stories)
7. [Acceptance Criteria](#acceptance-criteria)
8. [Functionality](#functionality)



## <a name='revision-history'>Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Danail Marinov  | Apr 17, 2019      | Initial draft           |
| 0.2       | Danail Marinov  | Apr 24, 2019      | Update           |


 
- [ ] Stefan Ivanov | Date:
- [ ] Simeon Simeonoff | Date:
- [ ] Konstantin Dinev | Date:
- [ ] Slav Karaslavov | Date:

## <a name='overview'>1. Overview</a>
Slider component allows users to make selections from a range of values. They offer range of values from which the user can select a single value. Changes applied through a slider are immediate. Usually slider bars have icons, inputs or titles on their both sides. Sliders indicate the current state of the settings they control.

**Types**

**1. Continuous slider** - allows users to select a value along a subjective range

**2. Discrete slider** - can be adjusted to a specific value by referencing its value indicator



## <a name='user-stories'>2. User Stories</a>
* As an end user I want to see the range available for selection.
* As an end user I want to be able to use label on the slider along the track, that will display the selected value through its position.
* As an end user I want to be able to focus slider and to change its values through keyboard.
* As an end user, if I am using discrete slider, I want to have snapping to closest predetermined values for my selection when moving the sliders thumb.
* As an end user, if I am using discrete slider, I want predetermined values to be clearly visible.
* As an end user I want to be able to make my selection of the slider's values through dragging the thumb.
* As an end user I want to be able to make my selection of the slider's values through clicking on the track.
* As an end user I want to be able to click on the thumb, then move it through the keyboard arrows.
* As an end user I want to be able to view the selected range (track) when using two-thumb slider.
* As an end user I want to be able to view the tick marks when using discrete slider.
* As an end user, I want to be able to change the positioning of the **pins/thumbs** through two way data bound fields.
* As an end user, I want to have boundaries that prevent me to drag the **pins/thumbs** to the max or min values of the slider



## <a name='Behavior'>3. Behavior</a>

**3.1 Click and drag** 

Continuous and discrete sliders are controlled by clicking on the slider thumb, then dragging it along the slider bar.



**3.2 Click jump**

Continuous and discrete sliders are controlled by clicking on the slider bar, which determines slider thumb position.



**3.3 Click and arrows**

Continuous and discrete sliders are controlled by clicking on the slider thumb, which puts it on focus, then thumb's position is controlled by the keyboard arrows or dragging.


**3.4 Tab and arrows**

Continuous and discrete sliders are selected on using TAB key, then thumb's position is controlled by the keyboard arrows or dragging.

**3.5 Using arrows**

Using keyboard arrows for controlling slider thumb position on:
- continuous slider results in continuously increment/decrement 
- discrete slider results in increment/decrement and the thumb changes its position on predefined steps.


## <a name='Anatomy'>4. Anatomy</a>
<a href="https://ibb.co/dKqVfSY"><img src="https://i.ibb.co/4NGXFcr/Anatomy.png" alt="Anatomy" border="0"></a>

The size of the label has to be shrink or enlarge based on the data type and size inside the label.


## <a name='States'>5. States</a>

5.1 Dark version
- continuous
<a href="https://ibb.co/TMxthB0"><img src="https://i.ibb.co/jkPD4vw/Dark-Continuous.png" alt="Dark-Continuous" border="0"></a>

- discrete
<a href="https://ibb.co/smHNwLF"><img src="https://i.ibb.co/dWgV2nQ/Dark-Discrete.png" alt="Dark-Discrete" border="0"></a>


5.2 Light version
- continuous
<a href="https://ibb.co/s9VjPBc"><img src="https://i.ibb.co/MkCnhXK/Light-Continuous.png" alt="Light-Continuous" border="0"></a>

- discrete
<a href="https://ibb.co/6sk1xG0"><img src="https://i.ibb.co/Jk9y48j/Light-Discrete.png" alt="Light-Discrete" border="0"></a>




Zeplin: https://zpl.io/25JJ1rr


## <a name='States'>6. Dev stories</a>
* As a developer I want to be able to set always visible label (not only on hover).

<a href="https://ibb.co/tcyB1g4"><img src="https://i.ibb.co/92Rnd6N/Dark-Continuous-Always-visible-label.png" alt="Dark-Continuous-Always-visible-label" border="0"></a>
<a href="https://ibb.co/kXYT9Yw"><img src="https://i.ibb.co/zZKg7KB/Dark-Discrete-Always-visible-label.png" alt="Dark-Discrete-Always-visible-label" border="0"></a>
<a href="https://ibb.co/z4HvNdM"><img src="https://i.ibb.co/3CYZkK3/Dark-Continuous-Always-visible-label.png" alt="Dark-Continuous-Always-visible-label" border="0"></a>
<a href="https://ibb.co/72v8LMk"><img src="https://i.ibb.co/XSXNM0Y/Dark-Discrete-Always-visible-label.png" alt="Dark-Discrete-Always-visible-label" border="0"></a>

* As a developer I want to be able to choose between discrete and continuous slider.
* As a developer I want to be able to specify intervals in discrete slider.
* As a developer I want to be able to enable or disable slider.
* As a developer I want to be able to edit all sliders components and their properties.
* As a developer I want to be able to edit ripple properties and animation for hover, pressed and focus state.
* As a developer I want to be able to provide an array of strings that the slider could spread and visualize as labels of the thumbs.

```html
<igx-slider [labels]="['spring', 'autumn', 'winter', 'summer']">
</igx-slider>
```
* As a developer, I want to be able to change the type of the slider as a **single** or **range**.

```html
<igx-slider [labels]="['spring', 'autumn', 'winter', 'summer']" [type]="sliderType">
</igx-slider>
```
* As a developer, I want to be able to track the changes of the values per every slide.

* As a developer, I want to have the ability to manipulate the slider values through two way data binding.

* As a developer, I want to be able to change the sliding behavior from continuous to discrete and vice versa.
```html
<igx-slider [isContinuous]="true">
</igx-slider>
```
* As a developer, I want to be able to set a minimum and maximum values representing the beginning and end of a number sequence.
```
[begin....end]
```
```html
<igx-slider [minValue]="20" [maxValue]="80">
</igx-slider>
```
* As a developer, I want to have the ability to set boundaries, limiting the sliding range in a given sequence of numbers. 
```
[begin..lowerBound.......upperBound...end]
```
```html
<igx-slider [lowerBound]="30" [upperBound]="70">
</igx-slider>
```
* As a developer, I want to be able to prevent user from interacting with the slider through the UI.

* As a developer, I want to have the ability to set the visibility duration of the thumb label that shows the slider value.

* As a developer, I want to have the ability to manipulate the sliding step.

* As a developer, I want to be able to manipulate the positioning of the slider pins(thumbs) through the API.

* As a developer, I want to be able to pass a custom templates that could modify the thumb label representation
```html
<igx-slider>
 <ng-template igxSliderthumbFrom let-val let-labels="labels">
    <span>{{ val }}</span>
  </ng-template>
</igx-slider>
```
## <a name='Acceptance criteria'>7. Acceptance criteria</a>
1. The developer can create a slider by only giving the **min/max** ranges.
2. The developer can create sliders consisting of one or two **thumb(s)/pin(s)**.
3. The developer can set boundaries limiting the slider range.
4. The developer can choose between smooth or intermittent slide.
5. The developer can set custom templates representing the **thumb(s)** label(s).


## <a name='Functionality'>8. Functionality</a>
The slider could represent an arithmetic progression, range of numbers [n...n+1] or a representation of collection consisting of primitive values.

8.1. End User Experience 

8.2. Developer Experience
```html
<igx-slider
  (onValueChange)="valueChange($event)"
  [minValue]="10"
  [maxValue]="90"
  [lowerBound]="30"
  [upperBound]="80"
  [step]="10"
  [isContinuous]="true">
</igx-slider>   
```

```html
<igx-slider
  (onValueChange)="valueChange($event)"
  [labels]="['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']">
  <ng-template igxSliderthumbFrom let-val let-labels="labels">
    <span>{{ labels[val.lower] }}</span>
  </ng-template>
  <ng-template igxSliderThumbTo let-val let-labels="labels">
    <span>{{ labels[val.upper] }} </span>
   </ng-template>
</igx-slider>
```

8.4. User Interface

> **Include a diagram linking the elements with the visual representation of the feature**

8.5. Navigation

## <a name='aria-support'>9. ARIA Support</a>
- `role` - indicates the type of the widget (slider).
- `aria-valuemin` - minimum allowed value for a range selector
- `aria-valuemax` - maximum allowed value for a range selector
- `aria-readonly` - Indicates whether the element is editable.

## <a name='api'>10. API</a>
### Enums

#### SliderType

| Name | Description |
| :--- | :---------- |
| SLIDER | Slider with single thumb. |
| RANGE | Range slider with multiple thumbs, that can mark the range. |

### Interfaces

#### IRangeSliderValue

| Name | Type | Description |
| :--- | :--- | :---------- |
| lower | number | The lower value of the range slider or the lower index of the **labels** collection |
| upper | number | The upper value of the range slider or the upper index of the **labels** collection |

#### ISliderValueChangeEventArgs

| Name | Type | Description |
| :--- | :--- | :---------- |
| oldValue | number \| [IRangeSliderValue](#irangeslidervalue) | Previous value of the slider |
| new | number \| [IRangeSliderValue](#irangeslidervalue) | Current value of the slider |

### Inputs

|Name|Description|Type|Default value|
|:--|:--|:--|:--|
|id|Unique identifier of the component. If not provided it will be automatically generated.|string|igx-slider-0|
|disabled|Disables or enables UI interaction.|boolean|false|
|isContinuous|Marks slider as continuous. By default is considered that the slider is discrete. Discrete slider does not have ticks and does not shows bubble labels for values.|boolean|false|
|lowerBound|The lower boundary of the slider value. If not set is the same as min value.|number|0|
|upperBound|The lower boundary of the slider value. If not set is the same as max value.|number|100|
|minValue|The minimum value for the slider.|number|0|
|maxValue|The maximal value for the slider.|number|100|
|step|The incremental/decremental step of the value when dragging the thumb. The step should be greater than 0.|number|1|
|thumbLabelVisibilityDuration|The duration visibility of thumbs labels.|number|750 ms|
|type|Sets the [SliderType](#slidertype), which is SLIDER or RANGE.|[SliderType](#slidertype)|SLIDER|
|value|The slider value. If the slider is of type SLIDER the argument is number. By default if no value is set the default value is same as lower upper bound. If the slider type is RANGE then the argument is object containing lower and upper properties for the values.  By default if no value is set the default value is for lower value it is the same as lower bound and if no value is set for the upper value it is the same as the upper bound.|number\|[IRangeSliderValue](#irangeslidervalue)||
|labels|Enables **lableView**, by accepting a collection of primitive values with more than one element. Each element will be equally spread over the slider and it will serve as a thumb label.|array|empty array|

### Getters
|Name|Description|Type|
|:--|:--|:--|
|lowerLabel|Returns the value of the lower thumb label|number\|string|
|upperLabel|Returns the value of the upper thumb label|number\|string|

### Events
|Name|Description|Cancelable|Parameters|
|:--|:--|:--|:--|
|onValueChange|This event is emitted when user has stopped interacting with the thumb and value is changed.|no|[ISliderValueChangeEventArgs](#islidervaluechangeeventargs)|

## <a name='test-scenarios'>6. Test Scenarios</a>
### Automation
#### Base

##### SLIDER type
- The value should be correlated with the **upperValue**.
- **Continuous(smooth) sliding should be allowed** - `should be tested`

##### RANGE type
- When lower/upper values are not set, they should take the values of lower/upper bounds.
- When the lower thumb gets to the upper thumb, the focus should change to the upper, in order to continue sliding and vica versa.
- **Continuous(smooth) sliding should be allowed** - `should be tested`

##### Label view
- When **labels** is set, the rendering of the slider should corresponds to that collection. - `should be tested`
- When **labels** view is enabled the **min**/**max** and **step** setters should not respond to user manipulations, and the default values should be taken. - - `should be tested`
- When **labels** view is enabled, tick marks(steps) should be shown equally spread based on the **labels** length. - `should be tested`
- When **lower**/**upper** bounds are set, the slide limitations should be applied. - `should be tested`
- Continuous(smooth) sliding should not be allowed. - `should be tested`
- Set labels to empty array and null. - `should be tested`
- The view should be enabled only when the collection has more than 1 element. - `should be tested`

##### COMMON
- When lower/upper bound are not set, they should take the values of **min**/**max**.
- API modifications should be allowed for the **min**/**max**/**lower**/**upper** values, **lower**/**upper** bounds, **value**, **isContinuous** and **isDisabled**.
- **Min** value should not exceed but decrease when it's bigger than the **max** value.
- **Max** value should not go below **min** value and increase with 1.
- When **lower** bound exceeds **upper **bound it should take the value of the **min**.
- The **value** should always track as first the range between **lower**/**upper** bound, then the range between **min**/**max** value, independently of the slider **type**.
- The slider thumb/s should be moving when pressing **left**/**right** arrow keys.
- When the slider is **disabled** the interaction with the UI should not be possible.
- Tick marks(**steps**) should appear when the **step** is more then 1.
- **should be able to track the value changes per every slide action through an event emitter.** - `should be tested`
- **Custom templates for the lower/upper thumb labels should be allowed** - `should be tested`
- **Dynamically change the type of the slider SLIDE, RANGE, LABEL** - `should be tested`
- **The aria properties should be successfully applied.** - `should be tested`
- **When **upper** bound is lower or equal than the **lower** bound it should take the value of the **max****. - `should be tested`