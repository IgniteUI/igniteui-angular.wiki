# igxGrid Column Data Types and Templates Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)

### Owned by
**Team Name - Team Leader Name**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Stefan Ivanov | Date: 

### Signed off by
- [ ] Radoslav Mirchev | Date: 
- [ ] Platform Architect Name | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 0.1     | Yoanna Ivanova,                    | Date              | Initial Draft                             |

## <a name='overview'>1. Overview</a>

### Objectives
> **Define the high-level goals**

**Number column type**

![Number column](https://i.ibb.co/nMVRvt8/number-column-type.png)

**String column type**

![String column](https://i.ibb.co/jJf22j8/String-column-type.png)

**Date column type**

![Date column](https://i.ibb.co/HH7F00N/Date-column-type.jpg)

**Boolean column type**

![Boolean column](https://i.ibb.co/njv7RyJ/Boolean-column-type.jpg)

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1.
2.
3.
...

## <a name='user-stories'>2. User Stories</a>

### <a id='as-an-end-user'>Number data type</a>

**Developer stories:**

- Story 1: As a developer, I want to be able to change the number value to a positive or negative number.
- Story 2: As a developer, I want to be able to change the number value to an integer or non-integer number.

**End-user stories:**

- Story 1: I want to be able to enter any type of number I want to.
- Story 2: I want to be able to enter any length of a number I want to.
- Story 3: I expect that the number column has a right horizontal alignment.

### <a id='as-an-end-user'>String data type</a>

**Developer stories:**

- Story 1: As a developer, I want to be able to include a set of varied characters.
- Story 2: As a developer, I want to be able to set a different number of characters.

**End-user stories:**

- Story 1: I want to be able to enter a combination of text, spaces, punctuation, numbers.
- Story 2: I want to be able to enter lowercase and uppercase letters.
- Story 3: I want to be able to enter a length by my choice.
- Story 4: I expect that the string column has a left horizontal alignment.

### <a id='as-an-end-user'>Date data type</a>

**Developer stories:**

- Story 1: As a developer, I want to be able to adjust the date and time format according to my preferences (dd/mm/yyyy, month/dd, etc. and hh:mm:ss, hh:tt, etc.).
- Story 2: As a developer, I want to be able to select a preferred date through the date picker and save the selection state.

**End-user stories:**

- Story 1: I want to be able to set the day, the month, and the year.
- Story 2: I expect that the date column has a left horizontal alignment.
- Story 3: I want to be able to add time if I want.


### <a id='as-an-end-user'>Boolean data type</a>

**Developer stories:**

- Story 1: As a developer, I want to have the boolean value display as [check](https://material.io/resources/icons/?search=chec&icon=check&style=baseline) or [clear](https://material.io/resources/icons/?search=erase&icon=clear&style=baseline) material icons instead of true or false by default.
- Story 2: As a developer, I want to change the boolean value for the column through the API.
- Story 3: As a developer, I want to be able to change the default way boolean columns are visualized by providing a template.

**End-user stories:**

- Story 1: I want to be able to visually identify what is the current value of a boolean column.
- Story 2: I want to be able to edit the current value of a boolean column.
- Story 3: I expect that the boolean column has a central horizontal alignment.

## <a name='functionality'>3. Functionality</a>

3.1. End-User Experience 

**Boolean column**

Initially, users see the boolean value display with a "clear" icon.

![Initial state](https://i.ibb.co/5ncbtDQ/Feature-default-behavior-01.jpg)

Upon double click on the cell, the users enter edit mode.

![Edit](https://i.ibb.co/Vp1nZ6K/Feature-default-behavior-02.jpg)

Upon clicking on the box, a checkbox appears.

![Checkbox](https://i.ibb.co/3YhkjX8/Feature-default-behavior-03.png)

After the user selected "Done", the boolean value display is with a "check" icon.

![Check value](https://i.ibb.co/7gQsqtQ/Feature-default-behavior-04.jpg)

[Prototype](https://cloud.indigo.design/share/c7jvap8jh4hk)

![](https://i.ibb.co/GHg1g3X/01.jpg)