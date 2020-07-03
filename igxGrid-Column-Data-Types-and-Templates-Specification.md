# igxGrid Column Data Types and Templates Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [References](#references)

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

> **End-to-end user experience [prototype](www.example.com)**

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1.
2.
3.
...

## <a name='user-stories'>2. User Stories</a>

### <a id='as-an-end-user'>Boolean column</a>

**Developer stories:**

- Story 1: As a developer, I want to have the boolean value display as [check](https://material.io/resources/icons/?search=chec&icon=check&style=baseline) or [clear](https://material.io/resources/icons/?search=erase&icon=clear&style=baseline) material icons instead of true or false by default.
- Story 2: As a developer, I want to change the boolean value for the column through the API.
- Story 3: As a developer, I want to be able to change the default way boolean columns are visualized by providing a template.

**End-user stories:**

- Story 1: I want to be able to visually identify what is the current boolean value of the column.
- Story 2: I want to be able to change the current boolean value of the column.
- Story 3: I want to have the boolean value display with center alignment.

## <a name='functionality'>3. Functionality</a>

3.1. End-User Experience 

**Boolean column**

Initially, users see the boolean value display with a "clear" icon.

![Initial state](https://i.ibb.co/8XyrtcD/Feature-default-behavior-01.jpg)

Upon double click on the cell, the users enter edit mode.

![Edit](https://i.ibb.co/KLmhSw5/Feature-default-behavior-02.jpg)

Upon clicking on the box, a checkbox appears.

![Checkbox](https://i.ibb.co/tLC072N/Feature-default-behavior-03.jpg)

After the user selected "Done", the boolean value display is with a "check" icon.

![Check value](https://i.ibb.co/x1gZFtr/Feature-default-behavior-04.jpg)

- The icons are with center alignment.
- Sizes:
- Colors:

[Prototype](https://cloud.indigo.design/share/xzzn2k03nzva)