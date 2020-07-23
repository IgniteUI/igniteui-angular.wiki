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
The different default templates for various types of data shown in different columns of the grid are crucial for ease of comprehension and distinguishing between the different meanings that columns have in large amounts of data shown in tabular form.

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

- Story 1: As a developer, I want to be able to change the number value to a positive or negative number, so that I can visualize the range of numbers less and greater than zero.
- Story 2: As a developer, I want to be able to change the number value as an integer and non-integer numbers, so that I can cover a range for currency, etc.
- Story 3: As a developer, I want to be able to enter an integer number to the second decimal point, to enter separator for million, etc, so that I can distinguish them more precisely.
- Story 4: As a developer, I want to be able to format number value that is based on locale settings, so that I can change it based on the display formats for information that the end-user use.

**End-user stories:**

- Story 1: I want to be able to enter any type of number I want to so that I can cover different column conditions.
- Story 2: I want to be able to enter any length of a number I want to so that I can write one-digit numbers and multi-digit numbers.
- Story 3: I expect that the number column has a right horizontal alignment so that it can be distinguished from the string value.
- Story 4: I expect that the number column has RTL support so that it can cover other language formats.

### <a id='as-an-end-user'>String data type</a>

**Developer stories:**

- Story 1: As a developer, I want to be able to include a set of varied characters, so that I can combine them.
- Story 2: As a developer, I want to be able to set a different number of characters, so that I can fit a different length.

**End-user stories:**

- Story 1: I want to be able to enter a text, spaces, punctuation, numbers so that I can write a combination of characters.
- Story 2: I want to be able to enter lowercase and uppercase letters, so that I can write names of people, cities, etc.
- Story 3: I want to be able to enter a length by my choice, so that I can write addresses, names, etc.
- Story 4: I expect that the string column has a left horizontal alignment for left-to-right writing, so it looks like the usual view in Excel for the string type.
- Story 5: I expect that the string column has RTL support, in addition to left-to-right writing, so that I can write in different languages.

### <a id='as-an-end-user'>Date data type</a>

**Developer stories:**

- Story 1: As a developer, I want to be able to set the day, the month, and the year, so that I can visualize the exact date.
- Story 2: As a developer, I want to be able to change the date and time value, so that I can adjust them according to locale format (dd/mm/yyyy, month/dd, etc. and hh:mm:ss, hh:tt, etc.).

**End-user stories:**

- Story 1: I want to be able to select a preferred date through the date picker so that it can be visualized as the locale date format.
- Story 2: I expect that the date column has a left horizontal alignment, so it is not confused with the number column type.
- Story 3: I want to be able to add time if I want so that I know the exact initial time or final deadline.


### <a id='as-an-end-user'>Boolean data type</a>

**Developer stories:**

- Story 1: As a developer, I want to have the boolean value display as [check](https://material.io/resources/icons/?search=chec&icon=check&style=baseline) or [clear](https://material.io/resources/icons/?search=erase&icon=clear&style=baseline) material icons instead of true or false by default, so that it is easier for the end-user to distinguish them.
- Story 2: As a developer, I want to change the boolean value for the column through the API, so I have direct control over them.
- Story 3: As a developer, I want to be able to change the default way boolean columns are visualized by providing a template, so I have control over the visualization.

**End-user stories:**

- Story 1: Аs an end-user, I want to be able to visually identify what is the current value of a boolean column so that I can distinguish the values quickly.
- Story 2: Аs an end-user, I want to be able to edit the current value of a boolean column so that I can change the state.
- Story 3: Аs an end-user, I expect that the boolean column has a central horizontal alignment so that the icons are more readable and visually clear.

## <a name='functionality'>3. Functionality</a>

3.1. End-User Experience 

**Number column**

Initially, users see the number value display.

![Initial state](https://i.ibb.co/Z2MdZnY/Number-default-behavior-01.jpg)

Upon double click on the cell, the users enter edit mode.

![Edit](https://i.ibb.co/CHBtS8S/Number-default-behavior-02.jpg)

**String column**

Initially, users see the string value display.

![Initial state](https://i.ibb.co/9Ybvf97/string.jpg)

Upon double click on the cell, the users enter edit mode.

![Edit](https://i.ibb.co/7G971k3/string-edit.jpg)

**Date column**

Initially, users see the date value display.

![Initial state](https://i.ibb.co/GJhcccw/date.jpg)

Upon double click on the cell, the users enter edit mode.

![Edit](https://i.ibb.co/fqRrbPr/date-edit.jpg)

**Boolean column**

Users see a "clear" icon for false values and a "check" icon for true values.

![Initial state](https://i.ibb.co/5ncbtDQ/Feature-default-behavior-01.jpg)

Upon double click on the cell, the users enter edit mode.

![Edit](https://i.ibb.co/Vp1nZ6K/Feature-default-behavior-02.jpg)

[Edit boolean type - a prototype](https://cloud.indigo.design/share/c7jvap8jh4hk)

![Dimensions](https://i.ibb.co/2P5ysnD/dimensions.jpg)

* Icons sizes according to display density (cosy, comfortable, compact) - remain the same.

* **Comfortable** display density - default display density with the lowest intense and row height equal to 50px. Left and Right paddings are 24px; Minimal column width is 48px.

![Comfortable](https://i.ibb.co/d2VnyYC/comfortable.jpg)

* **Cosy** display density - the middle intense density with 40px row height. Left and Right paddings are 16px; Minimal column width is 32px.

![Cosy](https://i.ibb.co/mykhjsJ/cosy.jpg)

* **Compact** display density - the density with highest intense and 32px row height. Left and Right paddings are 12px; Minimal column width is 24px.

![Compact](https://i.ibb.co/zm2NysM/compact.jpg)

* There is no change of the typeface when the display density is changed. Only the long string data can be shown with ellipses.
