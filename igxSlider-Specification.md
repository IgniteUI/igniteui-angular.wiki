# igxSlider Specification

### Contents
1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)

### Objectives
The Slider component allows selection in a given range by moving the thumb along the track. The track can be defined as continuous or stepped and you can choose between **SINGLE** and **RANGE** slider types.

## <a name='user-stories'>2. User Stories</a>

### Developer:

> Story 1: As a developer I want to be able to provide an array of strings that the slider could spread and visualize as labels of the thumbs.

```html
<igx-slider [stepLabels]="['spring', 'autumn', 'winter', 'summer']">
</igx-slider>
```
> Story 2: As a developer, I want to be able to change the type of the slider as a **single** or **range**.

```html
<igx-slider [stepLabels]="['spring', 'autumn', 'winter', 'summer']" [type]="sliderType">
</igx-slider>
```
> Story 3: As a developer, I want to be able to track the changes of the values per every slide.

> Story 4: As a developer, I want to have the ability to manipulate the slider values through two way data binding.

> Story 5: As a developer, I want to be able to change the sliding behavior from continuous to discontinued(stepped) and vica versa.
```html
<igx-slider [isContinuous]="true">
</igx-slider>
```
> Story 6: As a developer, I want to be able to set a minimum and maximum values representing the beginning and end of a number sequence.
```
[begin....end]
```
```html
<igx-slider [minValue]="20" [maxValue]="80">
</igx-slider>
```
> Story 7: As a developer, I want to have the ability to set boundaries, limiting the sliding range in a given sequence of numbers. 
```
[begin..lowerBound.......upperBound...end]
```
```html
<igx-slider [lowerBound]="30" [upperBound]="70">
</igx-slider>
```
> Story 8: As a developer, I want to be able to prevent user from interacting with the slider through the UI.

> Story 9: As a developer, I want to have the ability to set the visibility duration of the thumb label that shows the slider value.

> Story 10: As a developer, I want to have the ability to manipulate the sliding step.

> Story 11: As a developer, I want to be able to manipulate the positioning of the slider pins(thumbs) through the API.

> Story 12: As a developer, I want to be able to pass a custom templates that could modify the thumb label representation
```html
<igx-slider>
 <ng-template igxSliderthumbFrom let-val let-labels="labels">
    <span>{{ val }}</span>
  </ng-template>
</igx-slider>
```
### End user:

> Story 1: As an end user, I want to be able to pass an array of values represented by the **thumbs** of the **slider**.

> Story 2: As an end user, I want to be able to navigate through the slider by dragging the pins/thumbs.

> Story 3: As an end user, I want to be able to change the positioning of the **pins/thumbs** through two way data bound fields.

> Story 4: As an end user, I want to be able to change the positioning of the thumbs by the left/right arrow keyboard buttons.

> Story 5: As an end user, I want to have boundaries that prevent me to drag the **pins/thumbs** to the max or min values of the slider

### Acceptance criteria 
1. The developer can create a slider by only giving the **min/max** ranges.
2. The developer can create sliders consisting of one or two **thumb(s)/pin(s)**.
3. The developer can set boundaries limiting the slider range.
4. The developer can choose between smooth or intermittent slide.
5. The developer can set custom templates representing the **thumb(s)** label(s).

## <a name='functionality'>3. Functionality</a>
The slider could represent an arithmetic progression, range of numbers [n...n+1] or a representation of collection consisting of literal values.

![test](data:image/png;base64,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)

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End User Experience 

3.2. Developer Experience 

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. User Interface

> **Include a diagram linking the elements with the visual representation of the feature**

3.5. Navigation

3.6. API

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
| lower | number | The lower value of the range slider or the lower index of the **stepLabels** collection |
| upper | number | The upper value of the range slider or the upper index of the **stepLabels** collection |

#### ISliderValueChangeEventArgs

| Name | Type | Description |
| :--- | :--- | :---------- |
| oldValue | number \| [IRangeSliderValue](#irangeslidervalue) | Previous value of the slider |
| new | number \| [IRangeSliderValue](#irangeslidervalue) | Current value of the slider |

### Inputs

|Name|Description|Type|Default value|
|--|--|--|--|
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
|stepLabels| Allows you to pass a collection of literal values that the slider could spread and visualize each element as a **thumb** label|array|null|

### Getters
|Name|Description|Type|
|--|--|--|
|lowerLabel|Returns the value of the lower thumb label|number\|string|
|upperLabel|Returns the value of the upper thumb label|number\|string|

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
|onValueChange|This event is emitted when user has stopped interacting with the thumb and value is changed.|no|[ISliderValueChangeEventArgs](#islidervaluechangeeventargs)|

## <a name='aria-support'>4. ARIA Support</a>
> **Specify only if applicable**

## <a name='references'>Test Scenarios</a>
### Automation
#### Base

##### SLIDER type
- The value should be correlated with the **upperValue**.
- **Continuous(smooth) sliding should be allowed**

##### RANGE type
- When lower/upper values are not set, they should take the values of lower/upper bounds.
- When the lower thumb gets to the upper thumb, the focus should change to the upper, in order to continue sliding and vica versa.
- **Continuous(smooth) sliding should be allowed**

##### Label view
- When **stepLabels** is set, the rendering of the slider should corresponds to that collection.
- When **labels** view is enabled the **min**/**max** and **step** setters should not respond to user manipulations, and the default values should be taken.
- When **labels** view is enabled, tick marks(steps) should be shown equally spread based on the **stepLabels** length.
- When **lower**/**upper** bounds are set, the slide limitations should be applied.
- Continuous(smooth) sliding should not be allowed.
- **Set stepLabels to empty array and null**

##### COMMON
- When lower/upper bound are not set, they should take the values of **min**/**max**.
- API modifications should be allowed for the **min**/**max**/**lower**/**upper** values, **lower**/**upper** bounds, **value**, **isContinuous** and **isDisabled**.
- **Min** value should not exceed but decrease when it's bigger than the **max** value.
- **Max** value should not go below **min** value and increase with 1.
- When **lower** bound exceeds **upper **bound it should take the value of the **min**.
- **When **upper** bound is lower or equal than the **lower** bound it should take the value of the **max****.
- The **value** should always track as first the range between **lower**/**upper** bound, then the range between **min**/**max** value, independently of the slider **type**.
- The slider thumb/s should be moving when pressing **left**/**right** arrow keys.
- When the slider is **disabled** the interaction with the UI should not be possible.
- Tick marks(**steps**) should appear when the **step** is more then 1.
- **should be able to track the value changes per every slide action through an event emitter.**
- **Custom templates for the lower/upper thumb labels should be allowed**
- **Dinamically change the type of the slider SLIDE,RANGE, LABEL**