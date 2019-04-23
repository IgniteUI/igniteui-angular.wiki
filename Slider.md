# Slider Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Behavior](#behavior)
4. [Anatomy](#anatomy)
5. [States](#states)
6. [Dev Stories](#dev-stories)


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


Sketch file: https://infragisticsinc297.sharepoint.com/:u:/s/DesignSystem/ETimcS8FV71CqZANihsLyp4BghnBJ63EixvVSuhppdcJpw?e=FKHeCn

Zeplin: https://zpl.io/25JJ1rr


## <a name='States'>6. Dev stories</a>
* As a developer I want to be able to set always visible label (not only on hover).

<a href="https://ibb.co/tcyB1g4"><img src="https://i.ibb.co/92Rnd6N/Dark-Continuous-Always-visible-label.png" alt="Dark-Continuous-Always-visible-label" border="0"></a>
<a href="https://ibb.co/kXYT9Yw"><img src="https://i.ibb.co/zZKg7KB/Dark-Discrete-Always-visible-label.png" alt="Dark-Discrete-Always-visible-label" border="0"></a>
<a href="https://ibb.co/2qPsJKw"><img src="https://i.ibb.co/dB6LZKS/Light-Continuous-Always-visible-label.png" alt="Light-Continuous-Always-visible-label" border="0"></a>
<a href="https://ibb.co/JCM6j2c"><img src="https://i.ibb.co/d7zC46f/Light-Discrete-Always-visible-label.png" alt="Light-Discrete-Always-visible-label" border="0"></a>

* As a developer I want to be able to choose between discrete and continuous slider.
* As a developer I want to be able to specify intervals in discrete slider.
* As a developer I want to be able to enable or disable slider.
* As a developer I want to be able to edit all sliders components and their properties.
* As a developer I want to be able to edit ripple properties and animation for hover, pressed and focus state.

