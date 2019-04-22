# Slider Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Behavior](#behavior)
4. [States](#states)


## <a name='revision-history'>Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Danail Marinov  | Apr 17, 2019      | Initial draft           |


| Approved by:      | Date              |
| ----------------- | ----------------- | 
| - [ ] Stefan Ivanov     |                   |
| - [ ] Simeon Simeonoff   |                   |
| - [ ] Slav Karaslavov     |                   |
| - [ ] Konstantin Dinev     |                   |
 
## <a name='overview'>1. Overview</a>
Slider component allows users to make selections from a range of values. They offer range of values from which the user can select a single value. Changes applied through a slider are immediate. Usually slider bars have icons, inputs or titles on their both sides. Sliders indicate the current state of the settings they control.

### 1.1 Types
**1. Continuous slider** - allows users to select a value along a subjective range

**2. Discrete slider** - can be adjusted to a specific value by referencing its value indicator



## <a name='user-stories'>2. User Stories</a>
* As an end user I want to see the range available for selection.
* As an end user I want to be able to use thumb on the slider along the track, that will display the selected value through its position.
* As an end user I want to be able to focus slider and to change its values through keyboard.
* As an end user, if I am using discrete slider, I want to have snapping to closest predetermined values for my selection when moving the sliders thumb.
* As an end user, if I am using discrete slider, I want predetermined values to be clearly visible.
* As an end user I want to be able to make my selection of the slider's values through dragging the thumb.
* As an end user I want to be able to make my selection of the slider's values through clicking on the track.
* As an end user I want to be able to click on the thumb, then move it through the keyboard arrows.



## <a name='Behavior'>3. Behavior</a>

**3.1 Click and drag** 

Continuous and discrete sliders are controlled by clicking on the slider thumb, then dragging it along the slider bar.



**3.2 Click jump**

Continuous and discrete sliders are controlled by clicking on the slider bar, which determines slider thumb.



**3.3 Click and arrows**

Continuous and discrete sliders are controlled by clicking on the slider thumb, which puts it on focus, then thumb's position is controlled by the keyboard arrows.



**3.4 Tab and arrows**

Continuous and discrete sliders are selected on using TAB key, then thumb's position is controlled by the keyboard arrows.



## <a name='States'>4. States</a>

**4.1 Enabled

**4.2 Disabled

**4.3 Hover

**4.4 Hover

**4.5 Focus

**4.6 Pressed







