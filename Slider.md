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


 
- [ ] Stefan Ivanov | Date:
- [ ] Simeon Simeonoff | Date:
- [ ] Konstantin Dinev | Date:
- [ ] Slav Karaslavov | Date:

## <a name='overview'>1. Overview</a>
Slider component allows users to make selections from a range of values. They offer range of values from which the user can select a single value. Changes applied through a slider are immediate. Usually slider bars have icons, inputs or titles on their both sides. Sliders indicate the current state of the settings they control.

### 1.1 Types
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
