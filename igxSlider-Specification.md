# igxSlider Specification

### Contents
1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Aria support](#aria-support)
5. [API](#api)
6. [Test Scenarios](#test-scenarios)

## <a name='overview'>1. Overview</a>
The Slider component allows selection in a given range by moving the thumb along the track. The track can be defined as continuous or stepped and you can choose between **SINGLE** and **RANGE** slider types.

## <a name='user-stories'>2. User Stories</a>

### Developer:

> Story 1: As a developer I want to be able to provide an array of strings that the slider could spread and visualize as labels of the thumbs.

```html
<igx-slider [labels]="['spring', 'autumn', 'winter', 'summer']">
</igx-slider>
```
> Story 2: As a developer, I want to be able to change the type of the slider as a **single** or **range**.

```html
<igx-slider [labels]="['spring', 'autumn', 'winter', 'summer']" [type]="sliderType">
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
The slider could represent an arithmetic progression, range of numbers [n...n+1] or a representation of collection consisting of primitive values.

3.1. End User Experience 

3.2. Developer Experience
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

3.4. User Interface

> **Include a diagram linking the elements with the visual representation of the feature**

3.5. Navigation

## <a name='aria-support'>4. ARIA Support</a>
- `role` - indicates the type of the widget (slider).
- `aria-valuemin` - minimum allowed value for a range selector
- `aria-valuemax` - maximum allowed value for a range selector
- `aria-readonly` - Indicates whether the element is editable.

## <a name='api'>5. API</a>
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
